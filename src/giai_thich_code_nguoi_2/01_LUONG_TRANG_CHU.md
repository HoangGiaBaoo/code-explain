# LUỒNG TRANG CHỦ (tab Home)

> Đọc sau file `00`. Ở đây ta đi **theo dòng chảy thật**: người dùng mở tab Trang chủ → app gọi API → backend ghép feed → trả về → app vẽ ra các dải ngang/dọc.

## Bản đồ luồng (nhìn 1 phát là nhớ)

```
HomeFragment.onViewCreated()           (1) tạo VM, đăng ký observe, gọi loadIfNeeded()
   │
   ▼
HomeViewModel.loadIfNeeded() → load()  (2) gọi repo
   │
   ▼
HomeRepository.getFeed()               (3) api.homeFeed(filter).enqueue(...)
   │   HTTP GET /api/home/feed?filter=...
   ▼
[BACKEND] HomeController.feed()        (4) lấy userId từ JWT
   │
   ▼
HomeFeedService.buildFeed()            (5) ghép ~13 dải dữ liệu, trả List<HomeSectionDto>
   │   (JSON trả ngược về)
   ▼
HomeRepository callback.onSuccess()    (6) → ViewModel
   │
   ▼
HomeViewModel: sections.postValue(data)(7) đổ vào LiveData
   │
   ▼
HomeFragment observer chạy             (8) sections.clear()+addAll → adapter.notifyDataSetChanged()
   │
   ▼
HomeFeedAdapter                        (9) đọc kind từng section → chọn adapter con → VẼ
```

---

## BƯỚC 1 — `HomeFragment` khởi tạo màn

File: `fragment/HomeFragment.java`

### 1a. Khai báo field (dòng 34–41)

```java
public class HomeFragment extends Fragment implements HomeFeedAdapter.OnHomeItemClick {
    private FragmentHomeBinding b;          // cây view của fragment_home.xml
    private HomeViewModel vm;               // ViewModel của riêng tab này
    private MainViewModel mainVm;           // ViewModel DÙNG CHUNG với Activity (lấy chữ avatar)
    private final List<HomeSection> sections = new ArrayList<>();  // nguồn dữ liệu cho adapter
    private HomeFeedAdapter adapter;
    private boolean shimmerHidden = false;  // cờ: đã ẩn khung xương loading chưa
```

- `implements HomeFeedAdapter.OnHomeItemClick` → Fragment **chính là** nơi nhận sự kiện bấm item (xem bước 9). Đây là kiểu "Fragment làm listener".
- `sections` là `final` và **dùng chung địa chỉ** với adapter (xem 1d). Ta không bao giờ gán lại `sections = ...`, chỉ `clear()/addAll()` để adapter vẫn trỏ đúng list.

### 1b. `onCreateView` (dòng 43–48) — thổi phồng layout

```java
public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    b = FragmentHomeBinding.inflate(inflater, container, false);
    return b.getRoot();
}
```
- Biến XML `fragment_home.xml` thành cây View thật, lưu vào `b`.
- `b.getRoot()` = View gốc, trả cho hệ thống để hiển thị.

### 1c. `onViewCreated` — avatar + drawer (dòng 50–61)

```java
mainVm = new ViewModelProvider(requireActivity(), new VmFactory(requireContext()))
    .get(MainViewModel.class);
mainVm.usernameLetter().observe(getViewLifecycleOwner(),
    letter -> b.tvAvatarLetter.setText(letter));
```
- **Chú ý `requireActivity()`**: lấy ViewModel theo phạm vi **Activity**, không phải Fragment. Nghĩa là HomeFragment, SearchFragment... dùng **chung một** `MainViewModel`. Nhờ vậy chữ cái avatar (vd "B") đồng bộ giữa các tab.
- `usernameLetter()` là LiveData<String>; khi có giá trị → set vào `b.tvAvatarLetter`.

```java
b.avatarContainer.setOnClickListener(v -> {
    if (requireActivity() instanceof MainActivity) {
        ((MainActivity) requireActivity()).openDrawer();
    }
});
```
- Bấm avatar → mở **ngăn kéo (drawer)** bên trái. Drawer do Người 1 (MainActivity) quản lý; bạn chỉ gọi nhờ.

### 1d. Chip lọc + RecyclerView + shimmer (dòng 63–74)

