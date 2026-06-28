# ADAPTER (vẽ từng item) & MODEL

> Đọc sau `03`. File 01–03 nói về **luồng**; file này soi tầng "lá": adapter biến 1 object thành 1 ô trên màn hình, và model là hình dạng dữ liệu.

## 0. RecyclerView + Adapter hoạt động ra sao (nền tảng)

Một `RecyclerView` cần 1 `Adapter`. Adapter phải cài 3 hàm:

1. `onCreateViewHolder(...)` — **tạo** 1 ô trống (thổi 1 layout item). RecyclerView chỉ tạo vừa đủ số ô nhìn thấy + vài cái dự phòng, rồi **tái dùng** khi cuộn.
2. `onBindViewHolder(holder, position)` — **đổ dữ liệu** của phần tử thứ `position` vào ô `holder`. Hàm này chạy lại mỗi khi 1 ô được tái dùng.
3. `getItemCount()` — tổng số phần tử.

`ViewHolder` = "cái khung giữ sẵn tham chiếu tới các view con của 1 ô" (để khỏi `findViewById` lặp lại mỗi lần cuộn).

> **Hệ quả quan trọng của "tái dùng":** một `ViewHolder` lúc trước hiện bài A, cuộn xuống nó bị tái dùng cho bài Z. Nếu trong `onBindViewHolder` bạn gọi mạng để tải ảnh, lúc ảnh A về thì ô đã thành Z → **sai ảnh**. Cách chống: lưu id đang bind (`boundPlaylistId`) và chỉ vẽ khi id còn khớp. Xem mục 2.

---

## 1. Adapter đơn giản nhất — `HomeTrackRowAdapter` (mẫu để hiểu mọi adapter)

File: `adapter/HomeTrackRowAdapter.java`. Vẽ 1 hàng bài hát (ảnh + tên + nghệ sĩ). Dùng ở cả Home và Search.

```java
public class HomeTrackRowAdapter extends RecyclerView.Adapter<HomeTrackRowAdapter.VH> {
    public interface Click { void onClick(Track t); }   // hợp đồng "khi bấm 1 bài"
    private final List<Track> items;                     // dữ liệu
    private final Click click;                            // ai xử lý khi bấm
    public HomeTrackRowAdapter(List<Track> items, Click click) { this.items = items; this.click = click; }
```
- `interface Click` = cách adapter "trả sự kiện ngược ra ngoài". Adapter **không tự biết** bấm bài thì làm gì; nó gọi `click.onClick(t)` và để nơi tạo adapter quyết định (mở Player chẳng hạn).

```java
    public VH onCreateViewHolder(ViewGroup parent, int viewType) {
        return new VH(LayoutInflater.from(parent.getContext())
            .inflate(R.layout.item_track_row, parent, false));   // thổi layout 1 hàng
    }
```
- Tạo ô từ `item_track_row.xml`. `false` = chưa gắn vào parent ngay (RecyclerView tự gắn).

```java
    public void onBindViewHolder(VH h, int pos) {
        Track t = items.get(pos);                                   // phần tử thứ pos
        h.title.setText(t.getTitle() != null ? t.getTitle() : "");  // đổ tên bài
        h.artist.setText(t.getArtistName());                        // đổ tên nghệ sĩ
        if (t.getCoverUrl() != null) {
            Glide.with(h.itemView).load(RetrofitClient.BASE_MEDIA_URL + t.getCoverUrl())
                .placeholder(R.drawable.placeholder_gradient).into(h.cover);  // tải ảnh bìa
        } else {
            h.cover.setImageResource(R.drawable.placeholder_gradient);        // không có ảnh → ảnh chờ
        }
        h.itemView.setOnClickListener(v -> click.onClick(t));       // bấm cả hàng → báo ra ngoài
    }
```
- **Glide** = thư viện tải ảnh từ URL về `ImageView`, tự cache + tự đặt placeholder trong lúc tải. URL ảnh = `BASE_MEDIA_URL + coverUrl` (vì BE chỉ trả đường dẫn tương đối `/images/...`).

