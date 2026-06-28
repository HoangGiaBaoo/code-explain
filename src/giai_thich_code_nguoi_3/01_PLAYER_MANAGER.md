# PLAYER MANAGER — bộ máy phát nhạc (đọc kỹ nhất)

> File: `util/PlayerManager.java`. Đây là **trái tim** của cả app nhạc. Mọi màn (Player, mini-player, các màn chi tiết) đều ra lệnh cho object này. Đọc xong file này bạn nắm được: hàng đợi bài, phát/dừng/tua, next/prev, trộn bài, và cách nó báo tin cho UI.

## Sơ đồ tổng thể

```
                 setListener(UI)         ┌─────────────────────────┐
   PlayerActivity ───────────────────────► PlayerManager (1 bản)   │
   các màn .play(ctx,track,queue,index) ─►  - ExoPlayer player     │
   AdManager .setAdListener ────────────►   - queue[] + currentIdx │
                                         │   - shuffleEnabled       │
                                         └───────────┬─────────────┘
                                                     │ setMediaItem(url)+prepare()+play()
                                                     ▼
                                         ExoPlayer  ── tải /audio/.. (Range) ──► loa
                                                     │ Player.Listener
                                          onIsPlayingChanged / onPlaybackStateChanged(ENDED→next)
```

---

## 1. Các biến trạng thái (dòng 18–29)

```java
public class PlayerManager {
    private static PlayerManager instance;     // bản singleton duy nhất
    private ExoPlayer player;                   // bộ phát thật của Google
    private Track currentTrack;                 // bài ĐANG phát
    private List<Track> queue = new ArrayList<>(); // hàng đợi (danh sách bài để next/prev)
    private int currentIndex = 0;               // vị trí bài hiện tại TRONG queue
    private boolean shuffleEnabled = true;      // trộn bài. Mặc định BẬT (giống Spotify Free)
    private final java.util.Random random = new java.util.Random(); // để chọn bài ngẫu nhiên khi trộn
    private OnTrackChangeListener listener;     // báo cho UI đang hiện
    private OnTrackChangeListener adListener;   // báo cho bộ đếm quảng cáo (riêng)
}
```
- **`queue` + `currentIndex`** là cặp đôi cốt lõi: queue là playlist tạm để phát, currentIndex trỏ bài đang nghe. `next` = tăng index, `prev` = giảm index.
- **`shuffleEnabled = true` mặc định** vì Free bị ép trộn. Premium có thể tắt.
- `currentTrack` = `queue.get(currentIndex)` (luôn đồng bộ).

`interface OnTrackChangeListener` (dòng 31–34): hợp đồng để báo UI:
```java
public interface OnTrackChangeListener {
    void onTrackChanged(Track track);          // bài vừa đổi
    void onPlayStateChanged(boolean isPlaying);// đang phát ↔ dừng
}
```

---

## 2. Singleton (dòng 36–41)

```java
private PlayerManager() {}     // constructor PRIVATE → bên ngoài không new được
public static PlayerManager getInstance() {
    if (instance == null) instance = new PlayerManager();
    return instance;
}
```
- Constructor private + biến static `instance` = mẫu **singleton** kinh điển. Ai cũng phải qua `getInstance()` → nhận chung 1 object → nhạc liền mạch toàn app (xem file 00 mục 2).

---

## 3. `init` — dựng ExoPlayer 1 lần (dòng 43–79)

```java
public void init(Context ctx) {
    if (player == null) {        // chỉ dựng nếu chưa có → gọi nhiều lần cũng an toàn
        DefaultRenderersFactory renderersFactory =
            new DefaultRenderersFactory(ctx.getApplicationContext())
                .setEnableAudioTrackPlaybackParams(false);  // (*) chống "trôi tốc độ" trên emulator
        ...
```

Giải thích từng phần:
- **`if (player == null)`** — lười khởi tạo (lazy). Lần đầu phát mới dựng ExoPlayer; các lần sau bỏ qua.
- **`setEnableAudioTrackPlaybackParams(false)` (*)** — tắt việc chỉnh tốc độ bằng phần cứng `AudioTrack`. Trên **emulator** (máy ảo), timestamp âm thanh không chuẩn → nếu bật, nhạc bị **trôi tốc độ** (nhanh/chậm bất thường). Tắt đi cho chắc. (Đây là một gotcha đã gặp, ghi rõ trong comment.)
- **`AudioAttributes`** (dòng 52–55): khai báo "đây là nhạc media" để Android xử lý âm lượng/định tuyến đúng.
```java
    player = new ExoPlayer.Builder(ctx.getApplicationContext(), renderersFactory)
        .setAudioAttributes(audioAttributes, /* handleAudioFocus= */ true)  // tự xin/nhường audio focus
        .setHandleAudioBecomingNoisy(true)                                   // rút tai nghe → tự pause
        .build();
    player.setPlaybackParameters(PlaybackParameters.DEFAULT);               // khoá tốc độ 1x
```
- **`handleAudioFocus=true`**: có cuộc gọi / app khác phát nhạc → ExoPlayer tự dừng/giảm; xong tự tiếp. Chuẩn hành vi mong đợi.
- **`setHandleAudioBecomingNoisy(true)`**: rút tai nghe ra → tự tạm dừng (không "phát loa ngoài" bất ngờ).
- **`PlaybackParameters.DEFAULT`**: ép tốc độ = 1x, củng cố thêm cho (*).

