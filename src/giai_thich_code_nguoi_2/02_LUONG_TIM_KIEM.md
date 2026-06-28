# LUỒNG TÌM KIẾM (tab Search)

> Đọc sau `01`. Tab này có 2 trạng thái:
> - **Chưa gõ gì** → hiện **lưới thể loại** ("Duyệt tìm tất cả").
> - **Đang gõ** → hiện **danh sách bài hát** khớp từ khoá.

## Bản đồ luồng

```
Mở tab ─► SearchFragment.onViewCreated()
            ├─ loadGenresIfNeeded() ──► SearchViewModel ──► SearchRepository.getGenres()
            │        GET /api/genres                                   │
            │   ◄──────────────────────── List<Genre> ◄───────────────┘
            │   genres LiveData đổi ─► gắn GenreTileAdapter vào lưới (mặc định hiện)
            │
            └─ gõ chữ vào ô tìm (TextWatcher)
                     │ onQueryChanged(text)
                     ▼
                SearchViewModel: DEBOUNCE 300ms ─► doSearch(q)
                     │  GET /api/search?q=...
                     ▼
                SearchRepository.search() ─► [BE] SearchController ─► trả {tracks, artists}
                     │
                     ▼
                trackResults LiveData đổi + showingResults=true
                     │
                     ▼
                SearchFragment: đổi sang khung kết quả + vẽ danh sách bài
```

---

## BƯỚC 1 — `SearchFragment` khởi tạo

File: `fragment/SearchFragment.java`

### 1a. Field (dòng 35–41)
```java
private FragmentSearchBinding b;
private SearchViewModel vm;
private MainViewModel mainVm;
private final List<Track> trackResults = new ArrayList<>(); // nguồn cho danh sách kết quả
private HomeTrackRowAdapter resultsAdapter;                  // TÁI DÙNG adapter của Trang chủ!
private boolean shimmerHidden = false;
```
- Lưu ý `HomeTrackRowAdapter` được **dùng lại** ở đây — danh sách kết quả tìm kiếm hiển thị y như danh sách bài ở Home. DRY: không viết adapter mới.

### 1b. Avatar + drawer (dòng 52–61)
Giống hệt HomeFragment (xem file 01 mục 1c): lấy `MainViewModel` theo `requireActivity()` để đồng bộ chữ avatar; bấm avatar mở drawer.

### 1c. 2 RecyclerView + ô tìm (dòng 63–75)
```java
b.rvResults.setLayoutManager(new LinearLayoutManager(getContext()));   // kết quả: dọc
resultsAdapter = new HomeTrackRowAdapter(trackResults, this::openPlayer);
b.rvResults.setAdapter(resultsAdapter);

b.rvBrowseAll.setLayoutManager(new GridLayoutManager(getContext(), 2)); // thể loại: lưới 2 cột
```
- `rvResults` = danh sách bài khi đang tìm. `this::openPlayer` = bấm bài thì mở Player.
- `rvBrowseAll` = lưới thể loại 2 cột khi chưa gõ.

```java
b.etSearch.addTextChangedListener(new TextWatcher() {
    @Override public void onTextChanged(CharSequence s, int start, int before, int count) {
        vm.onQueryChanged(s.toString());   // MỖI KÝ TỰ gõ vào → báo ViewModel
    }
    // beforeTextChanged / afterTextChanged để trống
});
```
- `TextWatcher` bắt **từng lần** chữ trong ô thay đổi (gõ/xoá). Mỗi lần gọi `vm.onQueryChanged(...)`. Nhưng đừng lo gọi mạng liên tục — ViewModel có **debounce** (bước 2).

### 1d. Shimmer + ViewModel + observe (dòng 77–93)
```java
b.shimmerSearchGrid.getRoot().startShimmer();
b.shimmerSearchGrid.getRoot().postDelayed(this::hideShimmer, 4000);

vm = new ViewModelProvider(this, new VmFactory(requireContext())).get(SearchViewModel.class);
vm.trackResults().observe(getViewLifecycleOwner(), this::renderResults);
vm.genres().observe(getViewLifecycleOwner(), genres -> {
    b.rvBrowseAll.setAdapter(new GenreTileAdapter(genres, g -> {
        Intent intent = new Intent(getContext(), GenreDetailActivity.class);
        intent.putExtra(GenreDetailActivity.EXTRA_GENRE_ID, g.getGenreId() != null ? g.getGenreId() : -1L);
        intent.putExtra(GenreDetailActivity.EXTRA_GENRE_NAME, g.getName());
        startActivity(intent);                          // bấm 1 ô thể loại → mở màn Thể loại (file 03)
    }));
    if (genres != null && !genres.isEmpty()) hideShimmer();
});
vm.showingResults().observe(getViewLifecycleOwner(), this::renderModeSwitch);
vm.loadGenresIfNeeded();
```
- **3 thứ được observe:**
  1. `trackResults` → `renderResults` (vẽ danh sách bài).
  2. `genres` → tạo `GenreTileAdapter` cho lưới + mỗi ô bấm vào mở `GenreDetailActivity` (đây là cửa ngõ sang file 03).
  3. `showingResults` (Boolean) → `renderModeSwitch` (chuyển giữa "lưới thể loại" và "danh sách kết quả").
