# GAME DESIGN DOCUMENT
## Dự án: FILL (Working Title) — Puzzle Line-Fill Clone

| | |
|---|---|
| **Thể loại** | Puzzle, Casual / Hyper-casual |
| **Nền tảng** | Mobile (Android/iOS) — engine Unity 6000.3.6f1, URP 2D |
| **Đối tượng người chơi** | Mọi lứa tuổi, người thích game giải đố ngắn, "one more level" |
| **Trạng thái** | Prototype (1 scene Gameplay, 1 level mẫu, có Level Editor riêng) |
| **Người viết** | Game Designer (Fresher) |
| **Phiên bản tài liệu** | 0.1 — Draft dựa trên source code hiện có |

---

## 1. TỔNG QUAN Ý TƯỞNG (GAME OVERVIEW)

### 1.1 Elevator Pitch
Một lưới ô vuông xuất hiện với vài ô đã được "khóa" (tô sẵn). Người chơi chỉ cần **kéo (drag) một đường liên tục** qua các ô còn trống để lấp đầy toàn bộ bảng. Đường vẽ có thể kéo dài thêm ở đầu hoặc cuối, và có thể **rút ngắn lại (undo)** bằng cách kéo ngược — tạo cảm giác thao tác mượt, "chill", không giới hạn thời gian, phù hợp chơi giết thời gian.

### 1.2 Core Fantasy
Cảm giác "tưới nước", "tô màu", "nối liền mạch" toàn bộ bảng chỉ bằng một nét vẽ duy nhất — đơn giản để hiểu trong 3 giây, nhưng cần tư duy không gian để không tự làm bí đường đi.

### 1.3 Điểm khác biệt / tham chiếu thị trường
- Tương tự cơ chế của các game "Fill", "One Line", "Flow Free", "Zip"/"Snake path" đang thịnh hành dạng short-form puzzle trên TikTok/Reels.
- Điểm mạnh có thể khai thác: cơ chế **vẽ 2 đầu (đầu & cuối)** đã có sẵn trong code — cho phép thiết kế level phức tạp hơn flow thường thấy (không chỉ nối 1 đầu mà có thể mở rộng cả 2 phía).

---

## 2. CORE GAMEPLAY LOOP

```
Xem lưới & ô đã khóa
        │
        ▼
Chạm & kéo chuột/ngón tay qua các ô liền kề (4 hướng)
        │
        ▼
Ô được tô đầy (Filled) theo đường kéo ─── kéo lùi lại → Undo (Remove)
        │
        ▼
Kiểm tra: Toàn bộ lưới đã Filled? ──No──► Tiếp tục kéo / chỉnh đường đi
        │Yes
        ▼
Level Complete → (delay 2s) → Load level tiếp theo
```

**Vòng lặp phiên chơi (Session Loop):** Vào app → Chơi level hiện tại → Thắng → Level tiếp theo tự động → ... → Hết bộ level / quay lại (hiện tại code load lại scene đầu = restart, cần bổ sung hệ thống chuyển level thực sự — xem mục 8 Backlog).

---

## 3. LUẬT CHƠI & CƠ CHẾ CHI TIẾT (RULES & MECHANICS)

Dựa theo logic thực tế trong `GameManager.cs` và `Cell.cs`:

### 3.1 Thành phần lưới (Grid)
- Lưới kích thước **Row × Col**, đọc từ `Level` (ScriptableObject) chứa danh sách `Data` (0 = ô trống, 1 = ô khóa/blocked).
- Mỗi ô (`Cell`) có 3 trạng thái màu:
  - **Empty** (trống, chưa vẽ)
  - **Blocked** (đã khóa sẵn — coi như đã "Filled" ngay từ đầu, không thể chỉnh sửa bằng kéo)
  - **Filled** (đã được người chơi tô qua)

### 3.2 Thao tác vẽ đường (Draw Path)
Người chơi dùng chuột/ngón tay (giữ + kéo) trên lưới. Hệ thống xử lý theo **vị trí ô hiện tại (start) và ô kế tiếp (end)** mỗi frame kéo:

