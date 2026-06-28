# "NHẠC CỦA TÔI" + MENU ⋮ MỘT BÀI

> Đọc sau `04`. Phần này gồm 3 màn danh sách đơn giản (cùng khuôn) và 1 bottom-sheet menu cho từng bài:
> - **Bài hát đã thích** (`LikedSongsFragment`)
> - **Đang theo dõi** (`FollowingArtistsFragment`)
> - **Nghe gần đây** (`RecentFragment`)
> - **Menu ⋮ 1 bài** (`TrackMenuBottomSheet`)

## Điểm chung của 3 màn danh sách

Cả 3 cùng một bộ khung MVVM tối giản:
```
Fragment (RecyclerView + adapter) ─► ViewModel (1 LiveData list) ─► LibraryRepository ─► 1 endpoint
        ▲ observe → clear/addAll/notify ─────────┘
```
- ViewModel mỗi màn chỉ giữ **1 ô LiveData** (danh sách) + 1 hàm `refresh()`.
- Khác biệt thật sự chỉ ở: **endpoint nào** và **nhóm theo ngày** (riêng Recent).

---

## MÀN 1 — Bài hát đã thích (`fragment/LikedSongsFragment.java`)

Đây là "playlist ảo": không phải playlist thật trong DB, mà là danh sách dựng từ `GET /api/tracks/liked`.

### 1a. onViewCreated (dòng 47–83)
```java
b.toolbar.setNavigationOnClickListener(v -> getParentFragmentManager().popBackStack());
b.collapsingToolbar.setTitle(getString(R.string.liked_songs_title));

b.rvTracks.setLayoutManager(new LinearLayoutManager(requireContext()));
adapter = new TrackDetailAdapter(tracks, (track, pos) -> {
    PlayerManager.getInstance().play(requireContext(), track, tracks, pos);  // phát + đưa CẢ list làm queue
    startActivity(new Intent(requireContext(), PlayerActivity.class));
});
adapter.setMoreListener(this::showTrackMenu);   // nút ⋮ từng bài
b.rvTracks.setAdapter(adapter);

b.btnPlayFab.setOnClickListener(v -> {           // nút Play to: phát từ bài đầu
    if (!tracks.isEmpty()) {
        PlayerManager.getInstance().play(requireContext(), tracks.get(0), tracks, 0);
        startActivity(new Intent(requireContext(), PlayerActivity.class));
    }
});
b.btnShuffle.setOnClickListener(v -> {           // nút trộn: bật/tắt chế độ trộn của PlayerManager
    PlayerManager pm = PlayerManager.getInstance();
    pm.setShuffleEnabled(!pm.isShuffleEnabled());
    renderShuffle();
});
renderShuffle();

vm = new ViewModelProvider(this, new VmFactory(requireContext())).get(LikedTracksViewModel.class);
vm.tracks().observe(getViewLifecycleOwner(), data -> {
    tracks.clear();
    if (data != null) tracks.addAll(data);
    adapter.notifyDataSetChanged();
    renderSubtitle();      // "Tên — N bài hát"
    renderEmptyState();    // ẩn list / hiện "trống" nếu rỗng
});
```
- Bấm 1 bài → phát với **cả danh sách** làm queue (next/prev chạy trong danh sách đã thích).
- Nút trộn ở đây bật/tắt trực tiếp `PlayerManager` (không qua `ShuffleController` đầy đủ — màn này đơn giản hơn).

### 1b. onResume — làm tươi khi quay lại (dòng 85–91)
```java
@Override public void onResume() {
    super.onResume();
    vm.refresh();        // bỏ like ở Player/menu nơi khác → quay lại đây danh sách phải cập nhật
    renderShuffle();
}
```
- **Quan trọng:** danh sách đã thích có thể bị đổi từ màn khác (bỏ like ở Player). Nên mỗi lần màn hiện lại (`onResume`) phải `refresh()` để không lỗi thời.

