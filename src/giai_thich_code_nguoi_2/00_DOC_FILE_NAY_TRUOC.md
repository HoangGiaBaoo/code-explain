# NGƯỜI 2 — GIẢI THÍCH CODE (đọc file này trước)

> Mảng của bạn: **Trang chủ + Tìm kiếm + Thể loại**. Đây là 2 tab "mặt tiền" của app.
> Mục tiêu của bộ tài liệu này: đọc xong bạn hiểu **từng dòng code**, biết **một biến sinh ra ở đâu, đi qua những lớp nào, rồi cuối cùng hiện lên màn hình thế nào**.

---

## 0. Đọc theo thứ tự nào

| Bước | File | Nội dung |
|------|------|----------|
| 1 | `00_DOC_FILE_NAY_TRUOC.md` (file này) | Kiến trúc tổng + 8 khái niệm nền PHẢI hiểu trước |
| 2 | `01_LUONG_TRANG_CHU.md` | Tab Trang chủ — luồng đầy đủ từ mở app → gọi API → vẽ feed |
| 3 | `02_LUONG_TIM_KIEM.md` | Tab Tìm kiếm — gõ chữ → debounce → kết quả; lưới thể loại |
| 4 | `03_LUONG_THE_LOAI.md` | Bấm 1 ô thể loại → màn chi tiết thể loại |
| 5 | `04_ADAPTER_VA_MODEL.md` | Các adapter (vẽ từng item) + model (DTO) + cách parse JSON đa kiểu |

> **Lời khuyên:** đọc xong mục 1–8 bên dưới rồi mới qua file 01. Nếu nhảy thẳng vào 01 mà chưa nắm "LiveData", "enqueue", "RepoCallback" thì sẽ rối.

---

## 1. App này xếp lớp thế nào (kiến trúc MVVM)

Mỗi màn hình được chia làm 4 lớp, dữ liệu chạy **một chiều** theo mũi tên:

```
[View]            [ViewModel]            [Repository]            [Network]
Fragment/Activity → ViewModel (LiveData) → Repository (gói API) → ApiService (Retrofit) → BACKEND
        ↑                  |                                                                    |
        └────── observe ───┘ ←──────────── trả data ngược về (callback) ←──────────────────────┘
```

- **View** (`HomeFragment`, `SearchFragment`, `GenreDetailActivity`): chỉ lo **vẽ giao diện** và **bắt sự kiện bấm**. **Không** gọi mạng, **không** giữ dữ liệu nghiệp vụ.
- **ViewModel** (`HomeViewModel`, `SearchViewModel`, `GenreDetailViewModel`): giữ **trạng thái** (state) trong các ô `LiveData`. Nhận lệnh từ View, gọi Repository, rồi nhét kết quả vào LiveData. Sống sót qua việc xoay màn hình.
- **Repository** (`HomeRepository`, `SearchRepository`, `LibraryRepository`): bọc Retrofit lại cho gọn, biến kết quả mạng thành `onSuccess`/`onError`.
- **Network** (`ApiService`): **interface** khai báo các endpoint. Retrofit tự sinh code gọi HTTP.
- **Model** (`HomeSection`, `Genre`, `Track`...): chỉ là cục dữ liệu (POJO), không có logic.

> **Vì sao tách lớp?** Để View khỏi phình to và để đổi nguồn dữ liệu mà không phải sửa giao diện. Đây là yêu cầu kiến trúc của cả dự án (xem `app/.claude/CLAUDE.md`).

---

## 2. ViewBinding — `b.` là cái gì

Trong code bạn sẽ thấy khắp nơi viết `b.rvHomeFeed`, `b.etSearch`, `b.shimmerHome`...

- Với mỗi file layout XML, Android tự sinh ra một class "Binding". Ví dụ `fragment_home.xml` → class `FragmentHomeBinding`.
- Mỗi view trong XML có `android:id="@+id/rv_home_feed"` sẽ thành field `b.rvHomeFeed` (đổi snake_case → camelCase).
- `b = FragmentHomeBinding.inflate(...)` = "thổi phồng" file XML thành cây View thật + nối sẵn id.
- Nhờ vậy **không cần `findViewById`** nữa.

> ⚠️ Khi Android Studio báo đỏ kiểu *"Cannot resolve method getRoot()"* mà gradle build vẫn sạch → đó là **lỗi giả của IDE** (cache binding cũ). Bấm **Sync Project / Rebuild** là hết, KHÔNG phải lỗi code.

---

## 3. LiveData — "ô dữ liệu biết tự báo"

`LiveData<T>` là một ô chứa giá trị kiểu `T`, **và** khi giá trị đổi, nó **tự động báo** cho ai đang "lắng nghe".

