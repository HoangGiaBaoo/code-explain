# LUỒNG TRÌNH PHÁT (màn Player)

> Đọc sau `01_PLAYER_MANAGER`. Ở đây ta ráp: bấm 1 bài → mở `PlayerActivity` → nghe tiếng → seekbar chạy, like/follow/shuffle hoạt động. Gồm 4 file Android + 1 controller backend.

## Bản đồ luồng

```
Bất kỳ màn nào: Intent("track", track) → PlayerActivity
   │
   ▼ onCreate
PlayerActivity                          (1) nếu bài chưa phát → PlayerManager.play(); tạo VM + ShuffleController
   │  setListener(this) qua PlayerViewModel
   ▼
PlayerViewModel                         (2) giữ currentTrack/playing/liked/following/progress; poll 500ms
   │  ↑ PlayerManager báo onTrackChanged/onPlayStateChanged
   ▼
PlayerRepository                        (3) toggleLike / toggleFollow / checkFollowState / recordPlay
   │  GET/POST /api/tracks|artists|history
   ▼
[BE] TrackController/ArtistController/PlayHistoryController + FileController(/audio Range)
   │
   ▼
LiveData đổi → PlayerActivity render     (4) bìa+Palette, seekbar, nút play/pause, badge HQ, lời teaser
```

---

## BƯỚC 1 — `PlayerActivity.onCreate` (file `PlayerActivity.java`)

### 1a. Inflate + nhận bài từ Intent (dòng 67–82)
```java
b = ActivityPlayerBinding.inflate(getLayoutInflater());
setContentView(b.getRoot());
b.rvExploreArtist.setLayoutManager(new LinearLayoutManager(this, RecyclerView.HORIZONTAL, false));

Track intentTrack = (Track) getIntent().getSerializableExtra("track");   // bài người dùng vừa bấm
if (intentTrack != null) {
    Track current = PlayerManager.getInstance().getCurrentTrack();
    boolean alreadyPlaying = current != null
        && intentTrack.getTrackId() != null
        && intentTrack.getTrackId().equals(current.getTrackId());
    if (!alreadyPlaying) {
        PlayerManager.getInstance().play(this, intentTrack, new ArrayList<>(), 0);  // chưa phát → phát ngay
    }
}
```
- `getSerializableExtra("track")` lấy lại object `Track` mà màn trước nhét vào Intent (`Track implements Serializable`).
- **Mẹo "alreadyPlaying"**: nếu mở Player cho **đúng bài đang phát** (vd bấm mini-player) thì **không** gọi `play()` lại — tránh phát lại từ đầu. Chỉ phát khi là bài mới.
- Lưu ý: ở đây truyền queue rỗng `new ArrayList<>()`. Khi mở Player từ 1 bài lẻ, queue chỉ có mình nó. (Khi phát từ danh sách — vd màn Nghệ sĩ — queue đã được nạp **trước** lúc gọi `play(...)` rồi mới mở Player, nên Player không phá queue đó vì bài đã `alreadyPlaying`.)

### 1b. Tạo ViewModel + ShuffleController (dòng 84–92)
```java
vm = new ViewModelProvider(this, new VmFactory(this)).get(PlayerViewModel.class);
subVm = new ViewModelProvider(this, new VmFactory(this)).get(SubscriptionViewModel.class);
shuffle = new ShuffleController(getSupportFragmentManager(), on ->
    b.btnShuffle.setColorFilter(getColor(on ? R.color.spotify_green : R.color.text_secondary)));
if (intentTrack != null) vm.recordPlay(intentTrack.getTrackId());   // ghi lịch sử nghe
subVm.loadCurrentSubscription();                                    // hỏi gói Premium

wireControls();      // gắn sự kiện các nút
observeViewModel();  // đăng ký lắng nghe LiveData
```
- `PlayerViewModel` tự gắn mình làm listener của PlayerManager (xem bước 2a).
- `ShuffleController` nhận 1 **Renderer** (lambda): "khi trộn bật/tắt thì tô màu nút shuffle". Vì mỗi màn vẽ nút khác nhau (ImageView dùng `setColorFilter`), nên phần tô màu để màn tự lo.
- `vm.recordPlay(id)` — báo BE "user vừa nghe bài này" (vào lịch sử + tăng playCount).

