# NGƯỜI 3 — GIẢI THÍCH CODE (đọc file này trước)

> Mảng của bạn: **Trình phát nhạc + Lời bài hát + Nghệ sĩ + "Nhạc của tôi" (đã thích / đang theo dõi / nghe gần đây)**.
> Đây là mảng **kỹ thuật sâu nhất** dự án: bạn sở hữu **bộ máy phát nhạc ExoPlayer** mà cả app dùng chung.
> Mục tiêu bộ tài liệu: đọc xong hiểu **từng dòng**, biết **âm thanh chảy từ file trên server → ExoPlayer → loa** và **trạng thái phát lan ra mọi màn hình** thế nào.

---

## 0. Đọc theo thứ tự nào

| Bước | File | Nội dung |
|------|------|----------|
| 1 | `00_DOC_FILE_NAY_TRUOC.md` (file này) | Kiến trúc + 9 khái niệm nền PHẢI hiểu trước |
| 2 | `01_PLAYER_MANAGER.md` ⭐ | **Đọc kỹ nhất** — bộ máy phát nhạc singleton, mọi thứ phụ thuộc nó |
| 3 | `02_LUONG_TRINH_PHAT.md` | Màn Player: bấm phát → nghe tiếng → seekbar/like/follow/shuffle |
| 4 | `03_LOI_BAI_HAT.md` | Parse LRC + lời chạy theo nhạc (teaser ở Player + màn Lyrics đầy đủ) |
| 5 | `04_LUONG_NGHE_SI.md` | Màn chi tiết Nghệ sĩ (kế thừa BaseDetailFragment, nạp hoãn) |
| 6 | `05_NHAC_CUA_TOI.md` | 3 màn danh sách + menu ⋮ 1 bài (TrackMenuBottomSheet) |

> **Bắt buộc:** đọc `01_PLAYER_MANAGER.md` trước file 02. Không hiểu PlayerManager thì không hiểu gì cả.

---

## 1. Kiến trúc MVVM (nhắc nhanh)

Mỗi màn chia 4 lớp, dữ liệu chảy một chiều:
```
View (Activity/Fragment) → ViewModel (LiveData) → Repository → ApiService (Retrofit) → BACKEND
        ↑___________________ observe __________________|  ↑__ callback trả ngược ___|
```
- **View**: vẽ + bắt sự kiện. Không gọi mạng.
- **ViewModel**: giữ state trong `LiveData`, gọi Repository.
- **Repository**: bọc Retrofit, trả `onSuccess/onError`.
- **Model**: cục dữ liệu (Track, Artist...).

> Nếu chưa chắc về **ViewBinding (`b.`)**, **LiveData**, **Retrofit `enqueue`**, **`RepoCallback`**, **`Event`**, **`Resource`** — đọc nhanh `giai_thich_code_nguoi_2/00_DOC_FILE_NAY_TRUOC.md` mục 2–7 (giải thích chung, áp dụng cho cả bạn). Dưới đây chỉ nói thêm những thứ **riêng** của mảng Trình phát.

---

## 2. ⭐ Singleton — vì sao chỉ có MỘT bộ máy phát nhạc

`PlayerManager` là **singleton**: toàn app **chỉ tồn tại đúng 1 thể hiện** (instance).

```java
private static PlayerManager instance;
public static PlayerManager getInstance() {
    if (instance == null) instance = new PlayerManager();
    return instance;
}
```
- Bất cứ đâu gọi `PlayerManager.getInstance()` đều nhận **cùng một** object.
- **Vì sao phải vậy?** Nhạc phải phát **liên tục** dù bạn chuyển màn (Home → Player → Library). Nếu mỗi màn có player riêng thì chuyển màn là nhạc tắt/đúp tiếng. Một singleton giữ ExoPlayer sống xuyên suốt → nhạc không gián đoạn, mini-player ở MainActivity và màn Player luôn nói về **cùng một** bài đang phát.

> Hệ quả: PlayerManager **không** chết theo Activity. Nó sống tới khi `release()` được gọi (thường khi thoát app).