1. **Bắt đầu đường mới (AddEmpty):** Nếu chưa có đoạn nào được vẽ (edges rỗng) và cả 2 ô đều đang trống → tạo đoạn nối đầu tiên, tô Filled cả 2 ô.
2. **Nối tiếp ở cuối (AddToEnd):** Nếu ô bắt đầu (start) là ô **cuối cùng** trong đường hiện tại và ô kế tiếp (end) đang trống → nối dài thêm ở đuôi đường.
3. **Nối tiếp ở đầu (AddToStart):** Tương tự nhưng nối vào **đầu đường** — đây là điểm khác biệt lớn so với game Flow thông thường (chỉ nối 1 đầu).
4. **Rút ngắn từ cuối (RemoveFromEnd):** Nếu người chơi kéo lùi lại đúng ô liền trước ô cuối → xóa ô cuối khỏi đường (undo).
5. **Rút ngắn từ đầu (RemoveFromStart):** Tương tự nhưng ở đầu đường.
6. Sau mỗi thao tác, nếu đường chỉ còn **đúng 1 ô** (không tạo được đoạn nối nào) → tự động xóa ô đó (`RemoveEmpty`) để tránh trạng thái "đường 1 điểm" vô nghĩa.

> **Ràng buộc quan trọng:** Chỉ được kéo giữa **2 ô liền kề theo 4 hướng** (trên/dưới/trái/phải) — không đi chéo. Không thể vẽ đè lên ô đã Filled (trừ khi đó là ô đang undo).

### 3.3 Điều kiện thắng (Win Condition)
- Toàn bộ ô trong lưới (kể cả ô Blocked, vốn mặc định Filled) phải ở trạng thái **Filled**.
- Khi thỏa điều kiện → khóa input (`hasGameFinished = true`) → chờ 2 giây → chuyển scene.

### 3.4 Trạng thái thua / giới hạn
- **Hiện chưa có điều kiện thua, giới hạn thời gian, hay số bước.** Người chơi có thể thử sai vô hạn lần (vẽ/undo) cho tới khi tìm ra lời giải đúng.
- Đây là điểm cần quyết định thiết kế: giữ nguyên phong cách "zen/relaxing" (không giới hạn) hay bổ sung thử thách (giới hạn số nước đi, thời gian, số sao dựa trên hiệu suất).

### 3.5 Ô đặc biệt (tiềm năng mở rộng — chưa có trong code)
Hiện tại chỉ có 2 loại ô: Trống và Khóa. Đề xuất bổ sung ở các milestone sau (xem mục Content Roadmap):
- Ô đích bắt buộc (phải là điểm bắt đầu/kết thúc đường)
- Ô cấm đi qua 2 lần (hiện đã ngầm định vì không cho vẽ đè)
- Ô một chiều, ô cổng (portal) để tăng độ khó ở các world sau

---

## 4. LEVEL DESIGN

### 4.1 Cấu trúc dữ liệu Level
- `Level` là ScriptableObject: `Row`, `Col`, `Data` (list int 0/1) — rất gọn nhẹ, dễ tạo hàng loạt, dễ lưu dưới dạng file cấu hình (JSON) nếu cần tải level từ server sau này.

### 4.2 Công cụ tạo Level (Level Generator)
Có sẵn 1 **scene Editor riêng (`Generator.unity`)** với script `LevelGenerator.cs`:
- Thiết kế viên nhập số **Row/Col** mong muốn → tool tự sinh lưới trống.
- **Chuột phải** vào 1 ô: bật/tắt trạng thái Blocked (đảo ngược `ChangeState`).
- **Chuột trái kéo:** vẽ thử đường đi ngay trong tool để kiểm tra level có "chơi được" hay không (dùng chung logic với Gameplay).
- Dữ liệu được lưu trực tiếp vào asset `Level` (`EditorUtility.SetDirty`).

→ Đây là **workflow chính để Designer tạo nội dung**: mở scene Generator, chỉnh Row/Col, click chuột phải đặt ô khóa, kéo thử để test, lưu asset, gán vào `GameManager` trong scene Gameplay.

