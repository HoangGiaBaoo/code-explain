# LUỒNG CHI TIẾT THỂ LOẠI (Genre Detail)

> Đọc sau `02`. Vào màn này bằng cách: tab Tìm kiếm → bấm 1 ô trong lưới "Duyệt tìm tất cả".
> Màn này là **Activity riêng** (không phải Fragment trong Main), có **header đổi màu theo bìa** (Palette) và feed nhiều dải giống Trang chủ thu nhỏ.

## Bản đồ luồng

```
SearchFragment (lưới thể loại) ─ bấm ô ─► Intent kèm (genreId, genreName)
        │
        ▼
GenreDetailActivity.onCreate()                 (1) đọc Intent, dựng adapter, gọi vm.load(id)
        │
        ▼
GenreDetailViewModel.load(genreId)             (2) phát Resource.loading → gọi repo
        │
        ▼
LibraryRepository.getGenreFeed(id)             (3) GET /api/genres/{id}/feed
        │
        ▼
[BE] GenreController.getFeed()                 (4) lấy userId từ JWT
        │
        ▼
GenreFeedService.buildFeed(id, userId)         (5) ghép 5 dải, trả GenreFeedDto
        │  (JSON về)
        ▼
ViewModel: feed.postValue(Resource.success)    (6)
        │
        ▼
GenreDetailActivity.renderFeed()               (7) tắt shimmer, set màu header, đổ sections
        │
        ▼
GenreFeedAdapter                               (8) đọc kind → adapter con → VẼ
```

> So với Trang chủ, khác biệt chính: dùng **`Resource`** (LOADING/SUCCESS/ERROR) thay vì nuốt lỗi êm, và có **Palette đổi màu header**.

---

## BƯỚC 0 — Cửa vào (nhắc lại từ file 02)

Trong `SearchFragment`, observer `genres` tạo `GenreTileAdapter`, mỗi ô bấm:
```java
Intent intent = new Intent(getContext(), GenreDetailActivity.class);
intent.putExtra(GenreDetailActivity.EXTRA_GENRE_ID, g.getGenreId() != null ? g.getGenreId() : -1L);
intent.putExtra(GenreDetailActivity.EXTRA_GENRE_NAME, g.getName());
startActivity(intent);
```
- Truyền **2 mảnh dữ liệu** qua Intent: `genreId` (số) và `genreName` (chuỗi). `genreName` chỉ để **hiện tạm tiêu đề** trong lúc chờ feed; tên chuẩn sẽ được ghi đè khi feed về.
- Nếu `genreId` null (ô nhãn cứng như "Pop" không có id) → gửi `-1L` → màn sẽ báo lỗi nhẹ (vì BE không tìm thấy genre -1). Đây là giới hạn đã biết của các ô nhãn cứng.

---

## BƯỚC 1 — `GenreDetailActivity.onCreate`

File: `GenreDetailActivity.java`

### 1a. Inflate + đọc Intent (dòng 47–57)
```java
b = ActivityGenreDetailBinding.inflate(getLayoutInflater());
setContentView(b.getRoot());

long genreId = getIntent().getLongExtra(EXTRA_GENRE_ID, -1);     // lấy id từ Intent (mặc định -1)
String genreName = getIntent().getStringExtra(EXTRA_GENRE_NAME); // lấy tên tạm

setSupportActionBar(b.toolbar);
if (getSupportActionBar() != null) getSupportActionBar().setDisplayHomeAsUpEnabled(true); // nút back ←

b.collapsingToolbar.setTitle(genreName != null ? genreName : "");  // tiêu đề tạm
```
- `getLongExtra(EXTRA_GENRE_ID, -1)`: chính là `genreId` mà SearchFragment đặt vào. `-1` là giá trị mặc định nếu thiếu.
- `CollapsingToolbarLayout` = thanh tiêu đề **co lại khi cuộn** (Spotify style). Tiêu đề tạm = `genreName`.