```java
b.chipAll.setSelected(true);                                   // mặc định chọn "Tất cả"
b.chipAll.setOnClickListener(v -> selectChip(b.chipAll, null));        // filter = null
b.chipMusic.setOnClickListener(v -> selectChip(b.chipMusic, "music"));   // filter = "music"
b.chipFollowing.setOnClickListener(v -> selectChip(b.chipFollowing, "following"));
b.chipPodcast.setOnClickListener(v -> selectChip(b.chipPodcast, null)); // app chưa có podcast → null
```
- 4 cái chip ở đầu trang. Mỗi chip mang theo một **giá trị filter** sẽ gửi lên server: `null` (tất cả), `"music"`, `"following"`.

```java
b.rvHomeFeed.setLayoutManager(new LinearLayoutManager(getContext()));  // cuộn DỌC
adapter = new HomeFeedAdapter(sections, this);   // truyền list dùng chung + this (listener)
b.rvHomeFeed.setAdapter(adapter);
```
- `rvHomeFeed` là RecyclerView **dọc** chứa các dải. Adapter nhận đúng **địa chỉ** của list `sections` (1a) và `this` (Fragment làm listener click).

```java
b.shimmerHome.startShimmer();                       // bật hiệu ứng "khung xương" lấp lánh
b.shimmerHome.postDelayed(this::hideShimmer, 4000); // 4 giây sau tự ẩn dù data chưa về
```
- "Shimmer" = khung xám nhấp nháy lúc đang tải. `postDelayed(..., 4000)` là **lưới an toàn**: lỡ mạng lỗi không gọi observer thì sau 4s vẫn ẩn shimmer để không treo mãi.

### 1e. Tạo ViewModel + đăng ký lắng nghe (dòng 76–85)

```java
vm = new ViewModelProvider(this, new VmFactory(requireContext())).get(HomeViewModel.class);
```
- Lần này dùng `this` (phạm vi **Fragment**) → `HomeViewModel` riêng của tab Trang chủ.
- `VmFactory` là "nhà máy" tạo ViewModel (vì ViewModel cần Repository trong hàm dựng, không tạo tay được). Nó tự lắp `HomeRepository` cho `HomeViewModel`.

```java
vm.sections().observe(getViewLifecycleOwner(), data -> {
    sections.clear();                       // xoá dữ liệu cũ
    if (data != null) sections.addAll(data);// nạp dữ liệu mới (cùng địa chỉ list → adapter thấy ngay)
    adapter.notifyDataSetChanged();         // báo adapter vẽ lại toàn bộ
    if (data != null && !data.isEmpty()) hideShimmer();  // có data → ẩn shimmer
});
```
- **Đây là trái tim của render.** Mỗi khi `sections` trong ViewModel đổi → khối này chạy → list được làm mới → adapter vẽ lại.
- Vì sao `clear()+addAll()` chứ không `sections = data`? Vì adapter đang giữ **địa chỉ cũ**. Gán lại biến sẽ làm adapter trỏ list rỗng. Giữ nguyên địa chỉ, chỉ thay ruột.

```java
vm.errorEvent().observe(getViewLifecycleOwner(), e -> e.consume(msg -> hideShimmer()));
vm.loadIfNeeded();
```
- Lỗi feed: cố tình **im lặng** (chỉ ẩn shimmer, không báo đỏ) — đúng hành vi gốc của app. `e.consume(...)` đảm bảo chỉ chạy 1 lần (xem Event ở file 00 mục 6).
- `vm.loadIfNeeded()` — **phát súng lệnh**: bảo ViewModel bắt đầu tải. Đặt ở cuối để mọi observer đã sẵn sàng.

### 1f. 2 hàm phụ (dòng 88–99)

```java
private void hideShimmer() {
    if (shimmerHidden || b == null) return;  // đã ẩn rồi / view đã huỷ → thôi
    shimmerHidden = true;
    b.shimmerHome.stopShimmer();
    b.shimmerHome.setVisibility(View.GONE);
}
```
- Cờ `shimmerHidden` + check `b == null` chống gọi 2 lần và chống crash khi fragment đã đóng.

```java
private void selectChip(TextView active, String filter) {
    TextView[] chips = { b.chipAll, b.chipMusic, b.chipFollowing, b.chipPodcast };
    for (TextView c : chips) c.setSelected(c == active);  // chỉ chip vừa bấm là "selected" (đổi màu)
    vm.onFilterSelected(filter);                          // báo ViewModel tải lại theo filter mới
}
```
- Hiệu ứng "chỉ 1 chip sáng": duyệt cả 4, đặt `selected=true` cho đúng chip đang bấm.
- Rồi gọi `vm.onFilterSelected(filter)` → kích hoạt tải lại (bước 2).