---

## 3. ⭐ ExoPlayer là gì + "máy trạng thái"

**ExoPlayer** (gói `androidx.media3`) là thư viện phát media của Google: nó lo tải audio (kể cả tải dần qua mạng), giải mã, đẩy ra loa, quản âm lượng/audio-focus. Bạn **không** tự đọc byte âm thanh; bạn chỉ ra lệnh cấp cao: `setMediaItem(url)`, `prepare()`, `play()`, `pause()`, `seekTo(ms)`.

ExoPlayer chạy như một **máy trạng thái (state machine)**: nó tự chuyển qua các state `IDLE → BUFFERING → READY → ENDED`. Ta **lắng nghe** các thay đổi đó qua `Player.Listener`:
- `onIsPlayingChanged(isPlaying)` — đang phát ↔ tạm dừng.
- `onPlaybackStateChanged(state)` — khi `state == STATE_ENDED` (hết bài) → ta tự gọi `playNext()`.

> Nhớ phân biệt: **ExoPlayer.Player.Listener** (callback từ thư viện báo lên `PlayerManager`) khác với **PlayerManager.OnTrackChangeListener** (callback `PlayerManager` báo lên UI). Xem mục 4.

---

## 4. ⭐ Hai "đường dây" báo tin: `listener` (UI) và `adListener` (quảng cáo)

`PlayerManager` có **2 ô listener riêng**:
```java
private OnTrackChangeListener listener;    // 1 slot DÀNH cho UI đang hiện (Player hoặc mini-player)
private OnTrackChangeListener adListener;  // 1 slot RIÊNG cho đếm quảng cáo
```
`interface OnTrackChangeListener` có 2 hàm: `onTrackChanged(track)` và `onPlayStateChanged(isPlaying)`.

- Khi bài đổi hoặc trạng thái phát đổi, PlayerManager gọi **cả hai** (nếu khác null).
- **Vì sao tách 2?** Slot `listener` chỉ có **1 chỗ** — màn nào đang hiện thì giành lấy (`setListener(this)`); mở màn khác thì màn đó ghi đè. Nếu nhét luôn việc "đếm quảng cáo" vào slot này thì mỗi lần đổi màn sẽ **mất** việc đếm. Nên quảng cáo (Người 5) dùng slot `adListener` **riêng**, không bị UI ghi đè → đếm bài ổn định bất kể đang ở màn nào.

> Đây là một quyết định kiến trúc quan trọng của bạn. Khi `AdManager` (Người 5) gọi `setAdListener`, nó cộng dồn số bài đã phát để 3 bài hiện 1 quảng cáo.

---

## 5. ⭐ Cập nhật tiến độ bằng "vòng lặp hỏi" (poll 500ms)

ExoPlayer **không** bắn sự kiện "đã phát được 12.3 giây". Nó chỉ cho **hỏi**: `getCurrentPosition()` / `getDuration()`. Nên để thanh tiến độ chạy mượt, ta **tự hỏi đều đặn**:

```java
private final Runnable poller = new Runnable() {
    @Override public void run() {
        long pos = PlayerManager.getInstance().getCurrentPosition();
        long dur = PlayerManager.getInstance().getDuration();
        progress.setValue(new long[]{pos, dur});       // đổ vào LiveData
        handler.postDelayed(this, POLL_INTERVAL_MS);    // hẹn chính nó chạy lại sau 500ms
    }
};
```
- `Handler.postDelayed(this, 500)` = "0.5 giây nữa chạy lại tôi". Runnable tự đặt lịch cho chính nó → thành **vòng lặp** mỗi 500ms.
- Mỗi vòng đọc vị trí + thời lượng → đẩy vào `LiveData progress` → seekbar + đồng hồ cập nhật.
- Lời bài hát chạy theo cũng dùng cơ chế poll tương tự nhưng nhanh hơn (100ms) — xem file 03.