```java
    public int getItemCount() { return items.size(); }

    static class VH extends RecyclerView.ViewHolder {
        ImageView cover; TextView title, artist;
        VH(View v) {
            super(v);
            cover  = v.findViewById(R.id.iv_track_cover);
            title  = v.findViewById(R.id.tv_track_title);
            artist = v.findViewById(R.id.tv_track_artist);
        }
    }
}
```
- `VH` nắm sẵn 3 view con; `findViewById` chỉ chạy 1 lần lúc tạo ô.

> **Nhớ khuôn này.** Mọi adapter còn lại đều cùng cấu trúc: `interface Click` + `items` + `onCreateViewHolder(thổi layout)` + `onBindViewHolder(đổ data + set click)` + `VH(giữ view con)`. Khác nhau chỉ ở **layout** và **dữ liệu**.

---

## 2. Adapter có cover ghép 2×2 — `PlaylistCardAdapter` (điểm khó)

File: `adapter/PlaylistCardAdapter.java`. Vẽ thẻ playlist vuông. Đặc biệt: nếu playlist chưa có ảnh bìa riêng thì **ghép 4 ảnh bài hát** thành lưới 2×2.

```java
private final Map<Long, List<Track>> tracksCache = new HashMap<>();  // cache track theo playlistId
private LibraryRepository repo;                                       // để gọi getPlaylistTracks
```

`onCreateViewHolder`: tạo `repo` 1 lần (lazy) rồi thổi `item_playlist_card.xml`.

`onBindViewHolder`:
```java
Playlist p = items.get(pos);
Long pid = p.getPlaylistId();
h.boundPlaylistId = pid;                         // ⭐ ghi nhớ ô này ĐANG bind playlist nào
h.name.setText(p.getName() != null ? p.getName() : "");
String desc = p.getDescription();
h.subtitle.setText(desc != null ? desc : "");
h.subtitle.setVisibility(desc != null && !desc.isEmpty() ? View.VISIBLE : View.GONE);

String coverUrl = p.getCoverUrl();
if (coverUrl != null && !coverUrl.isEmpty()) {
    h.cover.bind(coverUrl, null);               // CÓ ảnh bìa → hiện ảnh
} else {
    List<Track> cached = tracksCache.get(pid);
    if (cached != null) h.cover.bind(null, cached);  // đã cache track → ghép 2x2 ngay
    else { h.cover.bind(null, null); fetchTracksForCover(pid, h); }  // chưa có → gọi mạng
}
h.itemView.setOnClickListener(v -> click.onClick(p));
```

```java
private void fetchTracksForCover(Long playlistId, VH h) {
    repo.getPlaylistTracks(playlistId, new RepoCallback<List<Track>>() {
        @Override public void onSuccess(List<Track> data) {
            tracksCache.put(playlistId, data);                  // lưu cache
            if (Objects.equals(h.boundPlaylistId, playlistId))  // ⭐ chỉ vẽ nếu ô CÒN bind đúng playlist
                h.cover.bind(null, data);
        }
        @Override public void onError(String message) { /* giữ placeholder */ }
    });
}
```
- **`boundPlaylistId` + check `Objects.equals(...)`** chính là cách chống "sai ảnh do tái dùng" đã nói ở mục 0. Khi cuộn nhanh, ảnh về trễ; nếu ô đã bị tái dùng cho playlist khác thì id không khớp → bỏ qua, không vẽ nhầm.
- `cover` là `PlaylistCoverView` (trong `ui/`), một custom view có 2 chế độ: `bind(url, null)` = hiện 1 ảnh; `bind(null, listTrack)` = ghép tối đa 4 ảnh bài thành lưới 2×2.
- `FeaturedVH` trong `HomeFeedAdapter` (banner) dùng **đúng** cơ chế này (cache + boundId).

---

## 3. Adapter có màu động — `GenreTileAdapter`

File: `adapter/GenreTileAdapter.java`. Vẽ ô thể loại nhiều màu trong lưới Tìm kiếm.