```java
// Trong ViewModel: khai báo ô có thể ghi (Mutable)
private final MutableLiveData<List<HomeSection>> sections = new MutableLiveData<>(Collections.emptyList());

// Cho View đọc nhưng KHÔNG cho ghi → trả ra bản chỉ-đọc (LiveData, bỏ chữ Mutable)
public LiveData<List<HomeSection>> sections() { return sections; }
```

```java
// Trong View (Fragment): "lắng nghe" ô đó
vm.sections().observe(getViewLifecycleOwner(), data -> {
    // khối này chạy MỖI KHI sections đổi giá trị
});
```

Hai cách "đổ" giá trị vào LiveData:
- `setValue(x)` — **phải gọi từ luồng chính (main/UI thread)**.
- `postValue(x)` — gọi từ **luồng nền** cũng được (vd trong callback mạng). Nó tự đẩy về main thread.

> Quy tắc nhớ: trong callback của Retrofit thường dùng `postValue` cho an toàn. Trong sự kiện bấm nút (đang ở main thread) thì `setValue` cũng được.

`getViewLifecycleOwner()` = "gắn việc lắng nghe vào vòng đời của Fragment". Khi Fragment bị huỷ, observer tự gỡ → tránh rò rỉ bộ nhớ.

---

## 4. Retrofit + `enqueue` — gọi mạng KHÔNG chặn UI

`ApiService` chỉ là **interface**. Mỗi method gắn 1 annotation mô tả HTTP:

```java
@GET("api/home/feed")
Call<List<HomeSection>> homeFeed(@Query("filter") String filter);
```

- `@GET("api/home/feed")` → gọi `GET .../musicapp/api/home/feed`.
- `@Query("filter")` → nối thành `?filter=music` (nếu `filter="music"`); nếu `filter=null` thì Retrofit **bỏ luôn** tham số đó.
- Trả về `Call<List<HomeSection>>` = "một cuộc gọi *chưa* chạy", kết quả sẽ là `List<HomeSection>`.

Gọi thật bằng `.enqueue(...)` = **chạy bất đồng bộ** (nền), KHÔNG đứng chờ → UI không bị đơ:

```java
api.homeFeed(filter).enqueue(new Callback<List<HomeSection>>() {
    @Override public void onResponse(Call<...> c, Response<...> r) {
        // mạng trả về (có thể 200, 404, 500...)
        if (r.isSuccessful() && r.body() != null) cb.onSuccess(r.body());
        else cb.onError("HTTP " + r.code());
    }
    @Override public void onFailure(Call<...> c, Throwable t) {
        // không gọi tới server được (mất mạng, sai IP, server tắt...)
        cb.onError(t.getMessage());
    }
});
```

- `onResponse`: server **có** trả lời. Nhưng "có trả lời" ≠ "thành công" → phải check `r.isSuccessful()` (mã 2xx).
- `onFailure`: **không** kết nối được tới server (mất Wi-Fi, sai IP, backend tắt...).

---

## 5. `RepoCallback` — "ống nói chuyện" giữa Repository và ViewModel

Repository không được biết gì về LiveData/Android. Nên nó báo kết quả ngược lên bằng 1 interface tự định nghĩa cực đơn giản (`data/RepoCallback.java`):

```java
public interface RepoCallback<T> {
    void onSuccess(T data);
    void onError(String message);
}
```

Luồng: ViewModel gọi `repo.getFeed(filter, callback)` → Repository gọi mạng → khi xong, Repository gọi `callback.onSuccess(data)` hoặc `callback.onError(msg)` → ViewModel nghe được, đổ vào LiveData → View vẽ.

> Hãy hình dung `RepoCallback` như **số điện thoại ViewModel đưa cho Repository**: "xong việc thì gọi lại số này".

---

## 6. `Event<T>` — sự kiện chỉ-xảy-ra-một-lần

LiveData có một nhược điểm: khi xoay màn hình, observer **được phát lại** giá trị cuối cùng. Với *dữ liệu* (list bài hát) thì tốt. Nhưng với *sự kiện* (hiện Snackbar lỗi, điều hướng) thì **không** muốn lặp lại.

`data/Event.java` bọc giá trị kèm cờ `handled`:

```java
public void consume(Consumer<T> action) {
    T value = getIfNotHandled();   // lần đầu: trả content; các lần sau: trả null
    if (value != null) action.accept(value);
}
```

Trong `HomeViewModel` lỗi feed được bọc `Event<String>`:
```java
private final MutableLiveData<Event<String>> errorEvent = new MutableLiveData<>();
```
Bên View:
```java
vm.errorEvent().observe(getViewLifecycleOwner(), e -> e.consume(msg -> hideShimmer()));
// → chỉ chạy hideShimmer() đúng 1 lần cho mỗi lỗi, không lặp khi xoay màn
```

---