**Gắn Player.Listener (dòng 65–77)** — nghe ExoPlayer báo lên:
```java
    player.addListener(new androidx.media3.common.Player.Listener() {
        @Override public void onIsPlayingChanged(boolean isPlaying) {
            if (listener != null) listener.onPlayStateChanged(isPlaying);   // báo UI: play↔pause
        }
        @Override public void onPlaybackStateChanged(int state) {
            if (state == androidx.media3.common.Player.STATE_ENDED) {
                playNext();          // HẾT bài → tự sang bài kế
            }
        }
    });
```
- Đây là cầu nối: ExoPlayer (thư viện) → `PlayerManager` → UI. Khi máy phát đổi trạng thái, `PlayerManager` chuyển tiếp cho `listener` (UI).
- **Tự động next khi hết bài**: state `ENDED` → `playNext()`.

---

## 4. `play` — bắt đầu phát 1 bài với hàng đợi (dòng 81–93)

Đây là hàm **công khai quan trọng nhất**, mọi nơi gọi để phát nhạc:
```java
public void play(Context ctx, Track track, List<Track> trackList, int index) {
    init(ctx);                                                  // đảm bảo ExoPlayer đã dựng
    this.queue = trackList != null ? new ArrayList<>(trackList) : new ArrayList<>();  // sao chép hàng đợi
    if (!this.queue.contains(track)) this.queue.add(0, track);  // bài chưa có trong queue → chèn lên đầu
    this.currentIndex = this.queue.indexOf(track);              // tìm vị trí bài trong queue
    this.currentTrack = track;
    String url = RetrofitClient.BASE_MEDIA_URL + track.getAudioUrl();  // URL nhạc đầy đủ
    player.setMediaItem(MediaItem.fromUri(Uri.parse(url)));     // nạp nguồn
    player.prepare();                                           // chuẩn bị (bắt đầu tải khúc đầu)
    player.play();                                             // phát
    if (listener != null) listener.onTrackChanged(track);      // báo UI: bài mới
    if (adListener != null) adListener.onTrackChanged(track);  // báo bộ đếm QC
}
```
Theo dòng dữ liệu:
- **Tham số**: `track` (bài muốn phát), `trackList` (cả danh sách để next/prev), `index` (vị trí — thực ra hàm tự tính lại qua `indexOf`).
- **`new ArrayList<>(trackList)`** — *sao chép* danh sách, không giữ tham chiếu gốc (tránh bên ngoài sửa list làm loạn queue).
- **`if (!queue.contains(track)) queue.add(0, track)`** — nếu phát 1 bài lẻ (queue rỗng/không chứa nó) thì chèn nó vào đầu để vẫn phát được.
- **`url`** ghép từ `BASE_MEDIA_URL + audioUrl` → ExoPlayer tải qua HTTP Range (file 00 mục 6).
- **3 lệnh ExoPlayer** `setMediaItem → prepare → play` = nạp + chuẩn bị + phát.
- **Báo 2 listener** ngay lập tức để UI đổi bìa/tên và bộ đếm QC +1.

> Ví dụ thực: ở màn Nghệ sĩ bấm bài thứ 3 trong "Bài phổ biến" → gọi `play(ctx, bài3, danhSachPhổBiến, 2)` → queue = cả danh sách phổ biến, currentIndex = 2 → next/prev chạy trong danh sách đó.

---

## 5. `playNext` / `playPrevious` — điều hướng hàng đợi (dòng 95–123)

```java
public void playNext() {
    if (queue.isEmpty()) return;
    if (shuffleEnabled && queue.size() > 1) {            // ĐANG TRỘN: chọn ngẫu nhiên ≠ bài hiện tại
        int next;
        do { next = random.nextInt(queue.size()); } while (next == currentIndex);
        currentIndex = next;
    } else {                                             // KHÔNG trộn: bài kế tiếp, hết thì vòng lại đầu
        currentIndex = (currentIndex + 1) % queue.size();
    }
    playAtCurrentIndex();
}

public void playPrevious() {
    if (queue.isEmpty()) return;
    currentIndex = (currentIndex - 1 + queue.size()) % queue.size();  // lùi 1, vòng tròn
    playAtCurrentIndex();
}
```
- **Trộn bài**: dùng `random.nextInt(size)` chọn vị trí ngẫu nhiên; vòng `do...while` lặp lại nếu trúng đúng bài đang phát (tránh "next" mà vẫn bài cũ).
- **Không trộn**: `(currentIndex + 1) % size` — phép chia lấy dư để **vòng tròn** (bài cuối → quay về bài đầu).
- **Lùi**: `(currentIndex - 1 + size) % size` — cộng `size` trước khi `% ` để không bị số âm (Java `-1 % n` ra âm).
- Cả hai gọi `playAtCurrentIndex()` để thực thi.

