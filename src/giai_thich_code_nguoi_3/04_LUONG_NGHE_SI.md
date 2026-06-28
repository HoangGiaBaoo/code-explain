# LUỒNG CHI TIẾT NGHỆ SĨ (Artist Detail)

> Đọc sau `03`. Vào màn này khi bấm tên/avatar nghệ sĩ ở bất cứ đâu. Màn này là **Fragment** (không phải Activity), kế thừa `BaseDetailFragment` để **nạp hoãn** (animation trượt mượt). Nó gọi **4 endpoint** cùng lúc và có nhiều trạng thái nhỏ (theo dõi, xem thêm bài, dấu tích "đã thêm playlist").

## Bản đồ luồng

```
Bấm nghệ sĩ → NavHelper.openArtist(ctx, artistId)
   │  (đang trong Main → openDetail Fragment; ngoài Main → relaunch Main)
   ▼
ArtistDetailFragment.onViewCreated()    (1) dựng adapter/nút (việc NHẸ) → scheduleDeferredSetup()
   │  ... animation trượt vào chạy ...
   ▼ onEnterAnimationDone()             (2) việc NẶNG: observe + vm.loadIfNeeded() + ảnh
   ▼
ArtistDetailViewModel.loadIfNeeded()    (3) gọi 4 API song song + nạp tập trackId-trong-playlist
   │  GET /api/artists/{id}, /followed(check), /{id}/albums, /{id}/tracks/popular
   ▼
LibraryRepository  ──►  [BE] ArtistController  ──►  ArtistService / repository
   │
   ▼  LiveData (artist/albums/visibleTracks/following/...) đổi
ArtistDetailFragment render             (4) header, list bài (rút gọn 5/đầy đủ), list album, nút follow
```

---

## BƯỚC 0 — `NavHelper.openArtist` (file `util/NavHelper.java`)

```java
public static void openArtist(Context ctx, long artistId) {
    MainActivity main = asMain(ctx);
    if (main != null) main.openDetail(ArtistDetailFragment.newInstance(artistId)); // đang trong Main
    else launchMainDetail(ctx, "artist", artistId, null);                          // đang ở Activity ngoài
}
```
- **Router** mở màn chi tiết. Mọi màn chi tiết (Album/Nghệ sĩ/Playlist) đều là **Fragment trong MainActivity** để bottom-nav + mini-player **đứng yên**.
- Nếu đang ở trong Main → `main.openDetail(fragment)` ngay.
- Nếu đang ở Activity riêng (vd GenreDetail của Người 2) → `launchMainDetail` relaunch Main kèm extra (`CLEAR_TOP|SINGLE_TOP` để tái dùng Main cũ), Main đọc extra rồi tự mở Fragment.
- `ArtistDetailFragment.newInstance(artistId)` đóng gói `artistId` vào `arguments` (cách truyền dữ liệu chuẩn cho Fragment).

---

## BƯỚC 1 — `BaseDetailFragment`: cơ chế NẠP HOÃN (file `fragment/BaseDetailFragment.java`)

Đây là lớp cha mà `ArtistDetailFragment` (và Album/Playlist của Người 4) kế thừa. Ý tưởng: **frame đầu lúc trượt vào chỉ dựng layout rỗng; việc nặng (gọi mạng, tải ảnh, observe) hoãn tới khi animation xong** → trượt không giật.

```java
public abstract class BaseDetailFragment extends Fragment {
    private static final long FALLBACK_MS = 340;   // > thời lượng anim (280ms): lưới an toàn
    private final Handler handler = new Handler(Looper.getMainLooper());
    private boolean deferredRan = false;

    protected abstract void onEnterAnimationDone();      // lớp con đặt VIỆC NẶNG ở đây

    protected void scheduleDeferredSetup() {             // gọi ở cuối onViewCreated
        handler.postDelayed(this::runDeferredOnce, FALLBACK_MS);
    }
    private void runDeferredOnce() {
        if (deferredRan || !isAdded() || getView() == null) return;  // chỉ chạy 1 lần + view còn sống
        deferredRan = true;
        handler.removeCallbacksAndMessages(null);
        onEnterAnimationDone();
    }
    @Override public Animation onCreateAnimation(int transit, boolean enter, int nextAnim) {
        if (enter && nextAnim != 0 && !deferredRan) {
            Animation anim = AnimationUtils.loadAnimation(requireContext(), nextAnim);
            anim.setAnimationListener(new Animation.AnimationListener() {
                @Override public void onAnimationEnd(Animation a) {
                    handler.post(BaseDetailFragment.this::runDeferredOnce);  // anim xong → chạy việc nặng
                }
                ...
            });
            return anim;
        }
        return null;
    }
}
```
- **2 ngòi nổ chạy `runDeferredOnce`**: (a) khi animation vào kết thúc (`onAnimationEnd`), hoặc (b) sau `FALLBACK_MS=340ms` (phòng trường hợp không có animation). Cái nào tới trước thì chạy; cờ `deferredRan` đảm bảo **chỉ 1 lần**.
- `isAdded() && getView() != null` chống chạy khi fragment đã bị gỡ.