### 1c. Vòng đời + đóng màn (dòng 95–116)
```java
@Override protected void onResume() { super.onResume(); startLyricsSync(); }      // bật chạy lời
@Override protected void onPause()  { super.onPause(); lyricsHandler.removeCallbacks(lyricsRunnable); } // dừng chạy lời
@Override public void onBackPressed() {
    super.onBackPressed();
    overridePendingTransition(R.anim.player_no_anim, R.anim.player_slide_down);   // hiệu ứng trượt xuống khi đóng
}
private void closePlayer() { finish(); overridePendingTransition(R.anim.player_no_anim, R.anim.player_slide_down); }
```
- Lời bài hát chỉ chạy khi màn đang hiện (`onResume` bật, `onPause` tắt) — tiết kiệm. Chi tiết ở file 03.
- `player_slide_down` = animation Player tụt xuống dưới khi đóng (Spotify style).

### 1d. `wireControls` — nối nút với ViewModel (dòng 134–155)
```java
b.btnBack.setOnClickListener(v -> closePlayer());
b.btnPlayPause.setOnClickListener(v -> vm.onPlayPauseClicked());
b.btnNext.setOnClickListener(v -> vm.onNextClicked());
b.btnShuffle.setOnClickListener(v -> shuffle.onShuffleClicked());
b.btnPrev.setOnClickListener(v -> {
    if (!isPremium) return;          // Free KHÔNG quay lại bài trước (đang ép trộn)
    vm.onPrevClicked();
});
b.btnLike.setOnClickListener(v -> vm.onLikeClicked());
b.btnFollowArtist.setOnClickListener(v -> vm.onFollowArtistClicked());
b.btnShowLyrics.setOnClickListener(v -> openLyrics());

b.seekbar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
    @Override public void onProgressChanged(SeekBar sb, int progress, boolean fromUser) {
        if (fromUser) vm.onSeek(progress);   // CHỈ khi NGƯỜI kéo (không phải code set) mới tua
    }
    @Override public void onStartTrackingTouch(SeekBar sb) { }
    @Override public void onStopTrackingTouch(SeekBar sb) { }
});
```
- Mọi nút **không tự xử lý**, chỉ gọi ViewModel → ViewModel ra lệnh cho PlayerManager. View "câm".
- **`if (fromUser)`** cực quan trọng: seekbar đổi vì 2 lý do — (a) người dùng kéo, (b) code `setProgress` mỗi 500ms. Chỉ (a) (`fromUser=true`) mới tua nhạc, nếu không sẽ tua loạn mỗi nửa giây.
- Nút prev gate Free ngay tại View (return sớm).

### 1e. `observeViewModel` — lắng nghe state (dòng 157–169)
```java
vm.currentTrack().observe(this, this::renderTrack);       // bài đổi → vẽ lại toàn màn
vm.playing().observe(this, this::renderPlayState);        // play/pause → đổi icon + animate bìa
vm.following().observe(this, isFollowing -> b.btnFollowArtist.setText(
    Boolean.TRUE.equals(isFollowing) ? R.string.following_btn : R.string.follow));
vm.progress().observe(this, this::renderProgress);        // tiến độ → seekbar + đồng hồ
subVm.subscription().observe(this, sub -> {
    isPremium = PremiumChecker.isPremium(sub);
    shuffle.setPremium(isPremium);   // Free bị ép trộn + vẽ lại nút trộn
    updateHqBadge();                 // hiện badge HQ nếu Premium + file HQ
    updatePrevUi();                  // mờ nút prev nếu Free
});
```
- 5 ô LiveData được nối vào 5 hàm render. Đây là "công tắc" tự động: state đổi → giao diện đổi.

---

## BƯỚC 2 — `PlayerViewModel` (file `PlayerViewModel.java`)