- `vm.loadGenresIfNeeded()` ở cuối: tải danh sách thể loại 1 lần.

### 1e. 3 hàm render (dòng 96–121)
```java
private void renderResults(List<Track> tracks) {
    trackResults.clear();
    if (tracks != null) trackResults.addAll(tracks);
    resultsAdapter.notifyDataSetChanged();
    b.tvResultsHeader.setText(getString(R.string.track_results) + " (" + trackResults.size() + ")");
    b.tvEmpty.setVisibility(trackResults.isEmpty() ? View.VISIBLE : View.GONE);  // không có bài → hiện "trống"
}

private void renderModeSwitch(Boolean showResults) {
    boolean show = Boolean.TRUE.equals(showResults);
    b.defaultContainer.setVisibility(show ? View.GONE : View.VISIBLE);   // lưới thể loại
    b.resultsContainer.setVisibility(show ? View.VISIBLE : View.GONE);   // danh sách kết quả
}

private void openPlayer(Track track) {
    Intent intent = new Intent(getContext(), PlayerActivity.class);
    intent.putExtra("track", track);
    startActivity(intent);
}
```
- `renderResults`: nạp list + cập nhật tiêu đề "(số lượng)" + bật/tắt chữ "không tìm thấy".
- `renderModeSwitch`: bật cái này tắt cái kia — chuyển 2 chế độ.
- `openPlayer`: bấm bài kết quả → mở Player (Người 3) qua Intent kèm `track`.

---

## BƯỚC 2 — `SearchViewModel` (có debounce — phần khó nhất tab này)

File: `viewmodel/SearchViewModel.java`

### 2a. Hằng số + Handler debounce (dòng 24–36)
```java
private static final long DEBOUNCE_MS = 300L;            // chờ 300ms sau khi ngừng gõ
private final Handler handler = new Handler(Looper.getMainLooper());
private Runnable pendingSearch;                            // tác vụ tìm đang "hẹn giờ"
```
- **Debounce là gì?** Nếu gõ "sontung" (7 ký tự) mà mỗi ký tự gọi API thì 7 request → lãng phí. Debounce = "đợi người dùng ngừng gõ 300ms rồi mới tìm".
- `Handler` + `Runnable` là cơ chế "hẹn giờ" của Android: `postDelayed(r, 300)` = chạy `r` sau 300ms.

### 2b. 3 ô LiveData (dòng 38–40)
```java
private final MutableLiveData<List<Track>> trackResults = new MutableLiveData<>(Collections.emptyList());
private final MutableLiveData<List<Genre>> genres = new MutableLiveData<>(Collections.emptyList());
private final MutableLiveData<Boolean> showingResults = new MutableLiveData<>(false);
```
- `trackResults`: bài tìm được. `genres`: lưới thể loại. `showingResults`: đang ở chế độ kết quả hay lưới.

### 2c. `loadGenresIfNeeded` — nạp lưới thể loại (dòng 52–63)
```java
public void loadGenresIfNeeded() {
    if (genresLoaded) return;        // chỉ tải 1 lần
    genresLoaded = true;
    repo.getGenres(new RepoCallback<List<Genre>>() {
        @Override public void onSuccess(List<Genre> data) {
            genres.postValue(prepend(new ArrayList<>(data), PREPEND_LABELS));  // chèn nhãn cứng lên đầu
        }
        @Override public void onError(String message) {
            genres.postValue(buildFallback(FALLBACK_LABELS));  // lỗi mạng → vẫn hiện nhãn cứng
        }
    });
}
```
- Thành công: lấy thể loại thật từ BE, rồi **chèn thêm** mấy ô "Sự kiện trực tiếp / Dành Cho Bạn / Mới phát hành..." (`PREPEND_LABELS`) lên đầu cho giống Spotify.
- Lỗi: không để trống — dựng danh sách "dự phòng" (`FALLBACK_LABELS`: Nhạc/Podcast/Pop/K-Pop...) để lưới vẫn có cái hiện.

### 2d. `onQueryChanged` — chống gọi liên tục (dòng 65–70)
```java
public void onQueryChanged(String query) {
    if (pendingSearch != null) handler.removeCallbacks(pendingSearch);  // huỷ lần tìm đang hẹn
    String trimmed = query == null ? "" : query.trim();
    pendingSearch = () -> doSearch(trimmed);                            // tạo tác vụ mới
    handler.postDelayed(pendingSearch, DEBOUNCE_MS);                    // hẹn 300ms
}
```
- **Đây là tim của debounce.** Mỗi lần gõ: huỷ tác vụ tìm cũ (nếu chưa chạy), hẹn lại 300ms. Chỉ khi người dùng **ngừng gõ đủ 300ms** thì `doSearch` mới thật sự chạy.
- `.trim()` bỏ khoảng trắng thừa.