### 4.3 Nguyên tắc thiết kế Level (đề xuất cho Designer)
1. **Luôn tồn tại ít nhất 1 lời giải hợp lệ** — nên dùng thuật toán sinh đường Hamiltonian-path ngược (vẽ đường đi phủ kín lưới trước, sau đó đặt ô Blocked tại các điểm mốc) thay vì đặt ngẫu nhiên rồi kiểm tra.
2. **Độ khó tăng dần theo kích thước lưới và số ô Blocked**: 
   - World 1 (Tutorial): lưới 3×3 – 4×4, ít ô Blocked, đường đi gần như thẳng.
   - World 2: 5×5 – 6×6, thêm ô Blocked tạo khúc cua bắt buộc.
   - World 3+: 7×7 trở lên, bố cục Blocked tạo nhiều nhánh cụt (dead-end) đánh lừa, buộc dùng cơ chế "nối 2 đầu" và "undo" nhiều hơn.
3. **Test bằng chính Level Generator** trước khi đưa vào build (đảm bảo *unique solvability* nếu muốn có tính năng "gợi ý/1 đáp án đúng duy nhất").

### 4.4 Progression đề xuất
| World | Số level | Kích thước lưới | Cơ chế mới giới thiệu |
|---|---|---|---|
| 1 – Tutorial | 5 | 3×3–4×4 | Kéo cơ bản, khái niệm ô khóa |
| 2 – Easy | 15 | 4×4–5×5 | Undo (kéo lùi), nối 2 đầu |
| 3 – Medium | 20 | 5×5–6×6 | Bố cục dead-end, lưới không vuông (hình chữ nhật) |
| 4 – Hard | 20 | 6×6–8×8 | Blocked pattern phức tạp, ít ô trống dư thừa |
| 5 – Expert | ∞ (procedural) | 8×8+ | Random/daily challenge sinh bằng thuật toán |

---

## 5. GIAO DIỆN & TRẢI NGHIỆM (UI/UX)

> **Lưu ý:** Phần này hiện **chưa có trong code** (chưa thấy Canvas/UI script nào ngoài camera & scene Gameplay). Đây là phần Designer cần bổ sung.

### 5.1 Màn hình cần có (đề xuất)
- **Main Menu:** Play, chọn World/Level (level map), Settings, (Remove Ads nếu monetize).
- **HUD trong Gameplay:** Số thứ tự level, nút Undo tổng (reset toàn bộ đường vẽ về đầu), nút Restart, nút Hint (gợi ý bước tiếp theo), nút Home/Pause.
- **Popup Win:** Hiệu ứng ăn mừng (confetti/scale bounce cho toàn lưới), số sao đạt được (nếu áp dụng chấm điểm), nút Next Level / Home.
- **Level Select Map:** dạng đường mòn (path map) hiển thị các level đã/chưa mở khóa — mẫu phổ biến ở game casual.

### 5.2 Feedback & Juice (đề xuất bổ sung vào code)
- Hiệu ứng khi tô 1 ô: pop scale nhẹ (0.9→1) + rung nhẹ (haptic) trên mobile.
- Âm thanh: tick nhẹ mỗi ô được tô, âm khác khi undo, fanfare khi thắng level.
- Trail/particle chạy dọc theo đường vẽ để tăng cảm giác "mượt tay".
- Khi thắng: hiệu ứng sóng lan theo thứ tự tô (wave reveal) thay vì delay cứng 2 giây im lặng như hiện tại.

---

## 6. NGHỆ THUẬT & ÂM THANH (ART & AUDIO DIRECTION)

- **Phong cách hình ảnh đề xuất:** Flat/minimalist 2D, bảng màu pastel dịu mắt (phù hợp thể loại thư giãn/casual), tương phản rõ giữa 3 trạng thái ô (Empty/Blocked/Filled) để không gây nhầm lẫn màu (cân nhắc kiểm tra cho người mù màu).
- Asset hiện có: `Pixel.png`, `circle.png` (placeholder), TextMesh Pro cho UI text.
- **Âm thanh:** nhạc nền loop nhẹ nhàng (lo-fi/ambient), SFX ngắn cho thao tác kéo/tô/undo/thắng.

