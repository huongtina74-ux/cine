# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 11/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 11/12/2026 ~18:55–19:20 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-11/`:
- `key_videos.csv`: 85 video quan trọng, view chính xác, so với 10/12.
- `channel_summary.csv`: 59 kênh watchlist + 2 ứng viên (ngày tạo kênh, trung vị Short/dài, ngày đăng gần nhất).

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 13 liên tiếp).** Blender/MCP tắt (`localhost:9876` từ chối, thử 2 lần). Không đọc `.env`, không gọi API.
- **Algrow: KHÔNG dùng được** (`/api/viral-videos` vẫn `401 auth_required`).
- **Dự phòng: 74/80 lượt tải** trang công khai: 61 RSS kênh, 10 trang tìm kiếm ("This week"), 3 trang xem (không đọc được số, bỏ).
- **Tiến bộ:** đọc đủ **59/59 kênh watchlist** (hôm qua 41/57). Nhờ vậy tìm ra Mega Cascade đã sống lại (xem MC-S1).
- **Lưu ý khoảng đo:** vòng trước lúc ~11:50 UTC 10/12, vòng này ~19:00 UTC 11/12 → **khoảng cách ~31 giờ, không phải 24 giờ.** "+X/31 giờ" là OBSERVED; quy về 24 giờ ≈ ×0,77 (ESTIMATED).
- **Giới hạn:**
  - "Trung vị" = trung vị các video **cùng định dạng khác** trong 15 video mới nhất, không phải cả đời kênh.
  - Số sub lấy từ watchlist (09/12 hoặc cũ hơn).
  - Tìm kiếm Shorts trên trang công khai vẫn trả về 0 kết quả → luật C cho Shorts chỉ dựa vào RSS watchlist.
  - Chưa xem video nào. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1: "He [việc ngược đời] + [thảm hoạ]" là khung mạnh nhất cả 5 ngách.** Mildly Elsewhere có **5 Short liên tiếp đều ≥287K**. Bản Cow tăng tốc lên **574K (+318K/31 giờ)**, bản mới [Banana Farm Before a Cyclone](https://www.youtube.com/shorts/eJB9DkWyZ48) **362K / 36 giờ**. Cùng kênh, kiểu "What If You…" chỉ 119–129K.
2. **MC-S1: [Mega Cascade](https://www.youtube.com/@megacascade) sống lại với câu đố vật lý "Call it: 1, 2 or 3".** Kênh 6,33K sub: [Three Snow Golems, Only One Stays Up](https://www.youtube.com/shorts/TSUNnCtrOR8) **381K = 60× sub**, thêm 2 bản luật A ≤5 ngày (144–153K). Khung S5 nay có **3 kênh** (Yam, Love Keys, Mega Cascade).
3. **MC-S2: Voxelizer thắng lần 3 với [1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo)**, **346K / 20 giờ = 371× sub**. Nhưng CuBerry "Which Earth…" **dừng đột ngột** ở 992K (+26K/31 giờ, hôm qua +367K/24 giờ) → mỗi video voxel chỉ sống ~2,5 ngày.
4. **MC-L2: Covey FULL MOVIE vẫn tăng: 564K (+128K/31 giờ) = 8,7× sub ở ngày 5,7.** Mô hình "tập lẻ → ghép FULL MOVIE" đã được xác nhận lần 2.

**Sửa nhận định:** hôm qua cho rằng "Mercury vs Every Size Steve" tăng tốc nhẹ. Hôm nay tăng mạnh hơn nữa: **+189K/31 giờ ở ngày 5,8** (hôm qua +72K/24 giờ). Thang kích thước + hành tinh tiếp tục có đuôi dài nhất ngách MC-S2.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng (OBSERVED, +31 giờ):**
| Video | 11/12 | +31 giờ | Xu hướng (INFERRED) |
|---|---|---|---|
| [EYstreem — as a ROCK](https://www.youtube.com/watch?v=1N0-0PYgr1g) | **1.232.119** | +100K | bền (hôm qua +113K/24 giờ) |
| [JoofyLooby — Biggest Civilization: THE MOVIE](https://www.youtube.com/watch?v=b3WbX_30FMg) | 746.278 | +87K | khoẻ |
| Gazer — ALPHA NIGHT FURY | 989.728 | +61K | giảm (IP, chỉ học công thức) |
| [Mozi — DESERTED ISLAND](https://www.youtube.com/watch?v=CY2mS_XZItQ) | 333.137 | +42K | ổn định |
| aCookieGod — 10,000 Days [FULL MOVIE] | 873.999 | +41K | ổn định |
| Forge Labs — Appalachian | 2.843.286 | +30K | đuôi dài |
| Cryptozoology — COLDEST WORLD | 268.527 | +24K | |
| [Doublesal — DESERTED BEACH](https://www.youtube.com/watch?v=ONyk2vu5P2I) | 108.917 / 2 ngày | +18K | mới |
| KnightMC — WATERFALL | 123.141 | +7K | chậm lại (26× sub) |

**Video vượt trội (A):** không có bản mới. [Tomatikk — Gas Station in Infinite Corn](https://www.youtube.com/watch?v=FPwJJ3wSxVk) 526.682 / 7,8 ngày = 5,7× sub, nhưng chỉ 1,4× trung vị kênh (kênh vốn cao). Đáng học: **"nơi bỏ hoang + môi trường vô tận"** (cánh đồng ngô vô tận) là một biến thể của S3.

**Bùng nổ (C):** ROCK vẫn là video ≥1M duy nhất ≤15 ngày đúng ngách. Nhóm "đảo/biển/bãi biển" (Mozi, Doublesal, SubCraft VN "Wooden Barrel at the Bottom of the Ocean" 91K, 37 phút) cùng tăng → S3 tiếp tục.

**Kênh watchlist:**
- Day Zero và SirCloaked không đăng bài 22–27 ngày.
- BlakeCraft "100 Days on a Train in a Zombie Apocalypse" 10K / 2,3 ngày (0,4× trung vị) → "zombie + phương tiện" yếu.

**Đối thủ mới (B):** không có. EYstreem là kênh variety lớn (tạo 2012, đa số video 0,7–2,8M) → **không thêm** vào watchlist (không phải kênh chuyên ngách).

**Trend:**
- **Giữ hot:** S2, S3, S10.
- **Giữ:** S5 watching; S6 declining; S9 watching (aCookieGod "Every Swing Hits EVERYTHING" 744K, chỉ 0,9× trung vị).
- **Không thấy lại:** S4 (vòng 1), S8 (vòng 2).

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (S3 × leo thang). *Giữ đề xuất ưu tiên.*
2. **I Survived 100 Days in an Endless Flooded Cornfield** (S3 × "vô tận" kiểu Tomatikk): mỗi 10 ngày nước dâng 1 block; đếm ngược bằng địa hình.
3. **I Built the Last Civilization Inside a Hollow Mountain [FULL MOVIE]** (S10). Giữ.

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tăng trưởng (OBSERVED, +31 giờ):**
| Video | 11/12 | +31 giờ |
|---|---|---|
| [Swayle — Fallen Angel](https://www.youtube.com/watch?v=nABINB9lMc0) | **603.387 / 63 giờ** | +155K (giảm tốc) |
| [Covey — CRAWLING Through Your Hallways (FULL MOVIE)](https://www.youtube.com/watch?v=25TzBSO4-88) | **564.042** | **+128K** |
| Swayle — Why Is Nobody Talking… | 1.263.510 | +26K |
| al1 — "It's Smarter Than Us" | 437.364 | +26K |
| LookOut2DD — Good Boy | 796.564 | +25K (đã dừng) |
| Covey — …Your Library | 604.624 | +20K |

**Video vượt trội / bùng nổ (A + C):**
- [Vivilly — 'THE GOD' NEW Boss](https://www.youtube.com/watch?v=tcEz0bBBpRc) **998.425 / ~7 ngày** (2× trung vị video dài của kênh). Kênh mod-showcase variety → chỉ ghi nhận, **không thêm watchlist** (chưa kiểm thumbnail; nội dung là mod của người khác).
- [EYstreem — I Found Something Hiding In The Ice…](https://www.youtube.com/watch?v=q_EPfK_PyBc) **229.919 / ~10 giờ** (khung "thử truyền thuyết đáng sợ").
- zerskii "This New Realistic Horror Mod Is TERRIFYING…" 60K / 15 giờ.
- Novorions (528 sub) "Parallel Stalker 5.5.7 Remake UPDATE" 127K = 240× sub: showcase mod bên thứ ba → chỉ học "video bản cập nhật mod nổ ở kênh tí hon", không làm theo.

**Vì sao Covey thắng / bản lề (INFERRED, chưa xem video):** FULL MOVIE ghép từ 2 tập "CRAWLING" đã thắng, nên người xem mới có thể xem trọn một lần → bản ghép tăng nhanh hơn tập lẻ ngay cả ở ngày 5–6. **Bản lề:** chỉ ghép FULL MOVIE từ arc đã chứng minh được (≥2 tập vượt trung vị), đăng ~1 tuần sau tập cuối.

**Phobia (S11) — cửa sổ đã đóng với kênh vào muộn:**
- Vivilly "Arachnophobia Mod" đăng 01/12 đạt 1,04M.
- Các bản sau 05–11/12: Chiefxd 156K, SuuperbroMC "THRAGGPHOBIA" 229K, Nefloq **33K / 27 giờ (0,5× trung vị)**.

**Đối thủ mới (B):** không có kênh ≤30 ngày đạt chuẩn.

**Trend:**
- **Giữ hot:** S2 "Something + nơi quen thuộc", S8 thực thể toàn năng.
- **Sống lại:** S6 "thử truyền thuyết đáng sợ" expired → **watching** (EYstreem 230K / 10 giờ; mới 1 kênh).
- **Giữ:** S11 declining; S3, S5, S10 watching. S9 (vòng 1) và S12 (vòng 2) không thấy lại.

**Ý tưởng gốc:**
1. **Something Is Knocking From Inside Your Walls…** → tập 2 → FULL MOVIE. *Giữ đề xuất ưu tiên.*
2. **We Tested the Lighthouse Keeper's Rules… One of Them Was Real**: biến S6 thành truyền thuyết **của vũ trụ ta** (luật của người gác đèn), không dùng myth Minecraft có sẵn.
3. *Something Is Borrowing Your Furniture…* (giữ).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

| Video | 11/12 | +31 giờ | Ghi chú |
|---|---|---|---|
| [HamsterWorker — BURGER BUILD BATTLE](https://www.youtube.com/shorts/9KG0Qva18_0) | **1.345.833** | **+153K** | vẫn mạnh ở ngày 6,7 |
| [Mega Cascade — Three Snow Golems, Only One Stays Up](https://www.youtube.com/shorts/TSUNnCtrOR8) | **381.035 / 5,3 ngày** | — | **60× sub, 11× trung vị** |
| [Mega Cascade — Enderman or Its Melon?](https://www.youtube.com/shorts/LH4l7ox55KU) | 153.479 / 43 giờ | — | luật A ≤5 ngày |
| [Mega Cascade — Which Panda Lands in One Piece?](https://www.youtube.com/shorts/lu2MTZvAcOY) | 143.973 / 79 giờ | — | luật A ≤5 ngày |
| [Mochi — Who can build the best roller coaster?](https://www.youtube.com/shorts/oWX_iMA_bWw) | 168.023 / 38 giờ | +69K | 18× sub |
| Yam — Which Steve Fits In The Yellow Box? | 361.855 | +23K | chậm lại |
| Yam — Who Survives The Bridge? | 342.289 | +28K | |
| Mochi — Giant Netherite Pickaxe vs Diamond | 218.500 | +7K | dừng |

**Vì sao Mega Cascade thắng / bản lề (INFERRED):**
- Tiêu đề **ra đề và đòi người xem chọn đáp án** ("Call it: 1, 2 or 3", "Which… lands in one piece?") → người xem bình luận trước khi xem hết.
- Đáp án phụ thuộc **vật liệu** (mật ong / slime / thảm), hiển thị bằng mắt trong vài giây.
- Kênh này cuối tháng 11 đổi sang chủ đề khác chỉ được ~1,8K; quay lại câu đố vật lý thì thắng ngay → **khung quyết định, không phải kênh.**
- **Bản lề cho ta:** 3 nhân vật gốc + 3 vật liệu tiếp đất, đánh số 1/2/3, tiêu đề kết bằng "Call it: 1, 2 or 3".

**Đối thủ mới (B):** không có.

**Trend:**
- **Giữ hot:** S1, S5 (nay 3 kênh).
- **Giữ watching:** S6, S7.

**Ý tưởng gốc:**
1. **Three Lantern Keepers Jump. Honey, Hay or Moss: Who Lands Safe? Call It: 1, 2 or 3** (S5): 8 giây, đáp án ở 2 giây cuối. *Đề xuất ưu tiên.*
2. **Which of Us Fits Through the Lighthouse Door?** (S5): giữ.
3. **Who can build the fastest minecart ride?** (S1): tàu chạy thật ở 5 giây cuối.

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

| Video | 11/12 | +31 giờ | Ghi chú |
|---|---|---|---|
| [Voxelizer — 1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo) | **345.550 / 20 giờ** | mới | **371× sub, luật A** |
| [3D Animation Blender — Mercury vs Every Size Steve](https://www.youtube.com/shorts/kOU9lxVebfE) | **666.658** | **+189K** | tăng tốc ở ngày 5,8 |
| Craft Lab3D — Wood Factory | 5.415.870 | +200K | |
| Craft Lab3D — JAIL | 3.420.621 | +111K | giảm (hôm qua +211K/24 giờ) |
| VOXCRASH — Creeper → Cat | 1.937.092 | +100K | vẫn nở lại |
| CuBerry — Tiny to Colossal Steve VS Mob Heads | 263.159 / 40 giờ | +91K | |
| VOXCRASH — Nitwit vs Every Job Block | 934.821 | +54K | giảm mạnh |
| CuBerry — Which Earth Will Destroy All Zombies? | 992.093 | **+26K** | **dừng đột ngột** |
| Voxelizer — Golden Apples | 702.143 | +5K | đã chết |
| VOXCRASH — 10,868 Sheep → Creeper | 202.816 / 24 giờ | mới | 0,8× trung vị |
| Robinson — Steve vs Giant Snowball | 30.993 / 18 giờ | mới | sàn giữ nguyên |

**Vì sao "1 to 1000 Earths" thắng / bản lề (INFERRED):**
- Ghép hai khung đã thắng: **hành tinh** (S5) + **đếm 1 → 1.000** (S8).
- Nạn nhân vẫn là nhân vật quen; "Emeralds VS Giant Villager" chỉ 67K.
- **Bản lề:** đếm tăng dần + vật thể vũ trụ + mascot đã quen mặt. Ta cần **mascot gốc được giới thiệu trước** (3–5 Short "giới thiệu nhân vật") rồi mới dùng khung đếm.

**Vòng đời (OBSERVED):** video voxel đỉnh ở ngày 1–2, chết ở ~ngày 2,5 (Golden Apples, Which Earth). Factory loop và thang kích thước thì nở lại nhiều đợt (Creeper→Cat, Mercury, JAIL). → **Lịch đăng (INFERRED):** voxel phải ra 2–3 bản/tuần; factory và thang kích thước ra ít hơn nhưng giữ view lâu.

**Đối thủ mới (B):** không có. **Robinson Animations: `new` → `leader`** theo quy tắc (13 ngày tuổi, vẫn chưa có video ≥1M).

**Trend:**
- **Giữ hot:** S2, S5, S8.
- **Giữ watching:** S4 (Squishy 3D "Minecraft vs Real Life" 24–44K = 35–64× sub).
- **Giữ declining:** S1, S6. S7 không thấy lại (vòng 1).

**Ý tưởng gốc:**
1. **1 to 1,000 Moons VS Giant [mascot]** (S8 × S5, voxel trong Blender): *đề xuất ưu tiên nếu owner duyệt voxel*. Cần mascot đã ra mắt trước.
2. **[Mascot] vs Every Lighthouse Machine | Factory | Satisfying Loop** (S2): bền hơn voxel.
3. **Mercury-style: "Lighthouse vs Every Size [mascot]" (Tiny → Colossal)** (S5).

---

## X-S1 — Giải thích 3D "How it works / How to build X"

| Video | 11/12 | +31 giờ | Ghi chú |
|---|---|---|---|
| [Mildly — Phone Number on Every Cow in a Hurricane](https://www.youtube.com/shorts/Wdak3qXjY5A) | **574.060** | **+318K** | tăng tốc |
| [Mildly — Cut Every Leaf Off His Banana Farm Before a Cyclone](https://www.youtube.com/shorts/eJB9DkWyZ48) | **362.340 / 36 giờ** | mới | luật A, 4,2× trung vị |
| Mildly — Plugged His Drain in a Flood | 708.460 | +144K | |
| Mildly — Sank Fire Ant Rafts With Dish Soap | 287.569 | +84K | |
| Mildly — What If You Drilled a Hole in a Frozen Lake? | 119.275 / 46 giờ | +35K | yếu |
| Zack D. Films — Tiny Portraits | 6.282.573 | +2,2M | |
| Zack D. Films — How A Man In The Middle Attack Works | 2.192.764 / 13 giờ | mới | |
| Exploded Works — Crude Oil / WiFi (bản dài 30 phút) | 491.642 / 682.644 | +37K / +23K | |

**Vì sao "He…" thắng / bản lề (INFERRED):**
- Tiêu đề kể **một hành động nghe vô lý của một người thật** ngay trước thảm hoạ. Người xem phải xem để biết vì sao nó đúng (bỏ lá → cây chuối không bị gió quật đổ; số điện thoại trên bò → tìm lại bò sau bão).
- "What If You…" là giả định nên không có nhân vật hay rủi ro → thua 3–5×.
- **Bản lề:** **mẹo thật, rẻ, nhìn thấy được + thảm hoạ đã gọi tên**; cắt lớp 3D giải thích cơ chế ở nửa sau.

**Bản dài (cho kênh "3D history & engineering"):** Rewynd3D [Columbia: The Last 40 Seconds](https://www.youtube.com/watch?v=C3l81zugmV0) **255K = 42× trung vị**; TALEYE "What You'd Have Felt on This Plane During the LA Earthquake" 96K = 437× trung vị. Short cùng chủ đề chỉ 4–10K → tái dựng thảm hoạ 3D hiệu quả ở **bản dài**, không phải Shorts.

**Đối thủ mới (B):** không có.

**Trend:**
- **Giữ hot:** S3, S6.
- **Sống lại:** S1 tái dựng 3D sự kiện → **watching** (chỉ ở bản dài).
- **Kết thúc:** S8 "In This Town" và S10 → **expired** (3 vòng không thấy).
- **Giữ declining:** S4, S5 (The Building Box không đăng 8,6 ngày), S9.

**Ý tưởng gốc:**
1. **He Parked His Tractor on the Roof Before the Flood** (S6): *giữ ưu tiên; phải tìm trường hợp có thật trước khi viết.*
2. **He Tied Every Tree to the Next One Before the Hurricane** (S6, "rừng chắn gió"): kiểm chứng tư liệu trước.
3. **How Tap Water Actually Reaches the 50th Floor (3D Cross-Section)** (S3): Short 45 giây dẫn sang bản dài.

---

## Thay đổi watchlist hôm nay

- **Chuyển role:** Robinson Animations `new` → `leader`.
- **Không thêm kênh mới.** Đã kiểm Vivilly và EYstreem: cả hai là kênh Minecraft variety lớn (tạo 2021 và 2012), không chuyên ngách → không thêm.
- **Cập nhật ghi chú 11 kênh:** Mega Cascade (sống lại), Mildly Elsewhere, Voxelizer, CuBerry, 3D Animation Blender, Covey, Swayle, HamsterWorker, Mochi, KnightMC, Robinson.

## Việc cho vòng sau

1. **Mở Blender 5.2 + bật MCP trên PC.** 13 vòng không có API → luật B vẫn không dò được có hệ thống, nhất là Shorts.
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp.
3. Chạy vòng sau gần ~19:00 UTC để có đúng 24 giờ (hôm nay 31 giờ).
4. Chụp lại: Banana Farm, Cow, Snow Golems, Panda, 1 to 1000 Earths, Mercury, Covey FULL MOVIE, Fallen Angel, EYstreem Ice.
5. Owner quyết (vẫn chờ):
   - cho phép làm voxel phá huỷ (S8) bằng Blender cho kênh Lab không;
   - bỏ 3 kênh 2D + Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi 1 kênh nhưng ≥3 video thắng.