> ⚠️ Vòng lặp này **phải được dừng** khi không cần (đóng màn) bằng `handler.removeCallbacks(poller)`, nếu không nó chạy mãi → tốn pin/rò rỉ. PlayerViewModel dừng nó trong `onCleared()`.

---

## 6. ⭐ Nhạc tải về thế nào — HTTP Range (206 Partial Content)

Khi phát, `PlayerManager` đưa cho ExoPlayer một URL:
```java
String url = RetrofitClient.BASE_MEDIA_URL + track.getAudioUrl(); // vd .../musicapp/audio/hq_abc.mp3
player.setMediaItem(MediaItem.fromUri(Uri.parse(url)));
```
ExoPlayer **không tải hết** file rồi mới phát. Nó tải **từng khúc** bằng header `Range: bytes=start-end`. Backend `FileController` trả về **206 Partial Content** kèm đúng khúc byte đó:
```java
headers.set("Content-Range", "bytes " + start + "-" + end + "/" + fileSize);
return ResponseEntity.status(HttpStatus.PARTIAL_CONTENT).headers(headers).body(chunk);
```
- Nhờ vậy nhạc **phát ngay** sau vài trăm KB đầu, và **tua (seek)** tới giữa bài thì chỉ tải khúc cần — không phải đợi tải xong cả bài.
- `Accept-Ranges: bytes` báo cho ExoPlayer biết server hỗ trợ tải từng khúc.
- Endpoint `/audio/**` là **public** (không cần JWT) để ExoPlayer tải được. Xem file 02 phần backend.

---

## 7. Premium gate — Free bị giới hạn

App có 2 hạng người dùng: **Free** và **Premium**. Mảng phát nhạc của bạn bị ràng vài chỗ:
- **Free**: trộn bài (shuffle) bị **ép bật vĩnh viễn**; bấm nút trộn để tắt → mở `ShuffleGateBottomSheet` (Người 5) mời nâng cấp. Nút "bài trước" bị **vô hiệu**.
- **Premium**: bật/tắt trộn thật, quay bài trước được, và phát file **chất lượng cao** (badge "HQ").

Logic gate này được gom vào util `ShuffleController` (xem file 02) để 4 màn (Player/Album/Artist/Playlist) dùng chung, khỏi lặp.

> Việc *kiểm tra* Premium dùng `PremiumChecker.isPremium(subscription)` + `SubscriptionViewModel` (của Người 5). Bạn chỉ **đọc** kết quả để bật/tắt tính năng.

---

## 8. Hằng số & URL hay gặp

- `RetrofitClient.BASE_MEDIA_URL` = `http://192.168.1.13:8080/musicapp` — gốc của audio/ảnh. `audioUrl="/audio/x.mp3"` → URL = `BASE_MEDIA_URL + audioUrl`.
- Track có 2 đường nhạc: `audioUrl` (thường) và `audioUrlHigh` (chất lượng cao). Backend **tự chọn** trả đường nào tùy gói user (`applyAudioQuality`). File HQ có tên chứa `/hq_` → app dựa vào đó hiện badge "HQ".
- `R.color.spotify_green` (nút bật) vs `R.color.text_secondary` (nút tắt/xám).

---

## 9. Bản đồ "ai gọi bộ máy của bạn"

Mảng của bạn là **trung tâm** — nhiều người gọi vào:
- **Mọi người** phát nhạc qua `PlayerManager.getInstance().play(...)`.
- **Mini-player** ở MainActivity (Người 1) hiển thị bài bạn đang phát (đọc `getCurrentTrack`/`isPlaying`).
- **AdManager** (Người 5) gắn `setAdListener` để đếm bài.
- **ShuffleController** của bạn gọi `ShuffleGateBottomSheet` (Người 5) khi Free.
- Màn Thư viện (Người 4) gọi endpoint `/api/tracks/liked` + `/api/artists/followed` của bạn.
- Menu ⋮ (TrackMenuBottomSheet) mục "Thêm vào playlist" mở sheet của Người 4.

Xong nền. Qua **`01_PLAYER_MANAGER.md`** — đọc thật kỹ.