### 2a. Field + tự gắn listener + poll (dòng 15–45)
```java
public class PlayerViewModel extends ViewModel implements PlayerManager.OnTrackChangeListener {
    private static final long POLL_INTERVAL_MS = 500L;
    private final PlayerRepository repo;
    private final Handler handler = new Handler(Looper.getMainLooper());

    private final MutableLiveData<Track> currentTrack = new MutableLiveData<>();
    private final MutableLiveData<Boolean> playing = new MutableLiveData<>(false);
    private final MutableLiveData<Boolean> liked = new MutableLiveData<>(false);
    private final MutableLiveData<Boolean> following = new MutableLiveData<>(false);
    private final MutableLiveData<long[]> progress = new MutableLiveData<>(new long[]{0L, 0L});

    private final Runnable poller = new Runnable() {
        @Override public void run() {
            long pos = PlayerManager.getInstance().getCurrentPosition();
            long dur = PlayerManager.getInstance().getDuration();
            progress.setValue(new long[]{pos, dur});           // [vị trí, tổng] → seekbar
            handler.postDelayed(this, POLL_INTERVAL_MS);        // lặp sau 500ms
        }
    };

    public PlayerViewModel(PlayerRepository repo) {
        this.repo = repo;
        PlayerManager.getInstance().setListener(this);          // GIÀNH slot listener UI
        Track initial = PlayerManager.getInstance().getCurrentTrack();
        currentTrack.setValue(initial);                         // hiện ngay bài đang phát
        playing.setValue(PlayerManager.getInstance().isPlaying());
        handler.post(poller);                                   // khởi động vòng lặp tiến độ
        checkFollowForTrack(initial);                           // kiểm tra đã follow nghệ sĩ này chưa
    }
```
- **`implements OnTrackChangeListener`** → chính ViewModel là tai nghe của PlayerManager. Trong constructor `setListener(this)` để giành slot UI.
- 5 ô LiveData = 5 mảnh trạng thái màn Player.
- `progress` là `long[]{pos, dur}` — gói 2 số vào 1 mảng cho gọn.
- **`poller`**: vòng lặp 500ms (file 00 mục 5). `handler.post(poller)` khởi động.
- Constructor đọc ngay bài/đang-phát hiện tại để màn không trống lúc mở.

### 2b. Hàm getter LiveData (dòng 47–51): trả bản chỉ-đọc cho View observe.

### 2c. Nhận lệnh từ View (dòng 53–84)
```java
public void onPlayPauseClicked() {
    PlayerManager.getInstance().togglePlayPause();
    playing.setValue(PlayerManager.getInstance().isPlaying());   // cập nhật ngay (không đợi callback)
}
public void onNextClicked() { PlayerManager.getInstance().playNext(); }
public void onPrevClicked() { PlayerManager.getInstance().playPrevious(); }
public void onSeek(int positionMs) { PlayerManager.getInstance().seekTo(positionMs); }

public void onLikeClicked() {
    Track t = PlayerManager.getInstance().getCurrentTrack();
    if (t == null || t.getTrackId() == null) return;
    boolean prev = Boolean.TRUE.equals(liked.getValue());
    liked.setValue(!prev);                 // ĐẢO icon tim NGAY (optimistic UI)
    repo.toggleLike(t.getTrackId(), null); // gửi server, không cần chờ kết quả
}

public void onFollowArtistClicked() {
    Track t = PlayerManager.getInstance().getCurrentTrack();
    if (t == null || t.getArtist() == null || t.getArtist().getArtistId() == null) return;
    boolean prev = Boolean.TRUE.equals(following.getValue());
    following.setValue(!prev);             // đổi nút Follow ngay
    repo.toggleFollow(t.getArtist().getArtistId(), new RepoCallback<Boolean>() {
        @Override public void onSuccess(Boolean data) { /* server ok */ }
        @Override public void onError(String message) { following.postValue(prev); }  // lỗi → HOÀN TÁC
    });
}

public void recordPlay(Long trackId) {
    if (trackId == null) return;
    repo.recordPlay(trackId, null);
}
```
- **Optimistic UI**: like/follow **đổi giao diện trước** rồi mới gọi server. Cảm giác phản hồi tức thì. Nếu follow lỗi → hoàn tác (`following.postValue(prev)`). (Like dùng "fire-and-forget", không hoàn tác — chấp nhận với bản học tập.)
- `recordPlay` chỉ đẩy lịch sử, không quan tâm kết quả.