### 1b. RecyclerView + shimmer (dòng 59–63)
```java
adapter = new GenreFeedAdapter(sections);                 // adapter cho feed thể loại
b.rvSections.setLayoutManager(new LinearLayoutManager(this));
b.rvSections.setAdapter(adapter);
b.shimmerGenre.getRoot().startShimmer();                  // bật khung xương
```
- `sections` (field `List<GenreSectionDto>`) dùng chung địa chỉ với adapter (giống cơ chế ở Home).

### 1c. ViewModel + observe + load (dòng 65–67)
```java
vm = new ViewModelProvider(this, new VmFactory(this)).get(GenreDetailViewModel.class);
vm.feed().observe(this, this::renderFeed);   // observe ô feed (kiểu Resource)
vm.load(genreId);                            // bắt đầu tải
```
- `observe(this, ...)` — ở Activity dùng thẳng `this` làm lifecycle owner (Fragment thì dùng `getViewLifecycleOwner()`).
- `vm.load(genreId)` — phát súng lệnh, truyền id vào ViewModel.

---

## BƯỚC 2 — `GenreDetailViewModel.load`

File: `viewmodel/GenreDetailViewModel.java`
```java
private final MutableLiveData<Resource<GenreFeedDto>> feed = new MutableLiveData<>();
private boolean loaded = false;

public void load(long genreId) {
    if (loaded) return;                    // idempotent: xoay màn không tải lại
    loaded = true;
    feed.setValue(Resource.loading(null)); // 1) phát trạng thái ĐANG TẢI ngay
    repo.getGenreFeed(genreId, new RepoCallback<GenreFeedDto>() {
        @Override public void onSuccess(GenreFeedDto data) {
            feed.postValue(Resource.success(data));      // 2) THÀNH CÔNG
        }
        @Override public void onError(String message) {
            feed.postValue(Resource.error(message, null)); // 3) LỖI
        }
    });
}
```
- **Khác Home:** ở đây dùng `Resource` để bọc trạng thái. 3 lần phát:
  1. `Resource.loading(null)` ngay lập tức → View hiện shimmer.
  2. `Resource.success(data)` khi có dữ liệu → View vẽ.
  3. `Resource.error(...)` khi lỗi → View hiện Snackbar.
- `loaded` chống tải lại khi xoay màn.

> Vì sao Home nuốt lỗi còn Genre báo lỗi? Home có rất nhiều dải, lỗi 1 phần vẫn còn cái khác để xem; còn Genre Detail mà lỗi thì **trống trơn**, nên cần báo cho người dùng biết.

---

## BƯỚC 3 — `LibraryRepository.getGenreFeed`

File: `data/repository/LibraryRepository.java`
```java
public void getGenreFeed(long genreId, RepoCallback<GenreFeedDto> cb) {
    enqueue(api.getGenreFeed(genreId), cb);
}
```
- Ngắn vì dùng helper chung `enqueue(...)`:
```java
private static <T> void enqueue(Call<T> call, RepoCallback<T> cb) {
    call.enqueue(new Callback<T>() {
        @Override public void onResponse(Call<T> c, Response<T> r) {
            if (r.isSuccessful() && r.body() != null) cb.onSuccess(r.body());
            else cb.onError("HTTP " + r.code());
        }
        @Override public void onFailure(Call<T> c, Throwable t) { cb.onError(safeMessage(t)); }
    });
}
```
- `enqueue` là khuôn callback chung cho **mọi** API trong `LibraryRepository` (DRY). Khác `HomeRepository`/`SearchRepository` ở chỗ chúng viết callback lặp lại từng method; `LibraryRepository` gom thành 1 helper generic `<T>`.

> ⚠️ Ghi chú phối hợp: endpoint genre là **của bạn** (Người 2), nhưng nó nằm trong `LibraryRepository` do Người 4 quản. Bạn chỉ dùng method `getGenreFeed`, không cần sửa file repo này.

