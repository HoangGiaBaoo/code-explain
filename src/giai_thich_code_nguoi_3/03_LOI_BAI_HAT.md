# LỜI BÀI HÁT (LRC) — teaser ở Player + màn Lyrics đầy đủ

> Đọc sau `02`. Lời bài hát lưu ở cột `lyrics` (TEXT) của Track. Có 2 nơi hiện lời:
> - **Teaser**: 1 dòng lời chạy theo nhạc, nằm ngay trong màn Player.
> - **Màn Lyrics đầy đủ**: danh sách toàn bộ lời, dòng đang hát sáng lên + tự cuộn vào giữa.
> Cả hai dùng chung **`LrcParser`** để hiểu định dạng LRC và tìm "dòng đang hát".

## Định dạng LRC là gì

LRC = lyrics có **mốc thời gian** ở đầu mỗi dòng:
```
[00:12.50]Đây là câu hát đầu
[00:18.20]Câu thứ hai
[offset:-300]            ← (tùy chọn) dịch toàn bộ sớm/muộn N mili-giây
```
- `[mm:ss.xx]` = phút : giây . phần trăm-giây. Khi nhạc chạy tới mốc đó thì dòng tương ứng "đang hát".
- Nếu lyrics **không** có mốc (chỉ là text thường) → vẫn hiện được, chỉ không chạy theo nhạc.

---

## PHẦN A — `LrcParser` (file `util/LrcParser.java`)

### A1. Lớp dữ liệu 1 dòng (dòng 11–19)
```java
public static class LrcLine {
    public final long timeMs;   // mốc thời gian (mili-giây) dòng này bắt đầu
    public final String text;   // nội dung lời
    public LrcLine(long timeMs, String text) { this.timeMs = timeMs; this.text = text; }
}
```
- Mỗi dòng lời = 1 cặp `(thời điểm, chữ)`. Đây là "đơn vị" mà cả 2 màn dùng.

### A2. Biểu thức chính quy nhận diện (dòng 22–27)
```java
private static final Pattern LINE_PATTERN =
    Pattern.compile("^\\[(\\d{2}):(\\d{2})[.：:](\\d{2,3})](.*)");   // [mm:ss.xx] hoặc [mm:ss:xx]
private static final Pattern OFFSET_PATTERN =
    Pattern.compile("^\\[offset:([+-]?\\d+)]$", Pattern.CASE_INSENSITIVE); // [offset:N]
```
- `LINE_PATTERN` bắt 4 nhóm: phút, giây, phần thập phân (2–3 chữ số), và phần còn lại (chữ). Cho phép cả dấu `.`/`：`/`:` trước phần thập phân (lyrics tải về đôi khi khác dấu).
- `OFFSET_PATTERN` bắt dòng `[offset:N]` để dịch toàn bộ.

### A3. `isLrc` — có phải LRC không (dòng 29–35)
```java
public static boolean isLrc(String raw) {
    if (raw == null) return false;
    for (String line : raw.split("\n"))
        if (LINE_PATTERN.matcher(line.trim()).matches()) return true;  // có ÍT NHẤT 1 dòng đúng dạng
    return false;
}
```
- Chỉ cần **một** dòng khớp `[mm:ss.xx]` là coi như LRC.