### 2d. Callback từ PlayerManager (dòng 86–107)
```java
@Override public void onTrackChanged(Track track) {     // PlayerManager báo: bài vừa đổi (vd next)
    currentTrack.postValue(track);
    liked.postValue(false);                              // mặc định chưa-thích cho bài mới
    checkFollowForTrack(track);                          // hỏi server đã follow nghệ sĩ chưa
}
@Override public void onPlayStateChanged(boolean isPlaying) {
    playing.postValue(isPlaying);                        // play↔pause → đổi icon + animate
}
private void checkFollowForTrack(Track track) {
    if (track == null || track.getArtist() == null || track.getArtist().getArtistId() == null) {
        following.postValue(false); return;
    }
    repo.checkFollowState(track.getArtist().getArtistId(), new RepoCallback<Boolean>() {
        @Override public void onSuccess(Boolean data) { following.postValue(data); }
        @Override public void onError(String message) { following.postValue(false); }
    });
}
```
- Khi nhạc tự next sang bài khác (hết bài/bấm next), PlayerManager gọi `onTrackChanged` → ViewModel cập nhật `currentTrack` → màn vẽ lại; đồng thời hỏi lại trạng thái follow của nghệ sĩ bài mới.

### 2e. Dọn dẹp (dòng 109–114)
```java
@Override protected void onCleared() {
    super.onCleared();
    handler.removeCallbacks(poller);                 // DỪNG vòng lặp tiến độ
    PlayerManager.getInstance().setListener(null);   // NHẢ slot listener
}
```
- Cực quan trọng: đóng màn phải dừng poller + nhả listener, nếu không → rò rỉ + callback bắn vào VM chết.

---

## BƯỚC 3 — `PlayerRepository` (file `PlayerRepository.java`)

4 method, mỗi cái bọc 1 endpoint:
```java
public void toggleLike(long trackId, RepoCallback<Boolean> cb)  // POST /api/tracks/{id}/like
public void toggleFollow(long artistId, RepoCallback<Boolean> cb)// POST /api/artists/{id}/follow
public void checkFollowState(long artistId, RepoCallback<Boolean> cb) // GET /api/artists/followed rồi DÒ id
public void recordPlay(long trackId, RepoCallback<Boolean> cb)  // POST /api/history?trackId=
```
- `toggleLike/toggleFollow`: BE trả `{message:"OK"}`; repo coi 2xx là `onSuccess(true)`. `cb` có thể `null` (fire-and-forget) → các nhánh đều check `if (cb != null)`.
- **`checkFollowState`** thú vị: không có endpoint "đã follow nghệ sĩ X chưa", nên repo lấy **cả danh sách** nghệ sĩ đang theo dõi rồi **dò** xem có id đó không:
```java
for (Artist a : r.body()) {
    if (Long.valueOf(artistId).equals(a.getArtistId())) { cb.onSuccess(true); return; }
}
cb.onSuccess(false);
```
- `recordPlay`: gửi xong **bỏ qua** kết quả (callback rỗng) — lịch sử lỗi cũng không sao.

---

## BƯỚC 4 — BACKEND

### `FileController` — phát nhạc qua HTTP Range (file `controller/FileController.java`)
```java
@GetMapping("/audio/{filename}")
public ResponseEntity<byte[]> streamAudio(@PathVariable String filename,
        @RequestHeader(value="Range", required=false) String rangeHeader) throws IOException {
    Path filePath = Paths.get(uploadDir, "audio", filename);          // D:/music-files/audio/<file>
    if (!Files.exists(filePath)) return ResponseEntity.notFound().build();
    byte[] fileBytes = Files.readAllBytes(filePath);
    long fileSize = fileBytes.length;
    HttpHeaders headers = new HttpHeaders();
    headers.setContentType(MediaType.parseMediaType("audio/mpeg"));
    headers.set("Accept-Ranges", "bytes");                            // báo "tôi hỗ trợ tải từng khúc"

    if (rangeHeader == null) {                                        // không có Range → trả cả file (200)
        headers.setContentLength(fileSize);
        return ResponseEntity.ok().headers(headers).body(fileBytes);
    }
    // Có Range "bytes=start-end" → cắt đúng khúc
    String[] ranges = rangeHeader.replace("bytes=", "").split("-");
    long start = Long.parseLong(ranges[0]);
    long end = ranges.length > 1 && !ranges[1].isEmpty() ? Long.parseLong(ranges[1]) : fileSize - 1;
    end = Math.min(end, fileSize - 1);
    long length = end - start + 1;
    byte[] chunk = new byte[(int) length];
    System.arraycopy(fileBytes, (int) start, chunk, 0, (int) length);
    headers.set("Content-Range", "bytes " + start + "-" + end + "/" + fileSize);
    headers.setContentLength(length);
    return ResponseEntity.status(HttpStatus.PARTIAL_CONTENT).headers(headers).body(chunk); // 206
}
```
- ExoPlayer gửi `Range: bytes=0-` lúc bắt đầu, rồi xin các khúc tiếp theo / khúc ở vị trí seek. Server đọc file từ `D:/music-files/audio/`, cắt `chunk` đúng `[start, end]`, trả **206** + `Content-Range`.
- File này **cũng có** `POST /api/admin/tracks/upload` (admin tải bài lên — kèm `audioFileHigh` cho bản HQ, `lyrics`, `genreIds`). Đó là nguồn của `audioUrl`/`audioUrlHigh`/`lyrics` mà bạn dùng.
- Endpoint `/audio/**` **public** (không JWT) — cấu hình ở SecurityConfig — để ExoPlayer tải được.

