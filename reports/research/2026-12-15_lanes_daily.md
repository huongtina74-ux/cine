# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 15/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 15/12/2026 ~03:30–03:40 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-15/`:
- `key_videos.csv`: 218 video (luật A/C, chụp lại so với 11/12, mọi video ≤4 ngày).
- `channel_summary.csv`: 41/59 kênh watchlist (ngày tạo kênh, trung vị Short/dài, ngày đăng gần nhất).
- `search_this_week.csv`: 4 trang tìm kiếm "This week" (59 video).

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 14 liên tiếp).** Blender/MCP tắt (`localhost:9876` từ chối, thử 2 lần). Không đọc `.env`, không gọi API.
- **Algrow: KHÔNG dùng được** (`/api/viral-videos` vẫn `401 auth_required`).
- **Dự phòng: 79/80 lượt tải** trang công khai: 59 + 16 RSS kênh, 4 trang tìm kiếm.
- **Sự cố của tôi:** 33 lượt RSS đầu bị lỗi phân tích (trang YouTube chặn `DOMParser` bằng Trusted Types). Đã sửa giữa chừng, nhưng hết ngân sách → chỉ tải lại 16 kênh quan trọng nhất. **18 kênh không đo được vòng này** (chủ yếu X-S1 nhỏ, MC-L2 nhỏ, Gargamel/Blendverse/Windie). Các trend phụ thuộc kênh này **không bị tính là "không thấy"**. Vòng sau dùng regex ngay từ đầu.
- **Khoảng đo:** vòng trước ~19:00 UTC 11/12, vòng này ~03:35 UTC 15/12 → **~81 giờ** (không có vòng 12–14/12). "+X/81 giờ" là OBSERVED; quy về 24 giờ ≈ ×0,30 (ESTIMATED).
- **Giới hạn:** "Trung vị" = trung vị các video cùng định dạng khác trong 15 video mới nhất. Số sub lấy từ watchlist (09/12 hoặc cũ hơn). Tìm kiếm Shorts công khai vẫn không dùng được → luật C cho Shorts chỉ dựa vào RSS watchlist. Chưa xem video nào; mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **MC-S2: Voxel chưa chết — nhận định 11/12 SAI.** Voxelizer [1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo) **2.285.346 ở ngày 4,5 (+1,94M/81 giờ) ≈ 2.450× sub** (kênh 932 sub). Có thêm 3 video voxel vượt 1M. Song song, **factory** vẫn mạnh: Craft Lab3D [Wood Factory](https://www.youtube.com/shorts/vg67O3xa6-Y) **6,71M, tăng tốc ở ngày 19**.
2. **X-S1: Mildly Elsewhere chuyển sang dạng "Why He…".** [He Filled a Pool in the Desert for 6,000 Thirsty Camels](https://www.youtube.com/shorts/vjekeyv1vtw) **1.620.225 / 65 giờ = 39× trung vị**, [Why He Soaked His Cows With a Fire Hose](https://www.youtube.com/shorts/9wpBZft8Vkk) 525K / 26 giờ. Kênh đăng ~5 Short/ngày, chỉ ~3/15 trúng.
3. **MC-L2: "Tôi tự tạo ra quái vật" (S12) lên hot ở 3 kênh.** LookOut 618K / 6 ngày, Daniel Krafft "I Designed Custom Minecraft Bosses [FULL MOVIE]" 336K / 1 ngày, zerskii 167K / 4 ngày. **Đây là khung khớp nhất với IP thực thể gốc của ta.**
4. **MC-S1: build battle vẫn sống.** HamsterWorker BURGER **1,95M, tăng tốc ở ngày 10**. Mochi trở lại "Who builds…" (27–32× sub). Yam "Pushed Off The Blocks" 241K / 11 giờ.
5. **MC-L1: "ULTRA REALISTIC" sống lại** (2 kênh mới, Alaska 163K / 3 ngày). aCookieGod "10,000 Days [FULL MOVIE]" vượt 1M.

**Đã nâng lên nguyên tắc dài hạn** (đúng ≥4 tuần):
- MC-S2 L4: Factory loop.
- MC-L1 L4: Nơi cô lập làm đồng hồ đếm ngược.
- MC-S1 L3: Thi đấu có người thắng.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng (OBSERVED, +81 giờ):**
| Video | 15/12 | +81 giờ | Ghi chú (INFERRED) |
|---|---|---|---|
| aCookieGod — 100 Days in EXPANDING BIOMES | 1.809.426 | +154K | |
| [aCookieGod — 10,000 Days [FULL MOVIE]](https://www.youtube.com/watch?v=Q2yOBzD7QqY) | **1.001.216** | +127K | **vượt 1M ở ngày 12** |
| Forge Labs — Appalachian | 2.969.228 | +126K | đuôi dài |
| [Tomatikk — Gas Station in Infinite Corn](https://www.youtube.com/watch?v=FPwJJ3wSxVk) | **640.315** | +114K | **6,9× sub**, vẫn tăng ở ngày 11 |
| [KnightMC — WATERFALL](https://www.youtube.com/watch?v=68M_oR_rP7Y) | 142.356 | +19K | **30,5× sub, 5,7× trung vị** |
| [Doublesal — DESERTED BEACH](https://www.youtube.com/watch?v=ONyk2vu5P2I) | 145.328 | +36K | |
| BlakeCraft — Train in Zombie Apocalypse | 18.528 | +8K | yếu |

**Video vượt trội (A):** KnightMC WATERFALL vẫn là outlier rõ nhất (30× sub). Không có bản mới. EYstreem "ROCK" và JoofyLooby **không đo** (ngoài watchlist, không trong tìm kiếm tuần này).

**Bùng nổ (C) — tìm kiếm "This week":** không có video ≥1M mới. Đáng chú ý:
- unsorted guy [Surviving Alaska Wilderness in ULTRA REALISTIC Hardcore Minecraft](https://www.youtube.com/watch?v=9dHOt0YicFo): 163K / 3 ngày (3h21).
- MaxCraft "YOU Survive 100 Days as DOCTOR DOOM": 224K / 2 ngày (IP → chỉ học khung "vai trò").
- Tootsie "100 Days Transforming a VILLAGE": 116K / 2 ngày.
- disruptive builds "100 Days of ULTRA REALISTIC Minecraft Hardcore": 56K / 15 giờ.
- Cụm "1000 Days [FULL MOVIE]" (Pumpkwins, Zetro, Lusmax, ItsTalis) chỉ 9–42K → **bão hoà**; "1000 Days" không còn tự kéo view.

**Vì sao Infinite Corn vẫn tăng / bản lề (INFERRED):** một bối cảnh lạ, nói được trong một câu (trạm xăng bỏ hoang giữa cánh đồng ngô vô tận) → thumbnail tự kể chuyện. **Bản lề:** "nơi quen bị đặt vào môi trường vô tận".

**Đối thủ mới (B):** không có kênh xác minh được. **Ứng viên cho vòng sau** (chưa kiểm ngày tạo, hết lượt tải): unsorted guy, disruptive builds, Daniel Krafft (xem MC-L2).

**Trend:**
- **Giữ hot:** S2, S3. S3 đã nâng thành **L4 dài hạn**.
- **Sống lại:** S4 ULTRA REALISTIC declining → **watching**.
- **Giữ watching:** S5, S9.
- **Hạ:** S10 hot → **watching** (bản nhóm mới chỉ 44–109K).
- **Kết thúc:** S8 → **expired** (3 vòng không thấy).
- **Giữ declining:** S6 (chỉ còn đuôi).

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (S3/L4). *Giữ đề xuất ưu tiên.*
2. **I Survived 100 Days in an ULTRA REALISTIC Frozen Fjord** (S4 × S3): tận dụng ánh sáng/sương/nước của Blender; bối cảnh gốc, không dùng mod realistic của người khác.
3. **I Survived 100 Days at an Abandoned Ferry Stuck in an Endless Ice Sea** (kiểu "nơi quen + vô tận"): nơi bỏ hoang + môi trường vô tận + biển.

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tăng trưởng (OBSERVED, +81 giờ):**
| Video | 15/12 | +81 giờ | Ghi chú |
|---|---|---|---|
| [Swayle — Fallen Angel Mod](https://www.youtube.com/watch?v=nABINB9lMc0) | **989.842** | **+386K** | sắp 1M ở ngày 6,3 |
| [Covey — CRAWLING Through Your Hallways (FULL MOVIE)](https://www.youtube.com/watch?v=25TzBSO4-88) | **876.233** | **+312K** | **13,6× sub**, ~92K/24 giờ đều |
| al1 — SCP: VOID | 1.645.098 | +86K | |
| Swayle — Why Is Nobody Talking… | 1.350.420 | +87K | |
| [Nefloq — Arachnophobia](https://www.youtube.com/watch?v=jxxuPphrN5Y) | 141.120 / 108 giờ | +108K | 2,0× trung vị (luật A ≤5 ngày) |
| Nefloq — Dinosaurs Still Rule | 496.060 | +37K | 7,2× trung vị |
| Swayle — King Ghidorah | 364.018 / 60 giờ | mới | 0,5× trung vị (IP) |
| Syllo — Something Wants Me Out of The Desert... | 39.129 / 28 giờ | mới | yếu (0,2×) |

**Bùng nổ (C) — tìm kiếm "This week":**
- [LookOut — LookOut3D Plays a LookOut3D HORROR MOD](https://www.youtube.com/watch?v=n6LePBcvqIg): 618K / 6 ngày.
- [LookOut nhóm — We Played The NEW HORRIFYING Fallen Angel Mod](https://www.youtube.com/watch?v=OnQdiEf900A): 370K / 3 ngày.
- [Daniel Krafft — I Designed Custom Minecraft Bosses... [FULL MOVIE]](https://www.youtube.com/watch?v=vzx4Jr1_qpo): 336K / 1 ngày (2h03).
- [zerskii — I Created The Most Terrifying Horror Mod…](https://www.youtube.com/watch?v=j53TAh9hVu8): 167K / 4 ngày.
- Vivilly "I Survived FAST FREDBEAR" 186K (IP), Chiefxd psychological 155K.
- Jemario "I Combined EVERY Slop Horror Mod" 131K / 4 ngày (kênh không đo RSS được).

**Vì sao S12 thắng / bản lề (INFERRED, chưa xem video):** Người xem không chỉ sợ con quái mà còn tò mò **ai làm ra nó và làm thế nào**. "Tôi tự thiết kế" hứa hẹn cả hậu trường lẫn màn đối đầu. Daniel Krafft ghép thêm FULL MOVIE nên đạt 336K trong 1 ngày.
**Bản lề cho ta:** ta *thật sự* thiết kế thực thể gốc. Video kiểu "I Designed a Monster That Learns Your Habits… Then Let It Hunt Me" kể quá trình thiết kế (luật chơi của thực thể, L4) rồi chuyển sang sinh tồn. Không dùng quái/mod của người khác.

**Đối thủ mới (B):** không có kênh xác minh. Ứng viên: Daniel Krafft (cần kiểm ngày tạo + 10 tiêu đề).

**Trend:**
- **Giữ hot:** S2, S8 (Fallen Angel lan sang kênh thứ 2).
- **Lên hot:** S12 watching → **hot** (3 kênh).
- **Giữ watching:** S5.
- **Giữ declining:** S11 (Nefloq bản muộn chỉ 141K).
- **Không thấy (đếm vòng):**
  - vòng 1: S3, S6, S10 (chỉ còn đuôi);
  - vòng 2: S9.

**Ý tưởng gốc:**
1. **I Designed a Monster That Copies Whatever You Build… Then It Hunted Me [FULL MOVIE]** (S12 × L4): nửa đầu là "bàn thiết kế" với 3 luật, nửa sau là sinh tồn. *Đề xuất ưu tiên mới.*
2. **Something Is Knocking From Inside Your Walls…** → tập 2 → FULL MOVIE (S2, mô hình Covey). Giữ.
3. **Something Fell From the Sky Above the Lighthouse…** (S8 "thực thể thiên giới", bản gốc của ta; không dùng thiên thần/Fallen Angel của mod người khác).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

| Video | 15/12 | +81 giờ | Ghi chú |
|---|---|---|---|
| [HamsterWorker — BURGER BUILD BATTLE](https://www.youtube.com/shorts/9KG0Qva18_0) | **1.949.940** | **+604K** | tăng tốc ở ngày 10 |
| [Mochi — Glass House vs Nether Fortress](https://www.youtube.com/shorts/IKF0VDh_apc) | 295.166 / 76 giờ | mới | **32× sub**, 3,1× trung vị |
| [Mochi — Who builds the best house?](https://www.youtube.com/shorts/ZMwS56fykoY) | 249.038 / 41 giờ | mới | **27× sub**, luật A ≤5 ngày |
| [Yam — Pushed Off The Blocks — Who Hits The Box?](https://www.youtube.com/shorts/n-o0VUGL4rs) | 241.447 / 11 giờ | mới | **5,8× trung vị** |
| Mochi — Who can build the best roller coaster? | 237.485 | +69K | |
| Mega Cascade — Floor Test: Falling Giant Creeper | 84.999 / 59 giờ | mới | 2,4× trung vị |
| Mega Cascade — Only One Giant Strider… 1, 2 or 3? | 5.508 / 11 giờ | mới | **yếu** |
| HamsterWorker — FRIES BUILD BATTLE | 62.616 / 60 giờ | mới | 0,3× trung vị |

**Vì sao thắng / bản lề (INFERRED):**
- BURGER tăng tốc nhưng FRIES (cùng khung, cùng kênh) chỉ 0,3×. **Món đồ không quyết định;** có lẽ do thumbnail hoặc lần đầu được thuật toán đẩy. Đừng suy ra "đồ ăn = thắng".
- Mochi quay lại "Who builds…" sau khi khung "Don't…" yếu dần: **nhà/công trình** là chủ đề ai cũng muốn so sánh.
- Mega Cascade lặp nguyên câu "1, 2 or 3" lần 2 thì chỉ 5,5K. **Bản lề:** giữ cơ chế dự đoán, **đổi câu hỏi mỗi bản**.

**Đối thủ mới (B):** không có (không có tìm kiếm Shorts).

**Trend:**
- **Giữ hot:** S1 (đã nâng thành **L3 dài hạn**), S5 (có cảnh báo lặp chữ).
- **Lên hot:** S7 watching → **hot** (Yam 241K / 11 giờ).
- **Hạ:** S6 watching → **declining**.

**Ý tưởng gốc:**
1. **Who Builds the Best Lighthouse? Keeper vs Fisher vs Lantern** (S1/L3): 3 nhân vật gốc, đáp án lúc bão ập đến ở giây cuối. *Đề xuất ưu tiên.*
2. **Three Lantern Keepers Jump: Honey, Hay or Moss — Who Lands Safe?** (S5): giữ, nhưng không dùng lại nguyên câu "Call it: 1, 2 or 3".
3. **Pushed Off the Pier — Who Lands in the Boat?** (S7): bẫy vật lý 6–8 giây với 3 nhân vật gốc.

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

| Video | 15/12 | +81 giờ | Ghi chú |
|---|---|---|---|
| [Craft Lab3D — Wood Factory](https://www.youtube.com/shorts/vg67O3xa6-Y) | **6.707.736** | **+1,29M** | tăng tốc ở ngày 19 |
| Craft Lab3D — JAIL | 4.026.585 | +606K | |
| TeardownTown — Tiny to Colossal Creeper VS Planets | 3.235.070 | +22K | phẳng |
| VOXCRASH — Creeper → Cat | 2.343.215 | +406K | vẫn nở |
| [Voxelizer — 1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo) | **2.285.346** | **+1,94M** | **~2.450× sub** |
| VOXCRASH — Nitwit vs Every Job Block | 1.121.228 | +186K | vượt 1M |
| CuBerry — Which Earth Will Destroy All Zombies? | 1.052.908 | +61K | vượt 1M |
| Voxelizer — 1 to 10000 Hearts | 1.028.476 | +95K | đợt 2, vượt 1M |
| [VOXCRASH — 10,868 Sheep → Creeper](https://www.youtube.com/shorts/OlH4FsjmUps) | 831.166 / 112 giờ | **+628K** | luật A ≤5 ngày |
| TeardownTown — Tiny to Colossal Zombies VS Shields | 362.971 / 106 giờ | +176K | 2,2× trung vị |
| Voxelizer — How many Mob Heads… | 326.641 / 38 giờ | mới | 350× sub |
| 3D Animation Blender — Upgrading Earth vs Mobs | 136.632 / 17 giờ | mới | 2,0× trung vị |
| Robinson — Steve vs Excavators | 38.503 / 33 giờ | mới | sàn 30–43K (Short thứ 13) |

**Sửa nhận định (OBSERVED):** 11/12 tôi viết "video voxel chết ở ~ngày 2,5". **Sai.** Earths tăng thêm 1,94M sau đó, Hearts có đợt 2 vượt 1M. **Vòng đời có hai kiểu:** đa số bản chết ở ngày 2–3, bản thắng lớn có đợt 2–3 (giống factory).

**Vì sao thắng / bản lề (INFERRED):**
- Voxel và factory đều bán **"một quá trình biến đổi có đích đến"** (vỡ đến khối cuối / ra sản phẩm cuối). Người xem ở lại để thấy kết quả.
- Robinson làm voxel bằng **Blender** nhưng 13 bản vẫn chỉ 30–43K. Khác biệt với Voxelizer (INFERRED):
  - con số leo thang (1 → 1.000);
  - vật thể vũ trụ;
  - nạn nhân quen mặt.
  → Công cụ không phải lý do.
- **Bản lề:** **mascot gốc phải quen mặt trước** (chuỗi Short giới thiệu), rồi mới dùng khung đếm/factory.

**Đối thủ mới (B):** không có.

**Trend:**
- **Giữ hot:**
  - S2 (đã nâng thành **L4 dài hạn**);
  - S5;
  - S8 (mạnh nhất ngách cùng S2).
- **Sống lại:** S7 declining → **watching**.
- **Giữ:** S4 watching; S1 declining.
- **Không đo được:** S6 (Blendverse không đo).

**Ý tưởng gốc:**
1. **[Mascot] vs Every Lighthouse Machine | Factory | Satisfying Loop** (L4): bền nhất, đề xuất làm trước để giới thiệu mascot. *Ưu tiên.*
2. **1 to 1,000 Moons VS Giant [mascot]** (S8 × S5, voxel trong Blender): làm sau khi mascot đã có 3–5 Short. *Vẫn chờ owner duyệt voxel.*
3. **Upgrading the Lantern Until It Melts 100 Snowmen** (S7, nâng cấp theo nấc).

---

## X-S1 — Giải thích 3D "How it works / How to build X"

| Video | 15/12 | Ghi chú |
|---|---|---|
| [Mildly — He Filled a Pool in the Desert for 6,000 Thirsty Camels](https://www.youtube.com/shorts/vjekeyv1vtw) | **1.620.225 / 65 giờ** | **39× trung vị, 13× sub** (luật A + C) |
| [Mildly — Why He Soaked His Cows With a Fire Hose](https://www.youtube.com/shorts/9wpBZft8Vkk) | 525.456 / 26 giờ | 12,7× trung vị |
| Mildly — She Dug a Giant Hole in the Snowbank Before the Plow Came | 250.413 / 50 giờ | 6× trung vị |
| Mildly — 12 Short khác trong 3 ngày | 0,7K–95K | đa số yếu |
| [Exploded Works — Crude Oil](https://www.youtube.com/watch?v=u6iVcu-BDBE) (dài) | 701.214 | +210K/81 giờ |
| Exploded Works — Where Your Trash Actually Goes (dài) | 65.727 / 87 giờ | 0,4× trung vị |
| Rewynd3D — Columbia (dài) | 288.946 | +34K; 2 bản mới <2K |
| Zack D. Films — The Chipotle Bowl Ordering Hack | 29.134.701 / 53 giờ | 12,9× trung vị (kênh 30M sub) |

**Vì sao "Camels" thắng / bản lề (INFERRED):**
- **Con số lớn + động vật + lòng tốt** (6.000 con lạc đà khát); thảm hoạ (hạn hán) ngầm hiểu, không cần nêu.
- Câu hỏi "Why He…" giữ được điểm mạnh của S6: **hành động lạ của người thật, kết quả kiểm chứng được.**
- Mildly đăng ~5 Short/ngày và chỉ ~1/5 trúng → **khung đúng, nhưng tỉ lệ trúng phụ thuộc chủ đề**. Các bản về động vật và gia súc trúng nhiều hơn (INFERRED, 3/3 bản thắng có động vật hoặc thiên nhiên).
- Zack D. Films: "hack" đời thường đạt 29M. Đây là kênh khổng lồ nên **không dùng làm benchmark** (luật: so với trung vị ngách). Chỉ ghi nhận.

**Đối thủ mới (B):** không có. 9 kênh X-S1 nhỏ không đo được vòng này.

**Trend:**
- **Giữ hot:** S6 (biến thể "Why He…" + động vật); S3 (ở bản dài).
- **Giữ watching:** S1 (bản dài; 2 bản mới của Rewynd rất yếu).
- **Giữ declining:** S5 (The Building Box bỏ khung, kênh sụp), S9.
- **Không đo được:** S4 (Stumblework không đo) → giữ nguyên.

**Ý tưởng gốc:**
1. **Why He Hung 3,000 Water Bottles in His Orchard Before the Heat Wave** (S6 × con số lớn): *phải tìm kỹ thuật có thật trước khi viết* (ví dụ tưới nhỏ giọt bằng chai).
2. **He Parked His Tractor on the Roof Before the Flood** (S6): giữ; cần trường hợp có thật.
3. **Why Farmers Spray Their Orchards With Water Before a Frost (3D Cross-Section)** (S6 × S3): cơ chế có thật (nước đóng băng toả nhiệt), cắt lớp 3D. Short 45 giây dẫn sang bản dài.

---

## Thay đổi watchlist hôm nay

- **Không thêm kênh mới, không có role `new` cần chuyển.** Không xác minh được ứng viên nào: hết lượt tải trang, API tắt.
- **Ứng viên cần kiểm vòng sau** (ngày tạo + 10 tiêu đề + thumbnail):
  - unsorted guy (MC-L1);
  - disruptive builds (MC-L1);
  - Daniel Krafft (MC-L1/L2).
- **Cập nhật ghi chú 21 kênh:** Voxelizer, CuBerry, TeardownTown, Craft Lab3D, VOXCRASH, 3D Animation Blender, Ender, Robinson, HamsterWorker, Mochi, Yam, Mega Cascade, Mildly Elsewhere, Exploded Works, The Building Box, Covey, Swayle, Nefloq, Tomatikk, KnightMC, aCookieGod.

## Việc cho vòng sau

1. **Mở Blender 5.2 + bật MCP trên PC.** 14 vòng không có API → không dò được kênh mới (luật B) một cách có hệ thống, nhất là Shorts.
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp.
3. Đo lại 18 kênh bị lỡ hôm nay.
4. Chụp lại:
   - Earths, Wood Factory, Sheep→Creeper, Camels, Fire Hose Cows;
   - Covey FULL MOVIE, Fallen Angel, Daniel Krafft, BURGER, Yam "Pushed Off".
5. Owner quyết (vẫn chờ):
   - cho phép làm voxel phá huỷ (S8) bằng Blender cho kênh Lab không;
   - bỏ 3 kênh 2D + Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi 1 kênh nhưng ≥3 video thắng;
   - **mới:** ưu tiên MC-L2 "I Designed a Monster… [FULL MOVIE]" (S12) cho tập dài tiếp theo không.