`api.getGenreFeed(genreId)` ↔ `@GET("api/genres/{id}/feed")` → `GET /api/genres/5/feed`.

---

## BƯỚC 4–5 — BACKEND ghép feed thể loại

### `GenreController` (BE)
```java
@GetMapping("/{id}/feed")
public ResponseEntity<?> getFeed(@PathVariable Long id, @AuthenticationPrincipal UserDetails userDetails) {
    Long userId = userRepository.findByUsername(userDetails.getUsername()).orElseThrow().getUserId();
    return ResponseEntity.ok(genreFeedService.buildFeed(id, userId));
}
```
- `@PathVariable Long id` ↔ phần `{id}` trong URL (= genreId).
- Lấy userId từ JWT (giống Home). Gọi service ghép feed.
- File này cũng có `GET /api/genres` (danh sách thể loại cho lưới Tìm kiếm) và `GET /api/genres/{id}/tracks`.

### `GenreFeedService.buildFeed` (BE) — ghép 5 dải
```java
Genre genre = genreRepository.findById(genreId).orElseThrow(...); // không có genre → ném lỗi → BE trả lỗi
String name = genre.getName();
List<GenreSectionDto> sections = new ArrayList<>();
```
Rồi `addSection(...)` 5 lần, mỗi dải 1 `kind`:

| Thứ tự | kind | nội dung |
|--------|------|----------|
| 1 | `POPULAR_PLAYLISTS` | "Danh sách phát {name} phổ biến" — playlist curated |
| 2 | `NEW_RELEASES` | "Những bản phát hành {name} mới" — album theo genre |
| 3 | `POPULAR_TRACKS` | "Bài hát {name} nổi bật" — track theo genre, sort theo playCount |
| 4 | `POPULAR_ARTISTS` | "Nghệ sĩ {name} nổi bật" — nghệ sĩ theo genre |
| 5 | `RELATED_GENRES` | "Thể loại liên quan" — các genre khác |

```java
private void addSection(List<GenreSectionDto> sections, String kind, String title, List<?> items) {
    if (items == null || items.isEmpty()) return;     // bỏ dải rỗng (giống Home)
    sections.add(GenreSectionDto.builder().kind(kind).title(title).items(items).build());
}
```
- Cuối cùng:
```java
return GenreFeedDto.builder()
        .genre(GenreResponse.from(genre))  // thông tin genre (tên chuẩn, màu, ảnh bìa)
        .sections(sections)
        .build();
```
- `GenreFeedDto` (BE) = `{ genre: {...}, sections: [...] }`, khớp model Android `GenreFeedDto` (có `genre` + `sections`).

---

## BƯỚC 6–7 — Render: shimmer, màu header, đổ data

### `renderFeed` — xử lý 3 trạng thái Resource (Activity dòng 70–85)
```java
private void renderFeed(Resource<GenreFeedDto> res) {
    if (res == null) return;
    switch (res.status) {
        case LOADING: showShimmer(true); break;
        case SUCCESS: showShimmer(false); bindFeed(res.data); break;
        case ERROR:   showShimmer(false);
                      Snackbar.make(b.getRoot(), R.string.error_network, Snackbar.LENGTH_SHORT).show();
                      break;
    }
}
```
- Đây là chỗ `Resource` phát huy: LOADING → shimmer; SUCCESS → vẽ; ERROR → Snackbar đỏ.

### `showShimmer` (dòng 87–97): bật/tắt khung xương, ẩn/hiện list tương ứng.

### `bindFeed` — đổ data + đặt tiêu đề chuẩn (dòng 99–111)
```java
private void bindFeed(GenreFeedDto feed) {
    if (feed == null) return;
    Genre g = feed.getGenre();
    if (g != null) {
        if (g.getName() != null && !g.getName().isEmpty()) b.collapsingToolbar.setTitle(g.getName()); // tên CHUẨN ghi đè tên tạm
        applyHeader(g);   // đặt màu + ảnh bìa header
    }
    sections.clear();
    if (feed.getSections() != null) sections.addAll(feed.getSections());
    adapter.notifyDataSetChanged();  // vẽ lại feed
}
```
- Tiêu đề tạm (từ Intent) bị thay bằng tên chuẩn từ BE.
- Đổ `sections` rồi báo adapter vẽ.