---

## BƯỚC 2 — `HomeViewModel` điều phối

File: `viewmodel/HomeViewModel.java`

### 2a. 3 ô LiveData + cờ loaded (dòng 19–23)

```java
private final MutableLiveData<List<HomeSection>> sections = new MutableLiveData<>(Collections.emptyList());
private final MutableLiveData<String> filter = new MutableLiveData<>(null);
private final MutableLiveData<Event<String>> errorEvent = new MutableLiveData<>();
private boolean loaded = false;
```
- `sections`: dữ liệu feed (khởi tạo rỗng để View không bao giờ nhận `null`).
- `filter`: filter hiện tại (null = tất cả).
- `errorEvent`: lỗi (bọc `Event` để không lặp).
- `loaded`: cờ "đã tải lần đầu chưa" — để xoay màn hình **không gọi lại** mạng.

### 2b. `loadIfNeeded` vs `onFilterSelected` (dòng 33–42)

```java
public void loadIfNeeded() {
    if (loaded) return;        // đã tải rồi (vd vừa xoay màn) → bỏ qua
    loaded = true;
    load(filter.getValue());   // tải với filter hiện tại
}

public void onFilterSelected(String newFilter) {
    filter.setValue(newFilter); // lưu filter mới
    load(newFilter);            // và tải lại NGAY (kể cả đã loaded)
}
```
- `loadIfNeeded`: gọi 1 lần lúc mở màn. Nhờ cờ `loaded`, xoay màn không tải lại.
- `onFilterSelected`: gọi mỗi khi bấm chip → **luôn** tải lại (vì filter khác → feed khác).

### 2c. `load` — gọi Repository (dòng 44–51)

```java
private void load(String f) {
    repo.getFeed(f, new RepoCallback<List<HomeSection>>() {
        @Override public void onSuccess(List<HomeSection> data) { sections.postValue(data); }
        @Override public void onError(String message) {
            errorEvent.postValue(new Event<>(message));
        }
    });
}
```
- Đưa `RepoCallback` (cái "ống nói chuyện" ở file 00 mục 5) cho Repository.
- Thành công → `sections.postValue(data)` → kích observer ở View (bước 8).
- Lỗi → `errorEvent.postValue(...)` → View chỉ ẩn shimmer.
- Dùng `postValue` vì callback chạy ở **luồng nền** của OkHttp.

---

## BƯỚC 3 — `HomeRepository` gọi mạng

File: `data/repository/HomeRepository.java`

```java
public void getFeed(String filter, RepoCallback<List<HomeSection>> cb) {
    api.homeFeed(filter).enqueue(new Callback<List<HomeSection>>() {
        @Override public void onResponse(Call<...> c, Response<...> r) {
            if (r.isSuccessful() && r.body() != null) cb.onSuccess(r.body());
            else cb.onError("HTTP " + r.code());
        }
        @Override public void onFailure(Call<...> c, Throwable t) {
            cb.onError(t.getMessage() == null ? "network_error" : t.getMessage());
        }
    });
}
```
- `api.homeFeed(filter)` tạo `Call`, `.enqueue` chạy nền (xem file 00 mục 4).
- 200 + có body → `cb.onSuccess` (ống nói chuyện báo ngược lên ViewModel).
- 4xx/5xx → `cb.onError("HTTP 404"...)`.
- Mất kết nối → `onFailure` → `cb.onError`.

`api` ở đâu ra? Trong hàm dựng:
```java
public HomeRepository(ApiService api) { this.api = api; }
```
→ `VmFactory` đã tạo `ApiService` (qua `RetrofitClient.getApiService(...)`) và truyền vào. Bạn không tự `new` nó.

---

## BƯỚC 4–5 — BACKEND ghép feed

### `HomeController` (BE) — `controller/HomeController.java`