### 1c. ViewModel (file `viewmodel/LikedTracksViewModel.java`)
```java
private final MutableLiveData<List<Track>> tracks = new MutableLiveData<>(Collections.emptyList());

public void refresh() {
    repo.getLikedTracks(new RepoCallback<List<Track>>() {
        @Override public void onSuccess(List<Track> data) { tracks.postValue(data); }
        @Override public void onError(String message) { /* giữ danh sách cũ nếu lỗi */ }
    });
}
public void toggleLike(long trackId) {
    repo.toggleLike(trackId, new RepoCallback<Boolean>() {
        @Override public void onSuccess(Boolean nowLiked) { refresh(); }  // like xong → tải lại
        @Override public void onError(String message) { }
    });
}
```
- Cực gọn: 1 LiveData, 2 hàm. `toggleLike` xong thì `refresh()` để bài vừa bỏ like biến mất.

### 1d. Menu ⋮ + Thêm playlist (dòng 114–143)
- `showTrackMenu(track)` mở `TrackMenuBottomSheet` (xem phần cuối) với 3 việc: like (→ `vm.toggleLike`), thêm playlist (→ mở sheet Người 4), tới album (→ `NavHelper.openAlbum`).
- Lưu ý: menu ở màn này **không** có "Xóa khỏi danh sách phát" (vì là playlist ảo, không xóa được như playlist thật).

---

## MÀN 2 — Đang theo dõi (`fragment/FollowingArtistsFragment.java` + `viewmodel/FollowingArtistsViewModel.java`)

Cùng khuôn màn 1 nhưng dữ liệu là **nghệ sĩ**, endpoint `GET /api/artists/followed`.

ViewModel y hệt kiểu tối giản:
```java
private final MutableLiveData<List<Artist>> artists = new MutableLiveData<>(Collections.emptyList());
public void refresh() {
    repo.getFollowedArtists(new RepoCallback<List<Artist>>() {
        @Override public void onSuccess(List<Artist> data) { artists.postValue(data); }
        @Override public void onError(String message) { /* keep stale */ }
    });
}
```
- Fragment dùng `ArtistListAdapter`, bấm 1 nghệ sĩ → `NavHelper.openArtist` (về màn ở file 04).
- Cũng `refresh()` trong `onResume` (bỏ theo dõi ở màn Nghệ sĩ → quay lại đây phải cập nhật).
- Nút "+" thường mở `AddArtistActivity` (tìm & theo dõi nghệ sĩ mới) — màn phụ cùng mảng.

---

## MÀN 3 — Nghe gần đây (`fragment/RecentFragment.java` + `viewmodel/RecentViewModel.java`)

Khác 2 màn trên ở chỗ: **nhóm bài theo NGÀY** ("Hôm nay", "Hôm qua"...). Endpoint `GET /api/history/recent`.

### 3a. Model `RecentItem` (file `model/RecentItem.java`)
```java
public class RecentItem implements Serializable {
    public Track track;
    public String playedAt;             // thời điểm nghe, dạng ISO "2026-06-27T10:15:..."
    public String dayKey() {
        if (playedAt == null || playedAt.length() < 10) return "";
        return playedAt.substring(0, 10); // lấy "2026-06-27" → khóa nhóm theo ngày
    }
}
```
- `dayKey()` cắt 10 ký tự đầu của `playedAt` = phần ngày `YYYY-MM-DD` → dùng làm khóa gom nhóm.