### `applyHeader` + Palette — phần "đẹp" (dòng 118–151)
```java
private void applyHeader(Genre g) {
    int color = resolveColor(g.getCoverColor());        // màu nền từ coverColor (hex) hoặc màu mặc định
    b.ivCover.setBackgroundColor(color);
    b.collapsingToolbar.setContentScrimColor(color);     // màu phủ khi toolbar co lại
    b.collapsingToolbar.setStatusBarScrimColor(color);   // màu status bar khi co lại

    String coverUrl = g.getCoverUrl();
    if (coverUrl == null || coverUrl.isEmpty()) return;  // không có ảnh → dừng ở màu nền
    String url = RetrofitClient.BASE_MEDIA_URL + coverUrl;  // ghép URL ảnh đầy đủ
    Glide.with(this).load(url).placeholder(R.drawable.placeholder_gradient).centerCrop().into(b.ivCover);

    // tải bitmap lần nữa để rút màu chủ đạo bằng Palette
    Glide.with(this).asBitmap().load(url).into(new CustomTarget<Bitmap>() {
        @Override public void onResourceReady(Bitmap resource, Transition<? super Bitmap> t) { applyPalette(resource); }
        @Override public void onLoadCleared(Drawable placeholder) { }
    });
}

private void applyPalette(Bitmap bitmap) {
    Palette.from(bitmap).generate(palette -> {
        if (palette == null) return;
        int c = palette.getDarkVibrantColor(palette.getDarkMutedColor(0)); // ưu tiên màu tối-rực, fallback tối-dịu
        if (c == 0) return;
        b.collapsingToolbar.setContentScrimColor(c);
        b.collapsingToolbar.setStatusBarScrimColor(c);
    });
}
```
- **Palette**: thư viện đọc ảnh bìa và rút ra "màu chủ đạo" để nhuộm header → mỗi thể loại một tông màu hợp ảnh. Đây cũng là kỹ thuật màn Player (Người 3) dùng — học chỗ này hiểu luôn bên kia.
- `resolveColor`: nếu `coverColor` parse được (hex như `#1DB954`) thì dùng, không thì lấy `R.color.bg_secondary`.

```java
@Override public boolean onOptionsItemSelected(MenuItem item) {
    if (item.getItemId() == android.R.id.home) { finish(); return true; } // bấm back ← → đóng Activity
    return super.onOptionsItemSelected(item);
}
```

---

## BƯỚC 8 — `GenreFeedAdapter` vẽ các dải

File: `adapter/GenreFeedAdapter.java`. Giống `HomeFeedAdapter` nhưng đơn giản hơn (mọi dải đều là "header + RecyclerView ngang", chỉ 1 layout `item_genre_section`).

### 8a. View type theo kind (dòng 37–63)
Khai báo 6 hằng `VT_*` và `getItemViewType` map `kind` → số. Thực ra mọi loại đều dùng chung 1 layout, nên view type ở đây chủ yếu giúp RecyclerView tái dùng đúng nhóm.