```java
@GetMapping("/feed")
public ResponseEntity<?> feed(@RequestParam(required = false) String filter,
                              @AuthenticationPrincipal UserDetails userDetails) {
    Long userId = userRepository.findByUsername(userDetails.getUsername())
            .orElseThrow().getUserId();
    return ResponseEntity.ok(homeFeedService.buildFeed(userId, filter));
}
```
- `@RequestParam(required=false) String filter` ↔ chính `?filter=...` mà Retrofit gửi.
- `@AuthenticationPrincipal UserDetails userDetails` → Spring Security đã giải mã JWT (do AuthInterceptor gắn header `Authorization: Bearer ...`), cho biết **ai** đang gọi. Từ username tra ra `userId`.
- **Quan trọng:** userId lấy từ **token**, không lấy từ body → feed cá nhân hóa & an toàn. Mọi dải "gần đây", "đã thích", "đang theo dõi" đều theo user này.

### `HomeFeedService.buildFeed` (BE) — `service/HomeFeedService.java`

Đây là nơi feed được "nấu". Trả về `List<HomeSectionDto>` (mỗi DTO = 1 dải, có `kind/title/items`). Đọc theo nhóm:

**Lọc nhanh (dòng 29–35):**
```java
boolean musicOnly = "music".equalsIgnoreCase(filter);
boolean followingOnly = "following".equalsIgnoreCase(filter);
if (followingOnly) { sections.add(followingSection(userId)); return sections; }
```
- Chip "Đang theo dõi" → trả **đúng 1 dải** "Đang theo dõi" rồi thoát luôn.

**Dải FEATURED + TOP_PICKS (dòng 37–49):** lấy playlist do admin tạo (`isCurated=true`); cái đầu làm banner lớn `kind=FEATURED`, 8 cái làm `kind=TOP_PICKS`.

**Dải RECENTLY_PLAYED (dòng 51–61):** lấy 10 bài user nghe gần nhất từ `PlayHistory`, `.distinct()` bỏ trùng, gắn `kind=RECENTLY_PLAYED`, `subtitle="Hiện tất cả"`.

**Dải "Danh sách phát của bạn" (dòng 63–70):** playlist do chính user tạo (`isCuratedFalse`).

**Dải RECOMMENDED (dòng 72–83):** gọi `recommendationService.dailyMix(userId, 20)` lấy 20 bài đề xuất → map sang **album** chứa bài đó → render dạng thẻ album.

**Các dải cá nhân hóa theo nghệ sĩ (dòng 85–103):**
- `seedArtists(userId)` = nghệ sĩ user theo dõi; nếu chưa theo dõi ai thì lấy nghệ sĩ phổ biến (để màn không trống).
- `addFanSections` → dải "Dành cho fan của {tên}".
- "Album có bài hát bạn thích" (`NEW_RELEASES`).
- `addSimilarSections` → dải "Nội dung khác giống {tên}" (`kind=RADIO`).

**Dải CHART (dòng 105–109):** 10 bài có `playCount` cao nhất.

**6 dải MOOD (dòng 111–116):** mỗi tâm trạng (Hoài niệm/Tập luyện/Tiệc tùng/Vui vẻ/Thư giãn/Hát theo) → playlist curated theo `Mood` đó, `kind=MOOD_PLAYLIST`.

**Album mới + Nghệ sĩ phổ biến (dòng 118–128).**

**Dọn cuối (dòng 130–134):**
```java
if (musicOnly) sections.removeIf(s -> "FEATURED".equals(s.getKind())); // chip "Nhạc": bỏ banner
sections.removeIf(s -> s.getItems() == null || s.getItems().isEmpty()); // bỏ dải rỗng
return sections;
```
- Bỏ banner khi lọc "music"; bỏ mọi dải không có item (để app khỏi hiện tiêu đề trống).

> **Bạn cần nhớ gì ở BE:** thứ tự `sections.add(...)` ở đây **chính là** thứ tự dải hiện trên app. Muốn thêm/bớt/đổi vị trí một dải Trang chủ → sửa **ngay hàm `buildFeed` này**, không sửa ở Android. Đây là kiểu "home feed do server điều khiển".

---

## BƯỚC 6–8 — Dữ liệu chảy ngược về View

1. JSON `List<HomeSectionDto>` (BE) ↔ `List<HomeSection>` (Android) — cùng cấu trúc `kind/title/subtitle/items`.
2. Retrofit parse JSON → `r.body()` → `HomeRepository` gọi `cb.onSuccess(body)`.
3. `HomeViewModel.load` nhận → `sections.postValue(data)`.
4. Observer trong `HomeFragment` (1e) chạy → `clear()+addAll()` + `notifyDataSetChanged()` + `hideShimmer()`.