### 3b. ViewModel — nhóm theo ngày (file `viewmodel/RecentViewModel.java`)
```java
private final MutableLiveData<List<DayGroup>> groups = new MutableLiveData<>(Collections.emptyList());

public void loadIfNeeded() {
    if (loaded) return; loaded = true;
    repo.getRecentTracks(DEFAULT_LIMIT, new RepoCallback<List<RecentItem>>() {
        @Override public void onSuccess(List<RecentItem> data) { groups.postValue(group(data)); }
        @Override public void onError(String message) { errorEvent.postValue(new Event<>(message)); }
    });
}

private static List<DayGroup> group(List<RecentItem> items) {
    Map<String, List<Track>> grouped = new LinkedHashMap<>();   // LinkedHashMap GIỮ thứ tự chèn (mới→cũ)
    for (RecentItem item : items) {
        if (item == null || item.track == null) continue;
        String key = item.dayKey();
        grouped.computeIfAbsent(key, k -> new ArrayList<>()).add(item.track);  // gom bài vào đúng ngày
    }
    List<DayGroup> out = new ArrayList<>();
    for (Map.Entry<String, List<Track>> e : grouped.entrySet())
        out.add(new DayGroup(e.getKey(), e.getValue()));
    return out;
}

public static class DayGroup {       // 1 nhóm = 1 ngày + danh sách bài ngày đó
    public final String dayKey;
    public final List<Track> tracks;
}
```
- `LinkedHashMap` quan trọng: giữ **thứ tự** ngày theo lúc gặp (BE trả mới→cũ nên nhóm cũng mới→cũ).
- `computeIfAbsent(key, ...)`: chưa có ngày đó thì tạo list mới rồi thêm bài; có rồi thì thêm vào list sẵn.
- Kết quả là `List<DayGroup>` → adapter (`RecentSectionAdapter`) vẽ tiêu đề ngày + danh sách bài dưới mỗi ngày.
- `errorEvent` (bọc `Event`) báo lỗi 1 lần (khác 2 màn trên nuốt lỗi êm).

---

## BACKEND của 3 màn

| Màn | Endpoint | File BE | Ghi chú |
|-----|----------|---------|---------|
| Đã thích | `GET /api/tracks/liked?sort=` | `TrackController.getLiked` | sort `recent/name/artist`; `applyAudioQuality` chọn HQ tùy gói |
| Đang theo dõi | `GET /api/artists/followed` | `ArtistController.followed` | map `FollowedArtist → Artist` |
| Nghe gần đây | `GET /api/history/recent?limit=` | `PlayHistoryController.recent` | **khử trùng** bằng `Set<Long> seen` (mỗi bài 1 lần) |

`PlayHistoryController.recent` đáng chú ý:
```java
Set<Long> seen = new HashSet<>();
List<RecentItemDto> items = playHistoryRepository
    .findByUser_UserIdOrderByPlayedAtDesc(userId, PageRequest.of(0, limit * 4))  // lấy dư (×4)
    .stream()
    .filter(h -> seen.add(h.getTrack().getTrackId()))   // seen.add trả false nếu đã có → LỌC trùng
    .limit(limit)                                        // rồi mới cắt đúng limit
    .map(h -> new RecentItemDto(h.getTrack(), h.getPlayedAt()))
    .toList();
```
- Lấy dư `limit*4` bản ghi vì 1 bài nghe nhiều lần; lọc trùng bằng `seen.add(...)` (Set.add trả `false` nếu phần tử đã tồn tại) rồi cắt `limit`. `RecentItemDto` = `{track, playedAt}` ↔ model `RecentItem` của app.

---

## MENU ⋮ MỘT BÀI — `TrackMenuBottomSheet` (file `fragment/TrackMenuBottomSheet.java`)

Bottom-sheet bật lên khi bấm dấu ⋮ cạnh 1 bài (ở màn Nghệ sĩ, Đã thích, Playlist...). Nó **không tự xử lý nghiệp vụ** — chỉ phát sự kiện ra `Listener` để màn cha quyết định.

### Listener — hợp đồng sự kiện (dòng 30–36)
```java
public interface Listener {
    void onLike(Track track);
    void onAddToPlaylist(Track track);
    void onGoToAlbum(Track track);
    default void onRemoveFromPlaylist(Track track) {}   // mặc định rỗng — chỉ dùng khi mở từ trong playlist
}
```
- `default` để màn nào không cần "xóa khỏi playlist" thì khỏi cài.

### newInstance + tham số (dòng 42–54)
```java
public static TrackMenuBottomSheet newInstance(Track track) { return newInstance(track, false); }
public static TrackMenuBottomSheet newInstance(Track track, boolean showRemove) {
    ... args.putSerializable(ARG_TRACK, track); args.putBoolean(ARG_SHOW_REMOVE, showRemove); ...
}
```
- `showRemove=true` chỉ khi mở từ **trong 1 playlist** (Người 4) → hiện dòng "Xóa khỏi danh sách phát này".