### A4. `parse` — biến chuỗi thô thành List<LrcLine> (dòng 45–85)
```java
public static List<LrcLine> parse(String raw) {
    if (raw == null || raw.isEmpty()) return Collections.emptyList();

    if (!isLrc(raw)) {                          // KHÔNG có mốc → mỗi dòng text với timeMs = 0
        List<LrcLine> result = new ArrayList<>();
        for (String line : raw.split("\n")) {
            String trimmed = line.trim();
            if (!trimmed.isEmpty()) result.add(new LrcLine(0, trimmed));
        }
        return result;
    }

    // Bước 1: tìm offset (nếu có) — dịch tất cả mốc
    long offsetMs = 0;
    for (String rawLine : raw.split("\n")) {
        Matcher m = OFFSET_PATTERN.matcher(rawLine.trim());
        if (m.matches()) { try { offsetMs = Long.parseLong(m.group(1)); } catch (...) {} break; }
    }

    // Bước 2: parse từng dòng có mốc
    List<LrcLine> result = new ArrayList<>();
    for (String rawLine : raw.split("\n")) {
        Matcher m = LINE_PATTERN.matcher(rawLine.trim());
        if (!m.matches()) continue;
        int min = Integer.parseInt(m.group(1));
        int sec = Integer.parseInt(m.group(2));
        String decStr = m.group(3);
        long decMs = decStr.length() >= 3 ? Long.parseLong(decStr.substring(0,3))   // 3 chữ số = ms
                                          : Long.parseLong(decStr) * 10L;            // 2 chữ số = cs → ×10
        long timeMs = min*60_000L + sec*1_000L + decMs + offsetMs;   // đổi hết về mili-giây
        String text = m.group(4).trim();
        if (!text.isEmpty() && timeMs >= 0) result.add(new LrcLine(timeMs, text));
    }
    result.sort((a, b) -> Long.compare(a.timeMs, b.timeMs));   // sắp theo thời gian tăng dần
    return result;
}
```
Từng bước:
- **Không phải LRC** → mỗi dòng thành `LrcLine(0, text)` (mốc 0 hết) → hiện text tĩnh.
- **Là LRC** → tìm `offset` trước, rồi đổi `[mm:ss.xx]` thành tổng mili-giây: `phút×60000 + giây×1000 + thập phân + offset`.
- Xử lý 2 vs 3 chữ số thập phân: 2 chữ số là **centisecond** (×10 ra ms), 3 chữ số là ms luôn.
- Cuối cùng **sắp xếp tăng dần theo timeMs** — cần cho tìm kiếm nhị phân ở A6.

### A5. `toCleanText` (dòng 87–95)
```java
public static String toCleanText(List<LrcLine> lines) {  // ghép tất cả text, BỎ mốc → cho "card lời" dạng văn bản
    StringBuilder sb = new StringBuilder();
    for (LrcLine line : lines) { if (sb.length() > 0) sb.append('\n'); sb.append(line.text); }
    return sb.toString();
}
```

### A6. `findActiveIndex` — TÌM dòng đang hát (dòng 104–119) ⭐
```java
public static final long LYRICS_OFFSET_MS = 0;   // chỉnh tay nếu lời chạy sớm/muộn toàn cục

public static int findActiveIndex(List<LrcLine> lines, long positionMs) {
    positionMs += LYRICS_OFFSET_MS;
    if (lines.isEmpty()) return -1;
    int lo = 0, hi = lines.size() - 1, result = 0;
    while (lo <= hi) {                            // TÌM KIẾM NHỊ PHÂN
        int mid = (lo + hi) / 2;
        if (lines.get(mid).timeMs <= positionMs) { result = mid; lo = mid + 1; } // mid hợp lệ, thử xa hơn
        else hi = mid - 1;
    }
    return result;   // dòng cuối cùng có timeMs <= vị trí hiện tại = dòng đang hát
}
```
- **Bài toán**: nhạc đang ở giây thứ `positionMs`, dòng nào đang hát? → dòng có mốc **lớn nhất nhưng vẫn ≤** vị trí hiện tại.
- Vì list đã sắp tăng dần (A4), dùng **tìm kiếm nhị phân** O(log n) thay vì quét tuyến tính — vì hàm này bị gọi **10 lần/giây**, phải nhanh.
- `LYRICS_OFFSET_MS` là chốt chỉnh nếu cả bài lời lệch (tăng nếu hiện muộn, giảm nếu sớm).

---

## PHẦN B — Teaser trong màn Player (file `PlayerActivity.java`)

### B1. Vòng lặp cập nhật teaser (dòng 54–62, 118–132)
```java
private List<LrcLine> lrcLines = Collections.emptyList();
private final Handler lyricsHandler = new Handler(Looper.getMainLooper());
private final Runnable lyricsRunnable = new Runnable() {
    @Override public void run() {
        syncLyricsTeaser();
        lyricsHandler.postDelayed(this, 100);   // 100ms/lần → mượt hơn seekbar (500ms)
    }
};

private void startLyricsSync() {
    lyricsHandler.removeCallbacks(lyricsRunnable);
    if (!lrcLines.isEmpty()) lyricsHandler.post(lyricsRunnable);   // chỉ chạy nếu CÓ lời
}
private void syncLyricsTeaser() {
    if (lrcLines.isEmpty()) return;
    long posMs = PlayerManager.getInstance().getCurrentPosition();   // hỏi vị trí phát hiện tại
    int idx = LrcParser.findActiveIndex(lrcLines, posMs);            // tìm dòng đang hát
    if (idx >= 0) b.tvLyricsTeaser.setText(lrcLines.get(idx).text);  // hiện đúng dòng đó
}
```
- Cũng là cơ chế **poll** (như seekbar) nhưng **100ms** cho lời nhảy mượt.
- Mỗi nhịp: hỏi `getCurrentPosition` → `findActiveIndex` → set text dòng đang hát vào teaser.
- Bật ở `onResume` (`startLyricsSync`), tắt ở `onPause` (`removeCallbacks`) → không chạy ngầm khi rời màn.