> Tóm lại: lớp con để **việc nhẹ** (bind view, set listener, layout manager) trong `onViewCreated` rồi gọi `scheduleDeferredSetup()`; để **việc nặng** trong `onEnterAnimationDone()`.

---

## BƯỚC 2 — `ArtistDetailFragment` (file `fragment/ArtistDetailFragment.java`)

### 2a. newInstance + truyền artistId (dòng 44–50)
```java
public static ArtistDetailFragment newInstance(long artistId) {
    ArtistDetailFragment f = new ArtistDetailFragment();
    Bundle args = new Bundle();
    args.putLong(ARG_ARTIST_ID, artistId);   // nhét id vào arguments
    f.setArguments(args);
    return f;
}
```

### 2b. onViewCreated — VIỆC NHẸ (dòng 71–112)
```java
long artistId = getArguments() != null ? getArguments().getLong(ARG_ARTIST_ID, -1) : -1;  // lấy lại id
b.toolbar.setNavigationOnClickListener(v -> getParentFragmentManager().popBackStack());    // nút back

// Adapter danh sách bài (3 kiểu sự kiện)
trackAdapter = new ArtistTrackAdapter(tracks, new ArtistTrackAdapter.Callbacks() {
    @Override public void onTrackClick(Track track) { openPlayer(track); }           // bấm bài → phát
    @Override public void onMoreClick(Track track, View anchor) { showTrackMenu(track); } // ⋮ → menu
    @Override public void onInPlaylistClick(Track track) { openAddToPlaylist(track); }   // dấu + → thêm playlist
});
b.rvTopTracks.setLayoutManager(new LinearLayoutManager(requireContext()));
b.rvTopTracks.setAdapter(trackAdapter);

// Adapter album
albumAdapter = new ArtistAlbumAdapter(albums, album -> NavHelper.openAlbum(requireContext(), album.getAlbumId()));
b.rvAlbums.setLayoutManager(new LinearLayoutManager(requireContext()));
b.rvAlbums.setAdapter(albumAdapter);

vm = new ViewModelProvider(this, new VmFactory(requireContext())).get(ArtistDetailViewModel.class);
vm.setArtistId(artistId);    // đưa id cho ViewModel (chưa gọi mạng)

b.btnFollow.setOnClickListener(v -> vm.onFollowClicked());
b.btnExpandTracks.setOnClickListener(v -> vm.toggleTracksExpanded());  // "Xem thêm/Ẩn bớt"
b.btnPlay.setOnClickListener(v -> playRespectingShuffle());            // nút Phát
b.btnShuffle.setOnClickListener(v -> shuffle.onShuffleClicked());
b.btnExpandBio.setOnClickListener(v -> { b.tvBio.setMaxLines(Integer.MAX_VALUE); b.btnExpandBio.setVisibility(View.GONE); });

subVm = new ViewModelProvider(this, new VmFactory(requireContext())).get(SubscriptionViewModel.class);
shuffle = new ShuffleController(getChildFragmentManager(), on ->
    b.btnShuffle.setColorFilter(ContextCompat.getColor(requireContext(), on ? R.color.spotify_green : R.color.text_secondary)));

scheduleDeferredSetup();   // ⭐ lên lịch việc nặng
```
- Toàn bộ ở đây là **dựng khung** (adapter, listener, ShuffleController) — chưa gọi mạng. Cuối cùng `scheduleDeferredSetup()`.

### 2c. onEnterAnimationDone — VIỆC NẶNG (dòng 115–124)
```java
@Override protected void onEnterAnimationDone() {
    observeViewModel();        // đăng ký lắng nghe (nặng)
    vm.loadIfNeeded();         // gọi 4 API

    subVm.subscription().observe(getViewLifecycleOwner(), sub ->
        shuffle.setPremium(PremiumChecker.isPremium(sub)));   // Free ép trộn
    subVm.loadCurrentSubscription();
}
```
- Chạy sau khi trượt xong → mạng + observe không làm khựng animation.