---

## BƯỚC 9 — `HomeFeedAdapter` vẽ ra màn hình

File: `adapter/HomeFeedAdapter.java`. Đây là **"nhạc trưởng"**: mỗi `HomeSection` thành 1 hàng trong RecyclerView dọc; tùy `kind` mà hàng đó là banner / list dọc / list ngang với adapter con khác nhau.

### 9a. 3 loại view (dòng 34–36, 65–84)

```java
private static final int VT_FEATURED  = 0;  // banner lớn
private static final int VT_SECTION   = 1;  // dải chung (ngang)
private static final int VT_TRACK_ROW = 2;  // danh sách bài (dọc)
```

`getItemViewType` đọc `kind` để chọn loại:
```java
if (HomeSection.FEATURED.equals(s.getKind())) return VT_FEATURED;
if (HomeSection.START_LISTENING.equals(s.getKind())
        || HomeSection.CHART.equals(s.getKind())) return VT_TRACK_ROW;
return VT_SECTION;
```
- `FEATURED` → banner. `START_LISTENING`/`CHART` → list bài dọc. Còn lại → dải ngang.

`onCreateViewHolder` thổi layout tương ứng (`item_home_featured` hoặc `item_home_section`). `onBindViewHolder` gọi `bind` đúng ViewHolder + `ItemAnim.animate(...)` (hiệu ứng item trượt vào — util dùng chung).

### 9b. `FeaturedVH` — banner + cover ghép 2×2 (dòng 98–145)

```java
void bind(HomeSection s) {
    List<Playlist> list = s.asPlaylists(RetrofitClient.GSON);  // dịch JSON thô → Playlist
    if (list.isEmpty()) { ...đặt title, cover trống...; return; }
    Playlist p = list.get(0);
    tv.setText(p.getName() != null ? p.getName().toUpperCase() : "");
    boundPlaylistId = p.getPlaylistId();

    String url = p.getCoverUrl();
    if (url != null && !url.isEmpty()) {
        cover.bind(url, null);                 // có ảnh bìa → load thẳng
    } else {
        List<Track> cached = featuredTracksCache.get(p.getPlaylistId());
        if (cached != null) cover.bind(null, cached);      // đã có track → ghép 2x2 ngay
        else { cover.bind(null, null); fetchFeaturedTracks(p.getPlaylistId()); } // chưa có → gọi thêm
    }
    itemView.setOnClickListener(v -> listener.onPlaylist(p));  // bấm banner → mở playlist
}
```
- Đây là chỗ dùng `asPlaylists(...)` để dịch JSON thô (file 00 mục 8).
- `cover` là `PlaylistCoverView` (ô bìa thông minh): nếu playlist **có** ảnh bìa → hiện ảnh; nếu **không** → ghép 4 ảnh bài hát thành lưới 2×2 (như Spotify).
- `featuredTracksCache` lưu tạm track theo playlistId để cuộn qua cuộn lại khỏi gọi mạng lại.
- `boundPlaylistId` chống "lộn ảnh" khi RecyclerView tái dùng view: callback chỉ vẽ nếu id còn khớp:
  ```java
  if (Objects.equals(boundPlaylistId, playlistId)) cover.bind(null, data);
  ```

### 9c. `TrackListVH` — danh sách bài dọc (dòng 148–161)

```java
void bind(HomeSection s) {
    title.setText(s.getTitle() != null ? s.getTitle() : "");
    List<Track> tracks = s.asTracks(RetrofitClient.GSON);   // JSON thô → Track
    rv.setLayoutManager(new LinearLayoutManager(itemView.getContext()));
    rv.setAdapter(new HomeTrackRowAdapter(tracks, listener::onTrack)); // adapter CON
}
```
- Đây là "RecyclerView trong RecyclerView": mỗi section là 1 hàng, bên trong lại có 1 RecyclerView con.
- `listener::onTrack` = bấm bài → gọi `onTrack(track)` của Fragment (bước 9e).

### 9d. `SectionVH` — dải ngang đa kiểu (dòng 164–205)