### B2. Nạp lời khi bài đổi (trong `renderTrack`, dòng 215–235)
```java
String rawLyrics = track.getLyrics();
if (rawLyrics != null && !rawLyrics.isEmpty()) {
    lrcLines = LrcParser.parse(rawLyrics);                       // parse 1 lần
    if (!lrcLines.isEmpty()) {
        b.tvLyricsTeaser.setText(lrcLines.get(0).text);          // hiện tạm dòng đầu
        b.tvLyricsTeaser.setVisibility(View.VISIBLE);
    }
    String cleanText = LrcParser.toCleanText(lrcLines);          // text sạch cho "card lời"
    b.tvLyricsCard.setText(cleanText.isEmpty() ? rawLyrics : cleanText);
    startLyricsSync();                                           // bật vòng lặp teaser
} else {
    lrcLines = Collections.emptyList();
    lyricsHandler.removeCallbacks(lyricsRunnable);
    b.tvLyricsTeaser.setVisibility(View.GONE);
    b.tvLyricsCard.setText("Chưa có lời bài hát");
}
```
- Bài có lời → parse, hiện teaser + card, bật vòng lặp. Không có lời → ẩn teaser, card ghi "Chưa có lời bài hát".

### B3. Mở màn Lyrics đầy đủ (dòng 183–191)
```java
private void openLyrics() {
    Track t = PlayerManager.getInstance().getCurrentTrack();
    if (t == null || t.getLyrics() == null) return;
    Intent in = new Intent(this, LyricsActivity.class);
    in.putExtra("title", t.getTitle());
    in.putExtra("artist", t.getArtistName());
    in.putExtra("lyrics", t.getLyrics());     // truyền chuỗi lời thô qua Intent
    startActivity(in);
}
```
- Bấm nút lời → mở `LyricsActivity`, truyền **chuỗi lời thô** (LyricsActivity tự parse lại).

---

## PHẦN C — Màn Lyrics đầy đủ (file `LyricsActivity.java`)

### C1. onCreate — nhận lời, dựng list (dòng 37–61)
```java
String title  = getIntent().getStringExtra("title");
String artist = getIntent().getStringExtra("artist");
String rawLyrics = getIntent().getStringExtra("lyrics");
b.tvLyricsTitle.setText(title != null ? title : "");
b.tvLyricsArtist.setText(artist != null ? artist : "");
b.btnLyricsBack.setOnClickListener(v -> finish());

lines = LrcParser.parse(rawLyrics);     // parse lại từ chuỗi thô
isLrc = LrcParser.isLrc(rawLyrics);     // có mốc thời gian không?

layoutManager = new LinearLayoutManager(this);
b.rvLyrics.setLayoutManager(layoutManager);
b.rvLyrics.setItemAnimator(null);       // TẮT animation mặc định → đổi dòng sáng không bị "nhấp nháy"
adapter = new LyricLineAdapter(lines);
b.rvLyrics.setAdapter(adapter);
```
- Dùng lại `LrcParser`. `isLrc` quyết định có chạy theo nhạc hay hiện tĩnh.
- `setItemAnimator(null)` để khi `notifyItemChanged` làm dòng sáng lên, RecyclerView không chớp.

### C2. Bật/tắt đồng bộ theo vòng đời (dòng 63–77)
```java
@Override protected void onResume() {
    super.onResume();
    if (isLrc) handler.post(syncRunnable);   // CÓ mốc → chạy theo nhạc
    else adapter.setActiveIndex(0);          // KHÔNG mốc → chỉ sáng dòng đầu (text tĩnh)
}
@Override protected void onPause() { super.onPause(); handler.removeCallbacks(syncRunnable); }
```