### 2d. observeViewModel (dòng 126–152)
```java
vm.artist().observe(..., this::renderArtist);            // thông tin nghệ sĩ → header
vm.albums().observe(..., this::renderAlbums);            // danh sách album
vm.visibleTracks().observe(..., this::renderTracks);     // danh sách bài (đã rút gọn/đầy đủ)
vm.following().observe(..., isFollowing -> { /* đổi chữ + màu viền nút Follow */ });
vm.showExpandButton().observe(..., show -> b.btnExpandTracks.setVisibility(show?VISIBLE:GONE));
vm.tracksExpanded().observe(..., expanded -> b.btnExpandTracks.setText(expanded?"Ẩn bớt":"Xem thêm"));
vm.inPlaylistTrackIds().observe(..., ids -> trackAdapter.setInPlaylistIds(ids)); // dấu tích "đã thêm"
vm.errorEvent().observe(..., e -> e.consume(msg -> Snackbar...));
```
- 8 ô LiveData → 8 mảnh giao diện. Mỗi mảnh độc lập, về lúc nào vẽ lúc đó (4 API chạy song song nên thứ tự về không cố định).

### 2e. Các hàm render + hành động (dòng 154–250)
- `renderArtist`: đặt tên (collapsing toolbar), load 3 ảnh (banner/thumb/about) bằng Glide, số follower (`formatFollowers`: 1.2 Tr / 12.3 N / số), bio (hiện nút "xem thêm" nếu > 3 dòng).
- `renderAlbums` / `renderTracks`: `clear()+addAll()+notifyDataSetChanged()` như mọi adapter.
- `showTrackMenu(track)`: mở `TrackMenuBottomSheet` (file 05) — like / thêm playlist / tới album.
- `openAddToPlaylist(track)`: mở `AddToPlaylistBottomSheet` (của **Người 4**); khi lưu xong gọi `vm.updateTrackInPlaylist(...)` để cập nhật dấu tích.
- `openPlayer(track)`: Intent mở Player.
- `playRespectingShuffle()`: nút Phát — lấy **tất cả** bài, `shuffle.startIndex(size)` chọn vị trí bắt đầu (ngẫu nhiên nếu đang trộn), mở Player từ bài đó. **Không gate** (Phát tất cả luôn cho phép).

---

## BƯỚC 3 — `ArtistDetailViewModel` (file `viewmodel/ArtistDetailViewModel.java`)

### 3a. 8 LiveData + state nội bộ (dòng 21–38)
```java
private static final int COLLAPSED_TRACK_COUNT = 5;     // rút gọn hiện 5 bài
private final MutableLiveData<Artist> artist = ...;
private final MutableLiveData<List<Album>> albums = ...;
private final MutableLiveData<List<Track>> visibleTracks = ...;   // bài ĐANG hiện (5 hoặc tất cả)
private final MutableLiveData<Boolean> following = ...;
private final MutableLiveData<Boolean> showExpandButton = ...;     // có cần nút "Xem thêm" không
private final MutableLiveData<Boolean> tracksExpanded = ...;       // đang mở rộng?
private final MutableLiveData<Event<String>> errorEvent = ...;
private final MutableLiveData<Set<Long>> inPlaylistTrackIds = ...; // tập bài đã nằm trong playlist nào đó
private Long artistId;
private boolean loaded = false;
private final List<Track> allTracks = new ArrayList<>();           // TẤT CẢ bài (nguồn để cắt 5/đầy đủ)
```
- Phân biệt `allTracks` (toàn bộ, giữ nội bộ) với `visibleTracks` (phần đang hiện). "Xem thêm" chỉ là cắt list, không gọi lại mạng.

### 3b. loadIfNeeded — gọi 4 API song song (dòng 66–97)
```java
public void loadIfNeeded() {
    if (loaded || artistId == null) return;
    loaded = true;
    repo.getArtist(artistId, ... artist.postValue(data) / errorEvent ...);             // (1) thông tin nghệ sĩ
    repo.checkFollowState(artistId, ... following.postValue(data) ...);                // (2) đã theo dõi chưa
    repo.getArtistAlbums(artistId, ... albums.postValue(data) ...);                    // (3) album
    repo.getArtistPopularTracks(artistId, ... allTracks=data; updateVisibleTracks() ...); // (4) bài phổ biến
    loadInPlaylistTrackIds();                                                          // (5) dấu tích
}
```
- 4 lời gọi **độc lập, song song** — Retrofit `enqueue` không chặn nhau. Mỗi cái về thì cập nhật LiveData của nó. Đây là vì sao giao diện "hiện dần từng phần".