## 7. `Resource<T>` — gói trạng thái LOADING / SUCCESS / ERROR

Có màn cần phân biệt 3 trạng thái rõ ràng (đang tải → hiện shimmer; xong → hiện data; lỗi → hiện thông báo). Lúc đó dùng `data/Resource.java`:

```java
public enum Status { LOADING, SUCCESS, ERROR }
public final Status status;
@Nullable public final T data;
@Nullable public final String message;
```

Tạo bằng 3 hàm tĩnh: `Resource.loading(null)`, `Resource.success(data)`, `Resource.error(msg, null)`.

> Trong mảng của bạn: **Trang chủ & Tìm kiếm KHÔNG dùng Resource** (chúng tự xử lý shimmer bằng tay + nuốt lỗi êm). Chỉ **màn Thể loại** (`GenreDetailViewModel`) dùng `Resource` để bật/tắt shimmer theo `status`. Xem file 03.

---

## 8. ⭐ "Feed đa kiểu" — mẹo `JsonElement` quan trọng nhất của bạn

Đây là điểm khó/đặc biệt nhất trong mảng của bạn, hiểu chỗ này là hiểu 80% Trang chủ.

**Vấn đề:** API `/api/home/feed` trả về một mảng các "section" (dải ngang). Nhưng mỗi section chứa loại item **khác nhau**:
- section "Gần đây" chứa **Track** (bài hát),
- section "Nghệ sĩ phổ biến" chứa **Artist**,
- section "Album nổi tiếng" chứa **Album**,
- section "Tập luyện/Vui vẻ..." chứa **Playlist**.

JSON nó như này (rút gọn):
```json
[
  { "kind": "RECENTLY_PLAYED",  "title": "Gần đây",          "items": [ {bài hát...}, {bài hát...} ] },
  { "kind": "POPULAR_ARTISTS",  "title": "Nghệ sĩ phổ biến", "items": [ {nghệ sĩ...} ] },
  { "kind": "MOOD_PLAYLIST",    "title": "Tập luyện",        "items": [ {playlist...} ] }
]
```

**Cách giải:** model `HomeSection` KHÔNG ép `items` về một kiểu cố định. Nó giữ `items` ở dạng **JSON thô** (`List<JsonElement>`) — tức "chưa dịch":

```java
private List<JsonElement> items;   // JSON thô, chưa biết là Track hay Artist
```

Đến khi adapter biết `kind` là gì, **lúc đó mới dịch** sang đúng kiểu bằng helper `as...()`:

```java
public List<Track>  asTracks(Gson gson)  { return parseList(gson, Track.class); }
public List<Artist> asArtists(Gson gson) { return parseList(gson, Artist.class); }
public List<Album>  asAlbums(Gson gson)  { return parseList(gson, Album.class); }
public List<Playlist> asPlaylists(Gson gson) { return parseList(gson, Playlist.class); }
```

`parseList` chỉ lặp qua từng phần tử JSON và nhờ `Gson` dịch sang class yêu cầu, lỗi 1 phần tử thì bỏ qua phần tử đó chứ không sập cả màn:

```java
private <T> List<T> parseList(Gson gson, Class<T> cls) {
    List<T> out = new ArrayList<>();
    if (items == null) return out;
    for (JsonElement e : items) {
        if (e == null || e.isJsonNull()) continue;
        try { out.add(gson.fromJson(e, cls)); } catch (Exception ignore) {}
    }
    return out;
}
```

> **Tóm tắt 1 câu:** `kind` là "nhãn" cho biết section này chứa gì; adapter đọc `kind` rồi gọi đúng `as...()` để dịch JSON thô thành list đúng kiểu, rồi giao cho adapter con vẽ. (Genre Detail dùng y hệt mẹo này qua `GenreSectionDto`.)

> Lưu ý: `gson` truyền vào luôn là `RetrofitClient.GSON` — **cùng một** bộ Gson với lúc Retrofit parse response, để quy tắc dịch nhất quán.

---

## 9. Vài địa chỉ hằng số hay gặp

- `RetrofitClient.BASE_URL = "http://192.168.1.13:8080/musicapp/"` — gốc của mọi API.
- `RetrofitClient.BASE_MEDIA_URL = "http://192.168.1.13:8080/musicapp"` — gốc của ảnh/nhạc. Ảnh có `coverUrl="/images/abc.jpg"` → URL đầy đủ = `BASE_MEDIA_URL + coverUrl`.
- `RetrofitClient.GSON` — bộ parser JSON dùng chung.

> Khi chạy máy thật, `192.168.1.13` là IP LAN của laptop chạy backend. Điện thoại phải **cùng Wi-Fi**, backend phải bật, mở cổng 8080.

Xong phần nền. Qua **`01_LUONG_TRANG_CHU.md`**.