```java
private static final int[] FALLBACK_COLORS = { 0xFFE91E63, 0xFF26A69A, ... }; // bảng màu dự phòng
```
`onBindViewHolder`:
```java
Genre g = items.get(pos);
h.name.setText(g.getName() != null ? g.getName() : "");
int color = FALLBACK_COLORS[pos % FALLBACK_COLORS.length];   // màu theo vị trí (xoay vòng)
if (g.getCoverColor() != null) {
    try { color = Color.parseColor(g.getCoverColor()); } catch (Exception ignore) {} // ưu tiên màu từ BE
}
GradientDrawable gd = new GradientDrawable();
gd.setColor(color);
gd.setCornerRadius(12f);          // bo góc
h.itemView.setBackground(gd);     // đặt nền màu cho ô

String coverUrl = g.getCoverUrl();
if (coverUrl != null && !coverUrl.isEmpty()) {
    h.pic.setVisibility(View.VISIBLE);
    Glide.with(h.itemView).load(RetrofitClient.BASE_MEDIA_URL + coverUrl).centerCrop().into(h.pic);
} else {
    h.pic.setVisibility(View.GONE);   // không có ảnh thì chỉ còn nền màu
}
h.itemView.setOnClickListener(v -> click.onClick(g));   // bấm → SearchFragment mở GenreDetail
```
- Màu ô: ưu tiên `coverColor` (hex từ BE), không có thì lấy theo `pos` trong bảng dự phòng → mỗi ô một màu, không bị trùng liền kề.
- `GradientDrawable` được tạo **bằng code** (không phải file XML) để nhuộm nền linh hoạt theo dữ liệu.

---

## 4. Các adapter còn lại — cùng khuôn, gom lại

Tất cả những adapter dưới đây **đều theo khuôn ở mục 1** (interface Click + items + 3 hàm + VH). Bạn chỉ cần biết: chúng vẽ gì, item layout nào, bấm thì gọi gì. Không cần đọc từng dòng vì giống nhau.

| Adapter | Vẽ gì | Hình dạng | Bấm vào |
|---------|-------|-----------|---------|
| `RecentTileAdapter` | ô "Gần đây" | lưới 2 cột, ô chữ nhật | `onTrack` (phát) |
| `ArtistCircleAdapter` | avatar nghệ sĩ tròn | ngang | `onArtist` |
| `RadioCardAdapter` | thẻ radio (nhạc theo nghệ sĩ) | ngang, đổi màu pastel | `onArtist` |
| `AlbumLabelAdapter` | thẻ album + nhãn loại (Album/EP/Đĩa đơn) | ngang | `onAlbum` |
| `AlbumCardAdapter` | thẻ album vuông | ngang | `onAlbum` |
| `TrackCardAdapter` | thẻ bài vuông (dùng ở Genre) | ngang | phát (track, pos) |
| `GenreTileSmallAdapter` | ô thể loại nhỏ (dải "liên quan") | ngang | mở GenreDetail |

> Điểm chung: tất cả đều dùng **Glide** load ảnh `BASE_MEDIA_URL + coverUrl`, và đều "trả sự kiện ra ngoài" qua một interface `Click`. Khi cần sửa giao diện 1 loại thẻ, sửa **layout item tương ứng** + chỉnh trong `onBindViewHolder` của đúng adapter đó.

### Hiệu ứng item xuất hiện — `ItemAnim` (util dùng chung)
Ở `HomeFeedAdapter`/`GenreFeedAdapter` có dòng `ItemAnim.animate(h.itemView, position, lastPosition);` trong `onBindViewHolder`. Đây là util **dùng chung** (không thuộc riêng ai) làm hiệu ứng item trượt/mờ dần khi lần đầu xuất hiện. `lastPosition` là mảng 1 phần tử nhớ vị trí cao nhất đã animate để không lặp khi cuộn ngược lại.

---

## 5. Model (DTO) — hình dạng dữ liệu

Model chỉ là cục dữ liệu, JSON từ BE được Gson dịch vào đây. Tất cả `implements Serializable` để **bỏ vừa Intent** (truyền object giữa các màn).

### `HomeSection` (và song sinh `GenreSectionDto`) — đã giải thích ở file 00 mục 8
Điểm cốt lõi nhắc lại: `items` giữ ở dạng `List<JsonElement>` (JSON thô), chỉ dịch sang `Track/Artist/Album/Playlist` khi adapter biết `kind`. Các hằng `FEATURED`, `TOP_PICKS`, `RADIO`... là tập "nhãn" hợp lệ.