### 3c. updateVisibleTracks — logic "Xem thêm/Ẩn bớt" (dòng 138–152)
```java
public void toggleTracksExpanded() {
    boolean expanded = !Boolean.TRUE.equals(tracksExpanded.getValue());
    tracksExpanded.setValue(expanded);
    updateVisibleTracks();
}
private void updateVisibleTracks() {
    boolean expanded = Boolean.TRUE.equals(tracksExpanded.getValue());
    if (expanded || allTracks.size() <= COLLAPSED_TRACK_COUNT) {
        visibleTracks.postValue(new ArrayList<>(allTracks));                       // hiện tất cả
    } else {
        visibleTracks.postValue(new ArrayList<>(allTracks.subList(0, COLLAPSED_TRACK_COUNT))); // chỉ 5
    }
    showExpandButton.postValue(allTracks.size() > COLLAPSED_TRACK_COUNT);          // >5 mới cần nút
}
```
- Mở rộng / ≤5 bài → hiện hết; ngược lại chỉ 5 đầu. Nút "Xem thêm" chỉ hiện khi có hơn 5 bài.

### 3d. onFollowClicked — optimistic + hoàn tác (dòng 154–164)
```java
boolean prev = Boolean.TRUE.equals(following.getValue());
following.setValue(!prev);                       // đổi nút ngay
repo.toggleFollow(artistId, new RepoCallback<Boolean>() {
    @Override public void onSuccess(Boolean data) { }
    @Override public void onError(String message) { following.postValue(prev); }  // lỗi → trả lại
});
```
- Giống Player: đổi giao diện trước, lỗi thì hoàn tác.

### 3e. loadInPlaylistTrackIds — dấu tích "đã thêm vào playlist" (dòng 104–136)
- Đây là đoạn rối nhất: để biết bài nào đã nằm trong **bất kỳ** playlist của user, nó: lấy tất cả playlist → với mỗi playlist gọi `getPlaylistTracks` → gom tất cả trackId vào 1 `Set`.
- Dùng `int[] remaining = {n}` làm **bộ đếm**: mỗi playlist trả về xong thì `--remaining[0]`; khi về 0 (tất cả xong) mới `postValue` Set kết quả. Đây là cách "đợi N lời gọi bất đồng bộ cùng xong" mà không dùng thư viện async.
- `updateTrackInPlaylist(trackId, inPlaylist)`: cập nhật Set tại chỗ khi user vừa thêm/bớt (tạo Set mới — immutable, file rule khuyến nghị).

---

## BƯỚC 4 — BACKEND (file `controller/ArtistController.java`)

| Endpoint | Hàm | Trả gì |
|----------|-----|--------|
| `GET /api/artists/{id}` | `getById` | thông tin 1 nghệ sĩ (tên, bio, avatar, follower) |
| `GET /api/artists/{id}/albums` | `getAlbums` | album của nghệ sĩ |
| `GET /api/artists/{id}/tracks/popular?limit=` | `getPopularTracks` | bài sắp theo `playCountDesc` |
| `GET /api/artists/followed` | `followed` | nghệ sĩ user đang theo dõi (để check + màn "Đang theo dõi") |
| `POST /api/artists/{id}/follow` | `toggleFollow` | bật/tắt theo dõi (userId từ JWT) |

- `getById/getAlbums/getPopularTracks` **không** cần userId (dữ liệu chung). `followed/toggleFollow` cần userId (lấy từ JWT qua `getUserId`).
- `toggleFollow` gọi `libraryService.toggleFollow(userId, id)` — cùng `LibraryService` quản lý like/follow (junction tables `FollowedArtist`, `LikedTrack`).

---

## Tóm tắt 1 đoạn

`NavHelper.openArtist` mở `ArtistDetailFragment` (Fragment trong Main). Nhờ `BaseDetailFragment`, việc nhẹ (dựng adapter/nút) chạy trong `onViewCreated`, việc nặng (observe + 4 API + ảnh) **hoãn** tới `onEnterAnimationDone` sau khi trượt xong → mượt. `ArtistDetailViewModel.loadIfNeeded` gọi song song: thông tin nghệ sĩ, check follow, album, bài phổ biến, + quét tất cả playlist để biết dấu tích "đã thêm". 8 LiveData về lúc nào vẽ lúc đó. "Xem thêm/Ẩn bớt" chỉ cắt `allTracks` (5 ↔ tất cả), không gọi lại mạng. Follow dùng optimistic UI + hoàn tác khi lỗi. Backend là `ArtistController` (5 endpoint, follow lấy userId từ JWT).

Tiếp: **`05_NHAC_CUA_TOI.md`**.