Đây là chỗ `kind` quyết định adapter con nào:
```java
if (HomeSection.RECENTLY_PLAYED.equals(kind)) {
    // lưới 2 cột "Gần đây", có khoảng cách RecentGridSpacing
    rv.setLayoutManager(new GridLayoutManager(ctx, 2));
    rv.setAdapter(new RecentTileAdapter(s.asTracks(GSON), listener::onTrack));
    return;
}
rv.setLayoutManager(new LinearLayoutManager(ctx, RecyclerView.HORIZONTAL, false)); // ngang
switch (kind) {
    case RADIO:           rv.setAdapter(new RadioCardAdapter(s.asArtists(GSON), listener::onArtist)); break;
    case POPULAR_ARTISTS: rv.setAdapter(new ArtistCircleAdapter(s.asArtists(GSON), listener::onArtist)); break;
    case NEW_RELEASES:
    case RECOMMENDED:     rv.setAdapter(new AlbumLabelAdapter(s.asAlbums(GSON), listener::onAlbum)); break;
    default:              rv.setAdapter(new PlaylistCardAdapter(s.asPlaylists(GSON), listener::onPlaylist)); break;
}
```
- **Bảng tra cứu vàng** (học thuộc): `kind` → adapter con → kiểu item:

| kind | adapter con | item là | bấm vào gọi |
|------|-------------|---------|-------------|
| `RECENTLY_PLAYED` | `RecentTileAdapter` (lưới 2 cột) | Track | `onTrack` |
| `RADIO` | `RadioCardAdapter` | Artist | `onArtist` |
| `POPULAR_ARTISTS` | `ArtistCircleAdapter` | Artist | `onArtist` |
| `NEW_RELEASES`, `RECOMMENDED` | `AlbumLabelAdapter` | Album | `onAlbum` |
| `START_LISTENING`, `CHART` | `HomeTrackRowAdapter` (dọc) | Track | `onTrack` |
| còn lại (`TOP_PICKS`, `MOOD_PLAYLIST`...) | `PlaylistCardAdapter` | Playlist | `onPlaylist` |

> ⚠️ **Bẫy thường gặp:** nếu BE đặt `kind` mới mà Android **không** có case → rơi vào `default` (PlaylistCardAdapter) → ép `asPlaylists()` lên dữ liệu thực ra là Artist → list rỗng/sai. Quy tắc: **đổi `kind` ở BE thì phải thêm case ở `HomeFeedAdapter` (và đúng kiểu `as...()`).**

`while (rv.getItemDecorationCount() > 0) rv.removeItemDecorationAt(0);` — xoá đường kẻ cũ trước khi gắn mới, vì RecyclerView **tái dùng** ViewHolder (hàng "Gần đây" có spacing, hàng khác thì không).

### 9e. Bấm item → quay lại Fragment (HomeFragment dòng 101–117)

`HomeFeedAdapter.OnHomeItemClick` có 4 hàm, `HomeFragment` cài đặt cả 4:
```java
@Override public void onTrack(Track track) {     // mở trình phát
    Intent i = new Intent(getContext(), PlayerActivity.class);
    i.putExtra("track", track);  startActivity(i);
}
@Override public void onArtist(Artist a)  { NavHelper.openArtist(requireContext(), a.getArtistId()); }
@Override public void onAlbum(Album al)   { NavHelper.openAlbum(requireContext(), al.getAlbumId()); }
@Override public void onPlaylist(Playlist p){ NavHelper.openPlaylist(requireContext(), p.getPlaylistId(), p.getName()); }
```
- **Đây là điểm "giao" sang người khác:** bấm bài → màn Player (Người 3); bấm album/playlist → màn của Người 4; bấm nghệ sĩ → màn của Người 3. Bạn chỉ **mở** màn qua `NavHelper`, không sở hữu các màn đó.
- `NavHelper` (Người 1) lo việc mở Fragment chi tiết bên trong MainActivity.

---

## Tóm tắt 1 đoạn

Mở tab → `HomeFragment` đăng ký observe rồi gọi `vm.loadIfNeeded()` → `HomeViewModel` gọi `HomeRepository.getFeed` → Retrofit `GET /api/home/feed?filter=` → `HomeController` lấy userId từ JWT → `HomeFeedService.buildFeed` ghép ~13 dải (thứ tự add = thứ tự hiện) → JSON về → ViewModel `postValue` vào LiveData `sections` → observer làm mới list → `HomeFeedAdapter` đọc `kind` từng dải, gọi `as...()` để dịch JSON thô thành đúng kiểu, chọn adapter con để vẽ. Bấm item thì Fragment dùng `NavHelper`/Intent mở màn của người khác.

Tiếp: **`02_LUONG_TIM_KIEM.md`**.