### `TrackController` (file `controller/TrackController.java`)
- `POST /api/tracks/{id}/like` → `libraryService.toggleLike(userId, id)` (userId từ JWT).
- `GET /api/tracks/liked?sort=` → trả bài đã thích, sắp xếp theo `recent|name|artist`.
- **`applyAudioQuality(tracks, userId)`** xuất hiện ở mọi endpoint trả track: đây là chỗ BE **chọn `audioUrl` thường hay HQ** tùy gói user. Premium → trả đường HQ → app phát file HQ → badge "HQ" sáng.

### `ArtistController` (file `controller/ArtistController.java`)
- `GET /api/artists/{id}` (thông tin nghệ sĩ), `/{id}/albums`, `/{id}/tracks/popular`, `/followed` (đang theo dõi), `POST /{id}/follow` (toggle). Dùng cho màn Nghệ sĩ (file 04) và check follow ở Player.

### `PlayHistoryController` (file `controller/PlayHistoryController.java`)
- `POST /api/history?trackId=` → ghi lịch sử + `incrementPlayCount` (tăng lượt nghe → ảnh hưởng Chart của Người 2).
- `GET /api/history/recent?limit=` → trả các bài nghe gần đây, **đã khử trùng** (mỗi bài 1 lần, dùng `Set<Long> seen`). Dùng cho màn "Nghe gần đây" (file 05).

---

## BƯỚC 5 — Render màn Player (PlayerActivity)

### `renderTrack` (dòng 193–265) — vẽ lại khi bài đổi
```java
currentTrackRef = track;                  // nhớ bài hiện tại (cho badge HQ)
updateHqBadge();
b.tvTitle.setText(track.getTitle());
b.tvArtist.setText(track.getArtistName());
b.tvTotalTime.setText(track.getDuration()!=null ? TimeUtil.formatSeconds(track.getDuration()) : "--:--");
// breadcrumb "Đang phát từ album/nghệ sĩ"
// lyrics: LrcParser.parse(...) → teaser + card  (xem file 03)
// bìa: Glide load + Palette → gradient nền      (xem dưới)
// avatar nghệ sĩ + thẻ "Khám phá" (placeholder)
```
- Đặt tên bài/nghệ sĩ, tổng thời gian, dòng "Đang phát từ ...".
- Phần lời (LrcParser) tách riêng ở **file 03**.
- Ảnh bìa: load bằng Glide; đồng thời tải bitmap để rút màu chủ đạo (Palette) làm **nền gradient** (giống màn Thể loại của Người 2).

### `applyPaletteGradient` (dòng 292–303)
```java
Palette.from(bitmap).generate(palette -> {
    int top = palette.getDarkVibrantColor(palette.getDarkMutedColor(0xFF1E1E1E)); // màu chủ đạo từ bìa
    int bottom = 0xFF121212;                                                       // đen Spotify
    GradientDrawable gd = new GradientDrawable(GradientDrawable.Orientation.TOP_BOTTOM, new int[]{top, bottom});
    b.ivBgBlur.setImageDrawable(gd);   // nền chuyển màu từ màu bìa → đen
});
```
- Mỗi bài có tông nền riêng hợp với ảnh bìa.