---

## 7. THÔNG SỐ KỸ THUẬT (TECHNICAL SPECS)

| Hạng mục | Chi tiết hiện tại |
|---|---|
| Engine | Unity **6000.3.6f1**, Universal Render Pipeline (2D) |
| Input | Legacy `Input.GetMouseButton` (cân nhắc migrate sang **Input System** — package `InputSystem_Actions.inputactions` đã có sẵn trong project nhưng chưa được dùng trong gameplay code) |
| Kiến trúc script chính | `GameManager` (singleton, xử lý input & luật chơi), `Cell` (trạng thái + hiển thị từng ô), `Level` (ScriptableObject dữ liệu level), `LevelGenerator` (editor-only tool) |
| Lưu trữ dữ liệu | Level lưu dưới dạng ScriptableObject `.asset` — cần cân nhắc chuyển sang JSON/Addressables nếu số lượng level lớn (dễ tải rời khỏi build, dễ A/B test nội dung) |
| Multi-scene | Hiện có 2 scene: `Gameplay.unity` (chơi thật) và `Generator.unity` (editor tool, không build vào game) |

### 7.1 Nợ kỹ thuật / rủi ro cần lưu ý cho team Dev
- `GameFinished()` hiện **load lại scene 0** (không có hệ thống quản lý danh sách level/level index) → cần `LevelDatabase`/`GameProgressManager` để chuyển đúng level tiếp theo và lưu tiến trình (PlayerPrefs/save file).
- Chưa có xử lý **resize theo tỉ lệ màn hình thiết bị** ngoài việc set orthographic size theo Row/Col — cần test trên nhiều tỉ lệ màn hình mobile (an toàn vùng UI/Safe Area).
- Input hiện chỉ hỗ trợ **1 điểm chạm** (mouse/single touch) — cần đảm bảo không lỗi trên multi-touch thực tế của thiết bị di động.

---

## 8. ĐỊNH HƯỚNG NỘI DUNG & MILESTONE (đề xuất)

| Giai đoạn | Mục tiêu |
|---|---|
| **M1 – Vertical Slice** | Hoàn thiện 10 level tay (World 1–2), thêm UI cơ bản (Menu, HUD, Win popup), hệ thống chuyển level & lưu tiến trình |
| **M2 – Content & Juice** | Thêm 40–60 level, hoàn thiện âm thanh/hiệu ứng, hint system, level select map |
| **M3 – Retention & Monetize** | Daily challenge (level sinh procedural), hệ thống sao/thành tích, tích hợp quảng cáo (rewarded ads cho hint/skip), IAP remove ads |
| **M4 – Polish & Soft Launch** | Tối ưu hiệu năng, đa dạng thiết bị, A/B test độ khó, thu thập dữ liệu analytics (level nào rớt nhiều người chơi) |

---

## 9. GHI CHÚ CHO NGƯỜI KẾ NHIỆM (OPEN QUESTIONS)

Vì đây là bản GDD viết ngược từ source code có sẵn (chưa có tài liệu gốc/README kèm theo), các câu hỏi sau cần Product Owner/Lead xác nhận:
1. Game nhắm tới mô hình kinh doanh nào — Ads-only hyper-casual hay Premium/no-ads?
2. Có cần hệ thống thắng theo **số sao/hiệu suất** (VD: số bước tối thiểu) hay chỉ cần hoàn thành là qua level?
3. Có giữ tính năng "nối đường ở cả 2 đầu" làm điểm bán hàng (USP) hay đơn giản hóa về 1 đầu như game Flow gốc để dễ tiếp cận người chơi mới?
4. Định hướng tên thương hiệu cuối cùng (hiện đang để "Fill" tạm thời do trùng nhiều game khác trên store).

---

*Tài liệu này được xây dựng dựa trên việc đọc và phân tích trực tiếp source code (`Cell.cs`, `GameManager.cs`, `Level.cs`, `LevelGenerator.cs`) trong repo `Fill_clone-main`. Cần cập nhật lại khi có thêm asset/tính năng mới hoặc tài liệu gốc từ team.*