```java
private void playAtCurrentIndex() {
    Track track = queue.get(currentIndex);
    currentTrack = track;
    String url = RetrofitClient.BASE_MEDIA_URL + track.getAudioUrl();
    player.setMediaItem(MediaItem.fromUri(Uri.parse(url)));
    player.prepare();
    player.play();
    if (listener != null) listener.onTrackChanged(track);
    if (adListener != null) adListener.onTrackChanged(track);
}
```
- Giống phần cuối của `play()`: nạp bài tại `currentIndex` rồi phát + báo 2 listener. (Lặp khúc này là chủ ý cho dễ đọc.)

---

## 6. Điều khiển phát + tua (dòng 125–157)

```java
public boolean isShuffleEnabled() { return shuffleEnabled; }
public void setShuffleEnabled(boolean enabled) { this.shuffleEnabled = enabled; }

public void togglePlayPause() {                 // đang phát → dừng; đang dừng → phát
    if (player == null) return;
    if (player.isPlaying()) player.pause(); else player.play();
}
public void pause()  { if (player != null) player.pause(); }
public void resume() { if (player != null) player.play(); }
public void seekTo(long ms)    { if (player != null) player.seekTo(ms); }              // nhảy tới mốc ms
public void seekForward()  { if (player != null) player.seekTo(player.getCurrentPosition() + 5000); } // +5s
public void seekBackward() { if (player != null) player.seekTo(Math.max(0, player.getCurrentPosition() - 5000)); } // -5s
public boolean isPlaying() { return player != null && player.isPlaying(); }
```
- Tất cả đều **thủ phòng `player == null`** (chưa dựng) để không crash.
- `seekTo(ms)` — kéo seekbar gọi cái này. `seekForward/Backward` tua ±5 giây.

---

## 7. Đọc trạng thái + gắn listener (dòng 159–173)

```java
public long getCurrentPosition() { return player != null ? player.getCurrentPosition() : 0; } // ms đã phát
public long getDuration()        { return player != null ? player.getDuration() : 0; }         // tổng ms
public Track getCurrentTrack()   { return currentTrack; }
public ExoPlayer getPlayer()     { return player; }

public void setListener(OnTrackChangeListener l)   { this.listener = l; }   // UI giành slot này
public void setAdListener(OnTrackChangeListener l) { this.adListener = l; } // QC dùng slot riêng
```
- `getCurrentPosition/getDuration` chính là 2 hàm mà **vòng lặp poll 500ms** (file 00 mục 5) gọi để cập nhật seekbar.
- `getCurrentTrack/isPlaying` để **mini-player** (Người 1) biết hiện gì.
- `setListener` vs `setAdListener` — hai đường dây tách biệt (file 00 mục 4).

> ⚠️ Slot `listener` chỉ **1 chỗ**: khi PlayerActivity mở, nó `setListener(playerVM)`; khi đóng, `PlayerViewModel.onCleared` gọi `setListener(null)`. Nếu quên gỡ → callback bắn vào ViewModel đã chết → crash/leak.

---

## 8. `release` — giải phóng (dòng 175–178)

```java
public void release() {
    if (player != null) { player.release(); player = null; }
    instance = null;
}
```
- `player.release()` trả lại tài nguyên (codec, audio track). Đặt `player=null` + `instance=null` để lần sau `getInstance()` dựng mới hoàn toàn.
- Thường gọi khi thoát hẳn app. **Không** gọi khi chỉ chuyển màn (sẽ tắt nhạc).

---

## Tóm tắt 1 đoạn

`PlayerManager` là singleton ôm 1 `ExoPlayer` + 1 hàng đợi `queue/currentIndex` + cờ `shuffleEnabled`. Gọi `play(ctx, track, list, index)` để nạp queue và phát (ghép URL `BASE_MEDIA_URL+audioUrl`, ExoPlayer tải qua HTTP Range). `playNext/playPrevious` di chuyển trong queue (ngẫu nhiên nếu đang trộn, vòng tròn nếu không). ExoPlayer báo trạng thái qua `Player.Listener` (hết bài → tự next); `PlayerManager` chuyển tiếp cho **2 listener**: `listener` (UI đang hiện) và `adListener` (đếm quảng cáo, riêng). UI đọc tiến độ bằng cách **hỏi** `getCurrentPosition/getDuration` định kỳ.

Tiếp: **`02_LUONG_TRINH_PHAT.md`** — màn Player dùng bộ máy này thế nào.