### 8b. `bind` — chọn adapter con (dòng 89–126)
```java
void bind(GenreSectionDto s) {
    title.setText(s.getTitle() != null ? s.getTitle() : "");
    rv.setLayoutManager(new LinearLayoutManager(ctx, RecyclerView.HORIZONTAL, false));  // luôn ngang
    switch (kind) {
        case POPULAR_PLAYLISTS: rv.setAdapter(new PlaylistCardAdapter(s.asPlaylists(GSON), p -> openPlaylist(ctx, p))); break;
        case NEW_RELEASES:      rv.setAdapter(new AlbumCardAdapter(s.asAlbums(GSON),  a -> openAlbum(ctx, a))); break;
        case POPULAR_TRACKS:    rv.setAdapter(new TrackCardAdapter(s.asTracks(GSON), (t,pos) -> playTrack(ctx,t,tracks,pos))); break;
        case POPULAR_ARTISTS:   rv.setAdapter(new ArtistCircleAdapter(s.asArtists(GSON), a -> openArtist(ctx, a))); break;
        case RELATED_GENRES:    rv.setAdapter(new GenreTileSmallAdapter(s.asGenres(GSON), g -> openGenre(ctx, g))); break;
        default:                rv.setAdapter(null); break;
    }
}
```
- Y hệt tinh thần Home: đọc `kind`, gọi `as...()` để dịch JSON thô (file 00 mục 8), chọn adapter con.
- Bảng tra:

| kind | adapter con | item | bấm vào |
|------|-------------|------|---------|
| `POPULAR_PLAYLISTS` | `PlaylistCardAdapter` | Playlist | mở Playlist (Người 4) |
| `NEW_RELEASES` | `AlbumCardAdapter` | Album | mở Album (Người 4) |
| `POPULAR_TRACKS` | `TrackCardAdapter` | Track | **phát nhạc** |
| `POPULAR_ARTISTS` | `ArtistCircleAdapter` | Artist | mở Nghệ sĩ (Người 3) |
| `RELATED_GENRES` | `GenreTileSmallAdapter` | Genre | mở Genre Detail khác (đệ quy) |

### 8c. Navigation trong ViewHolder (dòng 130–156)
Khác Home (Fragment làm listener), ở đây **ViewHolder tự điều hướng** vì là Activity riêng:
```java
private void openPlaylist(Context ctx, Playlist p) { NavHelper.openPlaylist(ctx, p.getPlaylistId(), p.getName()); }
private void openAlbum(Context ctx, Album a)       { NavHelper.openAlbum(ctx, a.getAlbumId()); }
private void openArtist(Context ctx, Artist a)     { NavHelper.openArtist(ctx, a.getArtistId()); }
private void openGenre(Context ctx, Genre g)       { /* Intent sang GenreDetailActivity khác */ }
private void playTrack(Context ctx, Track track, List<Track> queue, int position) {
    PlayerManager.getInstance().play(ctx, track, queue, position);  // nạp hàng đợi + phát (Người 3)
    ctx.startActivity(new Intent(ctx, PlayerActivity.class));        // mở màn Player
}
```
- `POPULAR_TRACKS` đặc biệt: bấm bài là **phát ngay** qua `PlayerManager` (singleton của Người 3), truyền cả **danh sách** làm hàng đợi và `position` của bài bấm → next/prev hoạt động trong danh sách đó. Rồi mở `PlayerActivity`.
- `openGenre` cho phép nhảy từ thể loại này sang thể loại liên quan (lặp lại chính màn này).

---

## Tóm tắt 1 đoạn

Bấm ô thể loại → Intent kèm `(genreId, genreName)` mở `GenreDetailActivity` → `GenreDetailViewModel.load` phát `Resource.loading` rồi `LibraryRepository.getGenreFeed` → `GET /api/genres/{id}/feed` → `GenreController` lấy userId, `GenreFeedService` ghép 5 dải → `GenreFeedDto{genre, sections}` về → ViewModel phát `Resource.success` → Activity tắt shimmer, đặt tên chuẩn + nhuộm header bằng Palette, đổ `sections` → `GenreFeedAdapter` đọc `kind` chọn adapter con để vẽ; bấm bài thì phát qua `PlayerManager`, bấm album/playlist/nghệ sĩ thì `NavHelper` mở màn người khác.

Tiếp: **`04_ADAPTER_VA_MODEL.md`** (giải thích tầng "lá" — adapter vẽ từng item — và các model).