### `Genre`
```java
private Long genreId;
private String name;
private String coverColor;   // hex màu nền ô, vd "#1DB954"
private String coverUrl;     // đường dẫn ảnh bìa, vd "/images/pop.jpg"
```
- Chỉ có **getter**, không setter → gần như immutable. Vì vậy `SearchViewModel.makeGenre` phải dùng reflection để tạo ô nhãn cứng (file 02 mục 2f).

### `GenreFeedDto`
```java
private Genre genre;                    // thông tin thể loại (tên chuẩn, màu, ảnh)
private List<GenreSectionDto> sections; // các dải
```
- Khớp đúng JSON `{ "genre": {...}, "sections": [...] }` từ `GenreFeedService`.

### `SearchResult`
```java
private List<Track> tracks;
private List<Artist> artists;
```
- Khớp JSON `{ "tracks": [...], "artists": [...] }` từ `SearchController`. Tab Tìm kiếm hiện chỉ dùng `tracks`.

### `Track`, `Artist`, `Album`, `Playlist`
- Là model **dùng chung** toàn app (Người 3/4 cũng dùng). Bạn chỉ cần các getter hay gặp: `getTitle/getArtistName/getCoverUrl` (Track), `getName/getArtistId` (Artist), `getAlbumId/getName` (Album), `getPlaylistId/getName/getCoverUrl/getDescription` (Playlist).

---

## 6. Bản đồ "biến đi từ đâu đến đâu" (xâu chuỗi cả mảng)

Lấy ví dụ 1 bài hát trong dải "Gần đây" ở Trang chủ:

```
[MySQL] bảng Play_History
   │ HomeFeedService đọc 10 bản ghi gần nhất → map sang Track entity
   ▼
[BE] HomeSectionDto { kind:"RECENTLY_PLAYED", items:[Track,...] }  → Spring serialize thành JSON
   │ HTTP response
   ▼
[Retrofit] Gson dịch JSON → HomeSection { items: List<JsonElement> (CHƯA dịch sâu) }
   │ HomeRepository.onSuccess → HomeViewModel.sections.postValue
   ▼
[LiveData sections] observer ở HomeFragment chạy → sections list + notifyDataSetChanged
   ▼
[HomeFeedAdapter] getItemViewType thấy kind=RECENTLY_PLAYED → SectionVH
   │ s.asTracks(GSON)  ← ĐÂY là lúc JsonElement mới được dịch thành Track
   ▼
[RecentTileAdapter] onBindViewHolder: t.getTitle()/getCoverUrl() → TextView + Glide
   ▼
Người dùng thấy ô bài hát. Bấm → click.onClick(t) → listener.onTrack(t)
   → HomeFragment.onTrack → Intent("track", t) → PlayerActivity (Người 3)
```

Hiểu được sơ đồ này là bạn đã nắm trọn mảng của mình: **từ bảng DB → service ghép → JSON → model thô → LiveData → adapter dịch & vẽ → sự kiện bấm → mở màn người khác.**

---

## 7. Khi cần SỬA gì thì đụng vào đâu (tra nhanh)

| Muốn | Sửa ở |
|------|-------|
| Thêm/bớt/đổi thứ tự 1 dải Trang chủ | `HomeFeedService.buildFeed` (BE) — thứ tự `sections.add` |
| Thêm 1 loại dải mới (kind mới) cho Home | BE đặt kind mới **+** thêm `case` trong `HomeFeedAdapter.SectionVH.bind` (đúng `as...()`) |
| Đổi giao diện 1 loại thẻ | layout `item_*.xml` + `onBindViewHolder` của adapter tương ứng |
| Đổi 5 dải màn Thể loại | `GenreFeedService.buildFeed` (BE) |
| Đổi thời gian chờ khi gõ tìm | `SearchViewModel.DEBOUNCE_MS` |
| Thêm nhãn cứng trong lưới Tìm kiếm | `SearchViewModel.PREPEND_LABELS` / `FALLBACK_LABELS` |
| Đổi màu ô thể loại | `Genre.coverColor` (BE seed) hoặc `GenreTileAdapter.FALLBACK_COLORS` |

Hết phần Người 2. 🎉