### 2e. `doSearch` — gọi mạng (dòng 72–89)
```java
private void doSearch(String query) {
    if (query.isEmpty()) {                       // ô trống → quay về lưới thể loại
        showingResults.setValue(false);
        trackResults.setValue(Collections.emptyList());
        return;
    }
    repo.search(query, new RepoCallback<SearchResult>() {
        @Override public void onSuccess(SearchResult data) {
            List<Track> t = data.getTracks();
            trackResults.postValue(t != null ? t : new ArrayList<>());
            showingResults.postValue(true);      // có kết quả → bật chế độ kết quả
        }
        @Override public void onError(String message) {
            showingResults.postValue(true);      // lỗi vẫn chuyển sang chế độ kết quả...
            trackResults.postValue(Collections.emptyList());  // ...nhưng list rỗng → hiện "không tìm thấy"
        }
    });
}
```
- Ô trống (xoá hết chữ) → `showingResults=false` → View tự quay lại lưới thể loại.
- Có chữ → gọi `repo.search(query)`. Kết quả là `SearchResult` (có `tracks` + `artists`); tab này **chỉ dùng `tracks`** (bỏ `artists`).

### 2f. Mấy hàm tạo Genre "ảo" (dòng 91–112)
```java
private static Genre makeGenre(String name) {
    Genre g = new Genre();
    try {
        Field f = Genre.class.getDeclaredField("name");  // dùng reflection vì Genre KHÔNG có setter
        f.setAccessible(true);
        f.set(g, name);
    } catch (Exception ignore) { }
    return g;
}
```
- `Genre` (model) chỉ có getter, không có setter (immutable kiểu nhẹ). Để tạo "ô nhãn cứng" như "Pop", "K-Pop" mà không có dữ liệu BE, code dùng **reflection** ép giá trị vào field `name`. Đây là tiểu xảo để tái dùng class `Genre` cho các ô trang trí.

### 2g. Dọn dẹp (dòng 114–118)
```java
@Override protected void onCleared() {
    super.onCleared();
    if (pendingSearch != null) handler.removeCallbacks(pendingSearch);  // huỷ tác vụ hẹn giờ khi VM chết
}
```
- Khi ViewModel bị huỷ (đóng màn) → gỡ tác vụ debounce còn treo → tránh chạy callback vào view đã chết (memory leak/crash).

---

## BƯỚC 3 — `SearchRepository`

File: `data/repository/SearchRepository.java`. Hai method, cùng khuôn với HomeRepository:
```java
public void search(String query, RepoCallback<SearchResult> cb) {
    api.search(query).enqueue(... 200+body → cb.onSuccess(body); else cb.onError("HTTP "+code) ...);
}
public void getGenres(RepoCallback<List<Genre>> cb) {
    api.getGenres().enqueue(... tương tự ...);
}
```
- `api.search(query)` ↔ `@GET("api/search")` + `@Query("q")` → `GET /api/search?q=...`.
- `api.getGenres()` ↔ `@GET("api/genres")`.

---

## BƯỚC 4 — BACKEND tìm kiếm

File: `controller/SearchController.java`
```java
@GetMapping
public ResponseEntity<?> search(@RequestParam String q) {
    return ResponseEntity.ok(Map.of(
            "tracks",  trackService.search(q),
            "artists", artistService.search(q)
    ));
}
```
- `@RequestParam String q` ↔ `?q=...`.
- Trả về object JSON `{ "tracks": [...], "artists": [...] }` — khớp đúng model `SearchResult` (có `tracks`, `artists`).
- Tìm bài (`trackService.search`) và nghệ sĩ (`artistService.search`). App tab này chỉ dùng `tracks`; phần `artists` đang để dành.

> **Endpoint thể loại** (`GET /api/genres`) thuộc `GenreController` — xem file 03 (vì nó dùng chung với màn Thể loại).

---

## Tóm tắt 1 đoạn

Mở tab → tải sẵn lưới thể loại (`getGenres` + chèn nhãn cứng). Gõ chữ → `TextWatcher` báo từng ký tự, nhưng `SearchViewModel` **debounce 300ms** mới thật sự `GET /api/search?q=` → `SearchController` trả `{tracks, artists}` → ViewModel chỉ lấy `tracks` đổ vào `trackResults` + bật `showingResults=true` → View đổi sang khung kết quả, dùng lại `HomeTrackRowAdapter` để vẽ. Xoá hết chữ → quay về lưới thể loại. Bấm 1 ô thể loại → mở `GenreDetailActivity` (file 03).

Tiếp: **`03_LUONG_THE_LOAI.md`**.