### C3. `syncRunnable` + `syncPosition` (dòng 29–88)
```java
private final Runnable syncRunnable = new Runnable() {
    @Override public void run() { syncPosition(); handler.postDelayed(this, 100); } // 100ms
};
private void syncPosition() {
    long posMs = PlayerManager.getInstance().getCurrentPosition();
    int idx = LrcParser.findActiveIndex(lines, posMs);   // dòng đang hát
    if (idx < 0) return;
    adapter.setActiveIndex(idx);                         // tô sáng dòng đó
    if (idx != lastScrollIdx) { lastScrollIdx = idx; scrollToCenter(idx); } // ĐỔI dòng → cuộn vào giữa
}
```
- Vẫn poll 100ms + `findActiveIndex`. Khác teaser: ở đây có **cuộn tự động**.
- `lastScrollIdx` tránh cuộn lại liên tục — chỉ cuộn khi **đổi sang dòng mới**.

### C4. `scrollToCenter` — cuộn dòng đang hát vào GIỮA màn (dòng 90–101)
```java
LinearSmoothScroller scroller = new LinearSmoothScroller(this) {
    @Override public int calculateDtToFit(int viewStart,int viewEnd,int boxStart,int boxEnd,int snap) {
        return (boxStart + (boxEnd - boxStart)/2) - (viewStart + (viewEnd - viewStart)/2); // căn giữa
    }
};
scroller.setTargetPosition(position);
layoutManager.startSmoothScroll(scroller);
```
- Mặc định RecyclerView cuộn item lên **đầu** màn. Ghi đè `calculateDtToFit` để đưa nó vào **chính giữa** → karaoke chuẩn (dòng đang hát luôn ở giữa).

### C5. `LyricLineAdapter` (file `adapter/LyricLineAdapter.java`)
```java
private int activeIndex = -1;
public void setActiveIndex(int newIndex) {
    if (newIndex == activeIndex) return;        // không đổi → bỏ qua
    int old = activeIndex; activeIndex = newIndex;
    if (old >= 0) notifyItemChanged(old);       // vẽ lại dòng CŨ (mờ đi)
    if (newIndex >= 0) notifyItemChanged(newIndex); // vẽ lại dòng MỚI (sáng lên)
}
@Override public void onBindViewHolder(VH holder, int position) {
    holder.tv.setText(lines.get(position).text);
    holder.tv.setAlpha(position == activeIndex ? 1.0f : 0.35f);  // active = rõ, còn lại = mờ
}
```
- **Tối ưu**: chỉ `notifyItemChanged` **2 dòng** (cũ + mới) thay vì vẽ lại cả danh sách → mượt.
- Dòng đang hát `alpha = 1.0` (rõ), các dòng khác `0.35` (mờ).

---

## PHẦN D — `TimeUtil` (file `util/TimeUtil.java`)
```java
public static String formatSeconds(int totalSeconds) {
    int m = totalSeconds / 60, s = totalSeconds % 60;
    return String.format(Locale.US, "%d:%02d", m, s);   // 83 giây → "1:23"
}
public static String formatMs(long ms) { return formatSeconds((int)(ms / 1000)); } // ms → "m:ss"
```
- Đổi giây/mili-giây thành chuỗi `m:ss`. `%02d` để giây luôn 2 chữ số (`1:05` chứ không `1:5`). Dùng ở seekbar + tổng thời gian màn Player.

---

## Tóm tắt 1 đoạn

Lời lưu ở `track.lyrics`. `LrcParser.parse` đổi chuỗi LRC `[mm:ss.xx]` thành `List<LrcLine>(timeMs, text)` đã sắp theo thời gian; `findActiveIndex` dùng **tìm kiếm nhị phân** để biết dòng nào đang hát theo vị trí phát. Màn Player có **teaser** (poll 100ms, hiện 1 dòng đang hát); bấm nút lời mở `LyricsActivity` hiển thị **toàn bộ** qua `LyricLineAdapter` (dòng active alpha 1.0, còn lại 0.35), poll 100ms để tô sáng + **cuộn dòng đang hát vào giữa**. `TimeUtil` format thời gian `m:ss`.

Tiếp: **`04_LUONG_NGHE_SI.md`**.