### `renderPlayState` + `animateCover` (dòng 281–318)
```java
b.btnPlayPause.setImageResource(playing ? R.drawable.ic_pause : R.drawable.ic_play);  // đổi icon
animateCover(playing);   // bìa phóng to 1.0 khi phát, thu 0.85 khi dừng (OvershootInterpolator)
```
- Hiệu ứng bìa "thở" theo trạng thái phát — chi tiết Spotify.

### `renderProgress` (dòng 320–329) — cập nhật seekbar mỗi 500ms
```java
long pos = posDur[0], dur = posDur[1];
if (dur <= 0) return;
b.seekbar.setMax((int) dur);
b.seekbar.setProgress((int) pos);
b.tvCurrentTime.setText(TimeUtil.formatMs(pos));        // 1:23
b.tvTotalTime.setText("-" + TimeUtil.formatMs(dur - pos)); // -2:05 (thời gian còn lại)
```
- Nhận `long[]{pos,dur}` từ poller → set seekbar + 2 đồng hồ. `setProgress` ở đây là lý do cần `if (fromUser)` ở bước 1d.

### `updateHqBadge` / `updatePrevUi` (dòng 172–181)
```java
boolean isHqFile = t != null && t.getAudioUrl() != null && t.getAudioUrl().contains("/hq_");
b.tvBadgeHq.setVisibility(isPremium && isHqFile ? View.VISIBLE : View.GONE);  // badge HQ
b.btnPrev.setAlpha(isPremium ? 1f : 0.35f);                                   // Free: mờ nút prev
```

---

## BƯỚC 6 — `ShuffleController` (file `util/ShuffleController.java`) — gate trộn bài dùng chung

```java
public ShuffleController(FragmentManager gateFm, Renderer renderer) {
    this.gateFm = gateFm; this.renderer = renderer; render();   // vẽ trạng thái ban đầu
}
public void setPremium(boolean premium) {
    this.premium = premium;
    if (!premium) PlayerManager.getInstance().setShuffleEnabled(true);  // Free → ép trộn ON
    render();
}
public void onShuffleClicked() {
    if (!premium) { new ShuffleGateBottomSheet().show(gateFm, "shuffle_gate"); return; } // Free → mời nâng cấp
    PlayerManager pm = PlayerManager.getInstance();
    pm.setShuffleEnabled(!pm.isShuffleEnabled());                       // Premium → bật/tắt thật
    render();
}
public int startIndex(int size) { return isShuffleOn() ? (int)(Math.random()*size) : 0; } // "Phát tất cả" bắt đầu ở đâu
```
- **Vì sao có class này?** Logic "Free ép trộn / chạm để gate / Premium tắt được" trước lặp ở 7 nơi → gom vào đây. Player, Album, Nghệ sĩ, Playlist đều `new ShuffleController(...)` và truyền 1 `Renderer` để tự tô màu nút.
- `ShuffleGateBottomSheet` là của **Người 5** (màn mời nâng cấp Premium) — bạn chỉ gọi.
- `startIndex(size)`: nút "Phát tất cả" hỏi "bắt đầu từ bài nào" — ngẫu nhiên nếu đang trộn, 0 nếu không. Không gate.

---

## Tóm tắt 1 đoạn

Bấm bài → Intent mở `PlayerActivity` → nếu chưa phát thì `PlayerManager.play()` → `PlayerViewModel` giành slot listener + chạy poller 500ms, giữ 5 LiveData (track/playing/liked/following/progress). Nút bấm chỉ gọi ViewModel → ViewModel ra lệnh PlayerManager hoặc gọi `PlayerRepository` (like/follow/recordPlay) tới BE. ExoPlayer tải nhạc từ `FileController` qua **HTTP Range 206**. State đổi → Activity render: bìa + Palette gradient, seekbar (mỗi 500ms), icon play/pause + animate bìa, badge HQ, gate Free (prev mờ, shuffle qua `ShuffleController`). Đóng màn → `onCleared` dừng poller + nhả listener.

Tiếp: **`03_LOI_BAI_HAT.md`**.