### onViewCreated — gắn từng dòng menu (dòng 67–140)
```java
Track track = (Track) requireArguments().getSerializable(ARG_TRACK);
... đổ ảnh bìa + tiêu đề + subtitle (buildSubtitle = "nghệ sĩ • album") ...

view.findViewById(R.id.item_like).setOnClickListener(v -> { if (listener != null) listener.onLike(track); dismiss(); });
view.findViewById(R.id.item_add_playlist).setOnClickListener(v -> { listener.onAddToPlaylist(track); dismiss(); });

View premiumItem = view.findViewById(R.id.item_premium);
premiumItem.setOnClickListener(v -> { startActivity(new Intent(requireContext(), PremiumPlansActivity.class)); dismiss(); });
hidePremiumRowIfSubscribed(premiumItem);   // đã Premium → ẩn dòng "nghe không quảng cáo"

View removeItem = view.findViewById(R.id.item_remove);
if (showRemove) { removeItem.setVisibility(VISIBLE); removeItem.setOnClickListener(v -> { listener.onRemoveFromPlaylist(track); dismiss(); }); }
else removeItem.setVisibility(GONE);

// "Chuyển đến album" — chỉ hiện nếu bài có album
// "Chuyển tới nghệ sĩ" — gọi thẳng NavHelper.openArtist (không qua listener)
```
- Mỗi dòng: gọi `listener.onXxx(track)` rồi `dismiss()` (đóng sheet).
- Dòng "tới nghệ sĩ" tự xử lý bằng `NavHelper.openArtist` (không cần màn cha).
- Ẩn/hiện linh hoạt: không có album thì ẩn "tới album"; đã Premium thì ẩn dòng quảng cáo; chỉ playlist thật mới hiện "xóa".

### hidePremiumRowIfSubscribed (dòng 142–154)
```java
SubscriptionRepository repo = new SubscriptionRepository(...);
repo.getMine(new RepoCallback<Subscription>() {
    @Override public void onSuccess(Subscription data) {
        if (data != null && data.isPremium() && isAdded()) premiumItem.setVisibility(View.GONE);
    }
    @Override public void onError(String message) { /* giữ nguyên nếu lỗi */ }
});
```
- Hỏi BE gói hiện tại; nếu Premium thì ẩn dòng "nghe nhạc không quảng cáo" (không cần mời nâng cấp nữa).

> **Vì sao thiết kế listener kiểu này?** Cùng 1 menu dùng ở nhiều màn, nhưng "like" ở màn Đã thích nghĩa là *bỏ thích + xóa khỏi list*, còn ở màn Nghệ sĩ nghĩa là *thêm vào thích*. Để menu phát sự kiện và **màn cha tự định nghĩa hành động** → tái dùng được khắp nơi.

---

## Tóm tắt 1 đoạn

3 màn "của tôi" cùng khuôn tối giản (1 LiveData list + `refresh()`), khác nhau ở endpoint: Đã thích (`/api/tracks/liked`), Đang theo dõi (`/api/artists/followed`), Nghe gần đây (`/api/history/recent`, BE khử trùng, app **nhóm theo ngày** qua `RecentItem.dayKey()` + `LinkedHashMap`). Cả 3 `refresh()` trong `onResume` để đồng bộ khi bị đổi ở màn khác. `TrackMenuBottomSheet` là menu ⋮ tái dùng: chỉ phát sự kiện qua `Listener` (like / thêm playlist / tới album / [xóa khỏi playlist]) để **màn cha** quyết định hành động; tự ẩn các dòng không hợp ngữ cảnh.

🎉 Hết phần Người 3. Để hiểu trọn luồng, đọc lại theo thứ tự: `01 PlayerManager` → `02 Trình phát` → `03 Lời` → `04 Nghệ sĩ` → `05 Nhạc của tôi`.
