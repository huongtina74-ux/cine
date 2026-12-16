# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 16/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (RSS kênh công khai YouTube, 16/12/2026 ~11:49–11:53 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-16/`:
- `channel_summary.csv`: 62/62 kênh watchlist (số Short/video dài, trung vị, tuổi video mới nhất).
- `key_videos.csv`: 134 video (≤15 ngày, hoặc ≤30 ngày và ≥3× trung vị, kèm video theo dõi từ hôm qua) với mức tăng so với vòng 15/12.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 16 liên tiếp).** Blender/MCP tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API. Máy ảo trên PC và container cloud đều không có mạng tới youtube.com.
- **Algrow: không thử** (401 suốt 15 vòng trước).
- **Dự phòng: RSS công khai của 62/62 kênh watchlist** qua built-in browser, parser regex chạy đúng ngay từ đầu.
- **Sự cố của tôi:** lần gọi đầu bị trang chuyển hướng nên tôi tưởng vòng lặp đã chết và chạy lại → **2 vòng lặp chạy chồng, ~111 lượt tải RSS** (vượt mức ≤80 lượt). Tôi đã chặn vòng thứ hai khi đủ 62 kênh. Để không vượt thêm, **hôm nay không chạy trang tìm kiếm** → luật C (từ khoá) và luật B (kênh mới) **không đo được**. Các trend vốn dựa trên tìm kiếm (MC-L1 S2/S9/S10, MC-L2 S8) **không bị tính là "không thấy"**.
- **Khoảng đo:** so với vòng tối 15/12 (~11:50 UTC) → **đúng ~24 giờ** (OBSERVED). Video chỉ có ở vòng sáng 15/12 thì là +X/32 giờ.
- **Giới hạn:** "Trung vị" = trung vị các video cùng định dạng khác trong 15 video mới nhất. Số sub lấy từ watchlist (09/12 hoặc cũ hơn). Chưa xem video nào; mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **MC-S2: hành tinh + voxel thắng lớn nhất ngày.** Voxelizer (932 sub) [1 to 1000 Planets VS Minecraft Steve!](https://www.youtube.com/shorts/6tbb0_A-Gow) **1.154.159 / 26 giờ = 1.238× sub** (+1,14M trong 24 giờ). 3D Animation Blender [Upgrading Earth vs Minecraft Mobs!](https://www.youtube.com/shorts/-pt7bkGIIII) 304K / 49 giờ = 9,5× trung vị.
2. **MC-S1: 2 Short vượt 1M trong < 2 ngày.** Mochi [Which underground house survives?](https://www.youtube.com/shorts/Rhtdbg_EzvQ) **1,13M / 38 giờ = 124× sub**; Yam [Pushed Off The Blocks — Who Hits The Box?](https://www.youtube.com/shorts/n-o0VUGL4rs) **1,13M / 43 giờ**. Mới: Mochi [Who builds the best snowman?](https://www.youtube.com/shorts/8KAj_Lvyjc8) **453K / 14 giờ** → trend mùa đông (S8 mới).
3. **X-S1: Mildly Elsewhere có dạng mới "việc thường ở nơi cực đoan".** [They Changed Drivers on the Ocean Floor](https://www.youtube.com/shorts/mL1Fgdc1EQs) **717K / 14 giờ = 11,6× trung vị**; [Cow Barn During an Ice Storm](https://www.youtube.com/shorts/52hjnKufBbk) 634K (+395K/24 giờ).
4. **MC-L2: Swayle quay lại khung tò mò, Dooy đảo vai.** Swayle [I Can't Believe This Horror Mod Actually Exists...](https://www.youtube.com/watch?v=Ng6qoVYVtKQ) 263K / 15 giờ. Dooy [Horror Minecraft, But Drops Are OP Guns!](https://www.youtube.com/watch?v=ZtCYwMsikVo) 80K = 4,1× trung vị, đang tăng tốc. Fallen Angel vượt 1M.
5. **MC-L1: ngày yên.** Không video mới ≥1M trong watchlist. disruptive builds **đổi tiêu đề bỏ chữ "ULTRA REALISTIC"** sau 1 ngày → S4 hạ declining.

**Trend mới:** MC-L2 S13 (đảo vai), MC-S1 S8 (build contest mùa đông), X-S1 S11 (việc thường ở nơi cực đoan).
**Trend hết hạn:** MC-L1 S6 (Safest Room), MC-L2 S9 (Searching for the missing…), X-S1 S9 (What if you dug…).

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng (OBSERVED, +24 giờ trừ khi ghi khác):**
| Video | 16/12 | Mức tăng | Ghi chú (INFERRED) |
|---|---|---|---|
| aCookieGod — 100 Days in EXPANDING BIOMES | 1.854.706 | +33,5K | đuôi dài |
| aCookieGod — 10,000 Days [FULL MOVIE] | 1.059.638 | +40,1K | đều |
| [Tomatikk — Gas Station in Infinite Corn](https://www.youtube.com/watch?v=FPwJJ3wSxVk) | 683.425 | +32,0K | vẫn tăng ở ngày 12,5 |
| [unsorted guy — Alaska ULTRA REALISTIC](https://www.youtube.com/watch?v=9dHOt0YicFo) | 189.783 | +26K/32 giờ | giảm tốc |
| [KnightMC — WATERFALL](https://www.youtube.com/watch?v=68M_oR_rP7Y) | 147.007 | +4,7K/32 giờ | đã chững (vẫn 31× sub) |
| disruptive builds — 100 Days in a PRIMITIVE WORLD | 119.965 / 48 giờ | +64K/32 giờ | **đổi tiêu đề** (xem dưới) |
| KnightMC — GIANT CRATER | 22.874 / 6,7 ngày | +0,9K/32 giờ | yếu (0,9×) |
| BlakeCraft — Train in Zombie Apocalypse | 20.833 | +2,3K/32 giờ | yếu |

**Video vượt trội (A):** không có bản mới. KnightMC WATERFALL vẫn là outlier gần nhất (5,8× trung vị, 31× sub) nhưng đã ngừng tăng.

**Quan sát mới:** disruptive builds đổi tiêu đề video `oB3TbIkL3tg` từ "I Survived 100 Days of ULTRA REALISTIC Minecraft Hardcore" (15/12) thành "I Survived 100 Days in a **PRIMITIVE WORLD** in Minecraft Hardcore" (OBSERVED). INFERRED: creator đang thử A/B hoặc thấy nhãn "ULTRA REALISTIC" không kéo click. Bài học cho ta: tiêu đề long-form nên nói **thế giới khác ra sao** ("primitive", "frozen", "sinking"), không chỉ nói **đồ hoạ đẹp**.

**Bùng nổ (C):** không đo (không chạy tìm kiếm).
**Đối thủ mới (B):** không đo. Không có kênh `new` cần nâng lên `leader`.

**Trend:**
- **Giữ hot:** S3 (nơi cô lập) — vẫn sống nhờ Infinite Corn, nhưng bản mới (Crater) yếu.
- **Hạ:** S4 ULTRA REALISTIC watching → **declining**.
- **Giữ watching:** S5 (vùng hoang dã thật).
- **Kết thúc:** S6 "Safest Room" → **expired** (3 vòng không thấy).
- **Không đo (dựa vào tìm kiếm):** S2, S9, S10.

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (L4). *Vẫn là đề xuất ưu tiên.*
2. **I Survived 100 Days in a Frozen Mine Where the Ice Rises One Block a Night**: nơi cô lập + đồng hồ đếm ngược + mùa đông (khớp tháng 12).
3. **100 Days Stranded in a Snowplow Convoy Buried by an Endless Blizzard**: "nơi quen + môi trường vô tận" (bản lề Infinite Corn) theo mùa.

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tăng trưởng (OBSERVED, +24 giờ trừ khi ghi khác):**
| Video | 16/12 | Mức tăng | Ghi chú |
|---|---|---|---|
| [Swayle — Fallen Angel Mod](https://www.youtube.com/watch?v=nABINB9lMc0) | **1.069.455** | +55K | **vượt 1M ở ngày 7,6** |
| [Covey — CRAWLING… (FULL MOVIE)](https://www.youtube.com/watch?v=25TzBSO4-88) | 950.906 | +56K | chậm lại (từ ~92K/24 giờ) |
| [Daniel Krafft — Custom Bosses [FULL MOVIE]](https://www.youtube.com/watch?v=vzx4Jr1_qpo) | 435.558 / 72 giờ | +99K/32 giờ | vẫn mạnh |
| Swayle — King Ghidorah | 415.627 | +37K | IP |
| [Swayle — I Can't Believe This Horror Mod Actually Exists...](https://www.youtube.com/watch?v=Ng6qoVYVtKQ) | **262.853 / 15 giờ** | mới | đang tăng nhanh |
| [Dooy — Horror Minecraft, But Drops Are OP Guns!](https://www.youtube.com/watch?v=ZtCYwMsikVo) | 80.274 / 88 giờ | **+38K** | **4,1× trung vị, tăng tốc** |
| Nefloq — Arachnophobia | 160.960 | +15,5K | chậm lại |
| Syllo — Something Wants Me Out of The Desert... | 58.965 / 60 giờ | +12K | yếu (0,3×) |
| Covey — Something Wants You to BABYSIT... | 40.496 / 17 giờ | mới | yếu (0,1×) |

**Video vượt trội (A) — vì sao thắng / bản lề (INFERRED, chưa xem video):**
- **Dooy "Horror Minecraft, But Drops Are OP Guns!"**: kênh 12K sub, video vượt 4× trung vị và còn tăng tốc ở ngày 3,7. Khán giả kinh dị đã quá quen cảnh "bị săn". Đảo vai mang lại cảm giác trả thù + hài, nhưng quái vật vẫn là trung tâm. Tiêu đề dạng "X, But Y" nói luật chơi trong một câu. **Bản lề:** cho thực thể gốc của ta một luật rơi đồ. Ví dụ: "mỗi lần hạ nó, nó để lại một phần cơ thể, và con sau khôn hơn".
- **Swayle "I Can't Believe This Horror Mod Actually Exists..."**: 263K sau 15 giờ ở kênh 1,39M sub. Khung tò mò "mod này có thật sao?" (S10) quay lại ở kênh mạnh nhất. **Bản lề:** với IP gốc, ta có thể kể kiểu "tìm thấy một thế giới không ai nên tạo ra". Đây là câu chuyện trong phim, ta không giả làm mod có thật.

**Tín hiệu:** tập lẻ mới của khung "Something + nơi quen" (Covey BABYSIT, Syllo Desert) đều yếu, trong khi FULL MOVIE của cùng khung vẫn thắng → củng cố **L2** (FULL MOVIE thắng các tập lẻ).

**Bùng nổ (C) / Đối thủ mới (B):** không đo (không chạy tìm kiếm).

**Trend:**
- **Bắt đầu:** **S13 "Horror Minecraft, But [người chơi quá mạnh]" — đảo vai** (watching, 1 kênh).
- **Lên:** S10 (tò mò về mod) watching → **hot**.
- **Hạ:** S2 hot → **watching** (2 tập lẻ mới đều yếu). S3, S6 watching → **declining** (sẽ expired vòng sau nếu vẫn không thấy).
- **Kết thúc:** S9 → **expired**.
- **Giữ:** S12 hot, S11 declining. S8 không đo.

**Ý tưởng gốc:**
1. **I Designed a Monster That Learns From Every Death… Then Let It Hunt Me [FULL MOVIE]** (S12 + L2). *Ưu tiên.*
2. **Every Time I Defeat It, It Drops a Piece of Itself… and Comes Back Smarter**: S13 đảo vai, nhưng luật thuộc về thực thể gốc của ta.
3. **I Found a World That Shouldn't Exist…**: khung tò mò S10, kể như một bí ẩn trong thế giới của ta.

---

## MC-S1 — "Who can…?" Shorts dàn nhân vật gốc

**Tăng trưởng (OBSERVED, +24 giờ trừ khi ghi khác):**
| Video | 16/12 | Mức tăng | × trung vị | × sub |
|---|---|---|---|---|
| [Mochi — Which underground house survives?](https://www.youtube.com/shorts/Rhtdbg_EzvQ) | **1.131.502 / 38 giờ** | **+656K** | 10,3× | **124×** |
| [Yam — Pushed Off The Blocks — Who Hits The Box?](https://www.youtube.com/shorts/n-o0VUGL4rs) | **1.126.309 / 43 giờ** | **+748K** | 25,7× | 8,6× |
| [Mochi — Who builds the best snowman?](https://www.youtube.com/shorts/8KAj_Lvyjc8) | **452.909 / 14 giờ** | mới | 4,1× | 50× |
| HamsterWorker — BURGER BUILD BATTLE | 2.075.564 | +98K | 9,0× | 20× |
| [Yam — 3 Steves vs 1 Tiny Box: Who Fits?](https://www.youtube.com/shorts/M9fndms-PmI) | 105.052 / 19 giờ | mới | 2,4× | 0,8× |
| [Mega Cascade — Giant Alex or Her Own Water Bucket?](https://www.youtube.com/shorts/2npvmXkesSY) | 74.298 / 31 giờ | +52K | 2,1× | 11,7× |
| Mochi — Never hit a Minecraft slime | 8.636 / 49 giờ | +3,5K | 0,0× | — |
| HamsterWorker — DR DOOM / SHREK / FRIES | 47–69K | nhỏ | 0,2–0,3× | — |

**Vì sao thắng / bản lề (INFERRED, chỉ tiêu đề + số liệu):**
- **"Which underground house survives?"** ghép 2 khung đang thắng: **xây dựng có người thắng (L3)** + **"ai sống sót"** (S7). Người xem thấy ngay nhiều căn nhà khác nhau và đoán căn nào trụ được. **Bản lề:** "Which [công trình của dàn nhân vật] survives the [thử thách]?"
- **"Who builds the best snowman?"**: 453K trong 14 giờ. Giữ nguyên khung build contest, chỉ đổi chủ đề sang mùa. Người xem tháng 12 đang nghĩ đến tuyết và Giáng sinh. **Bản lề:** làm tập theo mùa ngay bây giờ; trend này có hạn dùng (ước đoán đến ~01/01).
- **Yam "Pushed Off…/Who Fits?"**: 3 nhân vật giống nhau + một câu hỏi vật lý thấy ngay ở khung đầu, 6–8 giây nên loop. Kênh lại thắng với "hộp". **Bản lề:** giữ cố định câu hỏi "ai vừa / ai rơi"; mỗi bản đổi vật thể.
- **Cảnh báo:** build battle dùng IP (DR DOOM, SHREK, SPIDER-MAN) tiếp tục thua. Đồ ăn thắng một lần (BURGER) rồi bản lặp (FRIES) thua → chủ đề phải mới.

**Đối thủ mới (B):** không đo.

**Trend:**
- **Bắt đầu:** **S8 build contest mùa đông/Giáng sinh** (watching; 2 kênh: Mochi snowman, Gargamel "Christmas With Mom vs With Grandma… Who Wins?" 350K / 33 giờ).
- **Giữ hot:** S1 (L3), S5, S7.
- **Giữ declining:** S6 "Never…".

**Ý tưởng gốc (dàn nhân vật gốc, không Steve):**
1. **Who builds the best snow fort?… then the avalanche hits**: S8 + S7, kết bằng cảnh pháo đài nào trụ được. *Ưu tiên, đăng trước 25/12.*
2. **Which ice house survives the thaw?**: theo khung "Which underground house survives?", mỗi nhân vật một kiểu nhà băng.
3. **Who can wrap the biggest present?**: build contest mùa lễ; cú twist là món quà rơi xuống đè lên bài của người khác (S5 vật lý).

---

## MC-S2 — Satisfying / vật lý Blender với mascot gốc

**Tăng trưởng (OBSERVED, +24 giờ trừ khi ghi khác):**
| Video | 16/12 | Mức tăng | × trung vị | × sub |
|---|---|---|---|---|
| [Voxelizer — 1 to 1000 Planets VS Minecraft Steve!](https://www.youtube.com/shorts/6tbb0_A-Gow) | **1.154.159 / 26 giờ** | **+1.141.699** | 7,9× | **1.238×** |
| Craft Lab3D — Wood Factory | 6.852.467 | +79K | 25× | 34× |
| Craft Lab3D — Goes to JAIL | 4.122.623 | +67K | 15× | 20× |
| [Voxelizer — 1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo) | 2.460.478 | +138K | 16,9× | 2.640× |
| [CuBerry — Tiny to Colossal Blaze VS Earths](https://www.youtube.com/shorts/P9-cfimWfO8) | 434.186 / 73 giờ | **+158K (tăng tốc)** | 2,2× | 15,7× |
| [3D Animation Blender — Upgrading Earth vs Minecraft Mobs!](https://www.youtube.com/shorts/-pt7bkGIIII) | 303.570 / 49 giờ | +103K | **9,5×** | 0,6× |
| TeardownTown — 1 to 10000 Mini Zombies VS Steve | 148.177 / 39 giờ | +91K | 0,7× | 1,9× |
| [Robinson — Can Steve Survive a Monster Truck Tire](https://www.youtube.com/shorts/cXf735THt6s) | 84.771 / 13 giờ | mới | 2,6× | **839×** |
| VOXCRASH — Naming 148 Mobs to Lava Chicken (factory) | 17.805 / 48 giờ | +1K | 0,0× | — |
| Craft Lab3D — Sword Factory | 301.638 / 5,2 ngày | +2,7K/32 giờ | 0,9× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **Hành tinh là chủ đề thắng của ngày.** Ba kênh khác nhau cùng thắng với Trái Đất/hành tinh: Planets 1,15M, Upgrading Earth 9,5×, Blaze vs Earths đang tăng tốc. Cấu trúc chung: **"1 → 1000" hoặc "Tiny → Colossal"** = cường độ tăng dần, người xem chờ "cái nào cuối cùng phá được". Vật thể trên trời có quy mô vô hạn nên luôn còn mức cao hơn để leo tiếp. **Bản lề:** "1 to 1000 [thiên thể] vs Giant [mascot gốc]". Chỉ học công thức leo thang; không dùng Steve hay tên kênh người khác.
- **Voxel vẫn có kênh siêu nhỏ thắng:** Robinson (101 sub) đạt 839× sub sau 13 giờ → trend còn mở cho người mới (INFERRED).
- **Factory chững:** 2 bản factory mới đều ≤1× trung vị, trong khi Wood Factory/JAIL chỉ còn chạy đuôi. L4 dài hạn vẫn đúng (factory là khung), nhưng **chủ đề mới quyết định thắng thua**.
- **Ngoài lề:** Gargamel Land (trong watchlist này) thật ra đăng **Short kể chuyện gia đình**, không phải vật lý. Giữ lại chỉ để theo dõi tín hiệu chéo; đã ghi chú vào watchlist.

**Trend:**
- **Giữ hot:** S5 (Tiny → Colossal / hành tinh), S8 (voxel). *Tín hiệu mạnh nhất cả 5 ngách hôm nay.*
- **Hạ:** S2 factory hot → **watching**.
- **Giữ:** S7 watching (Upgrading Earth thắng nhờ hành tinh, không nhờ thang nâng cấp), S4 watching, S1 và S6 declining.

**Ý tưởng gốc (mascot gốc):**
1. **1 to 1000 Moons VS Giant [mascot]**: S5 × S8. *Ưu tiên; Blender đã có sẵn nền voxel/fracture.*
2. **Which Comet Destroys the Snowman Village?**: hành tinh/thiên thể + mùa đông (S8 của MC-S1).
3. **Tiny to Colossal Snowball VS [mascot] Castle**: tăng dần kích thước + mùa, dễ render bằng rigid body.

---

## X-S1 — Shorts giải thích 3D "How it works / How to build X"

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 16/12 | Mức tăng | × trung vị |
|---|---|---|---|
| Zack D. Films — The Chipotle Bowl Ordering Hack | 31.786.074 | +2,08M | 11,3× |
| Zack D. Films — How The Hollow Mask Illusion Works | 3.201.740 / 17 giờ | mới | 1,1× |
| [Mildly Elsewhere — They Changed Drivers on the Ocean Floor](https://www.youtube.com/shorts/mL1Fgdc1EQs) | **716.692 / 14 giờ** | mới | **11,6×** |
| [Mildly Elsewhere — Cow Barn During an Ice Storm](https://www.youtube.com/shorts/52hjnKufBbk) | 633.904 / 38 giờ | **+395K** | 10,3× |
| [Mildly Elsewhere — How a Whirlpool Powers This Cabin](https://www.youtube.com/shorts/nBPMLE3NC_o) | 206.871 / 21 giờ | mới | 3,4× |
| Mildly Elsewhere — Padlocked Her Pond in a Heat Wave | 204.046 / 33 giờ | +147K | 3,3× |
| [Exploded Works — How WiFi Actually Works (3D Animation)](https://www.youtube.com/watch?v=Lv8aTcYV_MI) (dài) | 813.503 | +27K | 6,6× |
| Exploded Works — How Fuel Is Actually Made From Crude Oil (dài) | 748.603 | +34K | 6,0× |
| Rewynd3D / TALEYE / Fault Lines (tái dựng tai nạn) | 60–4.541 | — | ≤0,6× |

**Vì sao thắng / bản lề (INFERRED):**
- **"They Changed Drivers on the Ocean Floor"**: giống khung S6 nhưng **không cần thảm hoạ**. Một việc đời thường (đổi tài xế, có điện) đặt ở nơi không thể (đáy biển, xoáy nước) → câu hỏi "làm sao?" tự xuất hiện; câu trả lời là mặt cắt 3D, đúng thế mạnh của ta. **Bản lề:** 1 nơi cực đoan + 1 việc bình thường + 1 mặt cắt.
- **Exploded Works (video dài)**: chuỗi "How X Actually Works (3D Animation)" ra mỗi 3–4 ngày; 3/6 video gần nhất đạt 6× trung vị. Đây là bằng chứng cho **kênh dài "3D history & engineering"** mà X-S1 dẫn người xem sang: tiêu đề phẳng + chủ đề ai cũng dùng hằng ngày.
- **Tái dựng tai nạn tiếp tục chết** ở mọi kênh nhỏ (S1 declining).

**Trend:**
- **Bắt đầu:** **S11 "việc kỳ quặc ở nơi cực đoan"** (watching; 1 kênh, ≥3 video thắng trong 1 ngày).
- **Giữ hot:** S3, S6.
- **Kết thúc:** S9 → **expired**. (The Building Box bỏ khung "Becomes", chuyển sang "Your Neighbor…" 4–26K.)
- **Giữ declining:** S1. S4 và S5 không có bằng chứng mới.

**Ý tưởng gốc:**
1. **Why They Drive Trucks Across a Frozen Lake Every Winter**: S11 + mùa đông, mặt cắt lớp băng chịu tải. *Ưu tiên.*
2. **How a Lighthouse Keeper Got Fresh Water in the Middle of the Sea**: S11, nối sang ý tưởng hải đăng của MC-L1 (cùng bộ asset).
3. **He Buried His Car in Snow Before the Blizzard — Here's Why**: khung S6 (hành động lạ trước thảm hoạ) + mặt cắt cách nhiệt.

---

## Việc cần owner quyết

- Không có quyết định bắt buộc. Gợi ý (INFERRED): **ưu tiên tuần này các tập theo mùa đông** cho MC-S1/MC-S2/X-S1 vì trend có hạn dùng ~2 tuần.
- **Vẫn bị chặn:** API chưa chạy được 16 vòng liên tiếp. Muốn có luật B (kênh mới) và luật C (từ khoá) đầy đủ, cần mở Blender 5.2 + MCP trên PC lúc lịch chạy (18:50 VN), hoặc cho phép youtube.com/googleapis.com trong mạng của phiên.
