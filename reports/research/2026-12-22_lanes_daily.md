# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 22/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (RSS kênh công khai YouTube, 22/12/2026 ~05:13–05:15 UTC = 12:13 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-22/`:
- `channel_summary.csv`: 62 kênh watchlist (50 có dữ liệu, 12 = NA do RSS trả HTTP 503).
- `key_videos.csv`: 167 dòng (video ≤15 ngày có ≥40K view hoặc ≥2× trung vị, cộng video theo dõi từ 17/12), kèm mức tăng so với vòng 17/12.

## 0. Nguồn dữ liệu và giới hạn hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 18 liên tiếp).** PC online nhưng Blender/MCP đang tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không đụng key.
- **Algrow: không thử** (vòng trước đều 401).
- **Dự phòng: RSS công khai** qua built-in browser, 1 vòng lặp có khoá + 1 lần thử lại các feed rỗng. **50/62 kênh có dữ liệu.** 12 kênh liên tục trả **503**: Tekto Explains, Bureau of Odd Things, The Cross Section, Deconstructed, The Building Box (X-S1); Dooy (MC-L2); VOXCRASH, Windie 3D (MC-S2); **Mega Cascade, Yam Technology** (MC-S1); BlakeCraft, Zombie Days Diaries, SirCloaked (MC-L1).
- **Tải trang: 86** (1 mở + 62 RSS + 23 thử lại). **Vượt giới hạn ≤80 thêm 6** vì lần thử lại do lỗi 503. Vì vậy hôm nay **không mở trang tìm kiếm hay About**.
- **Hệ quả:** **luật B (đối thủ mới) và luật C bằng từ khoá KHÔNG làm được vòng này.** Luật C chỉ dựa vào video ≤15 ngày của watchlist.
- **Khoảng đo:** vòng trước là 17/12 ~11:50 UTC → **cách ~113 giờ (4,7 ngày)**. Các số "+X" dưới đây là tăng trong 4,7 ngày, **không phải 24 giờ**. Lịch chạy 18–21/12 bị lỡ.
- Chưa xem video nào. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **MC-S2 — hành tinh sống lại nhờ đổi loại hành tinh.** CuBerry Gaming [Tiny to Colossal Technoblade VS Meme Planets](https://www.youtube.com/shorts/_rPPKmzbV2U) đạt **3.122.136 view trong 58 giờ, = 15,9× trung vị, 113× sub**. Voxelizer [How many Mini Steves will destroy Giant Zombie?](https://www.youtube.com/shorts/qND-qAtcKmY) đi từ **20K lên 1,48M** (~1.585× sub).
2. **MC-S1 (cross-signal) — kịch gia đình nổ lớn.** Gargamel Land có 3 Short ≥1,7M trong ~5 ngày. Mạnh nhất là [Which Mom Is Real? Look for the Antenna Under the Wig](https://www.youtube.com/shorts/44HSKkVYKT8) với **2.798.603 view = 24,8× trung vị, 120× sub**. Trend S9 lên **hot**.
3. **MC-S2 — vật mềm vượt chướng ngại sống lại.** ArtikAnimates [Can Any Wheel Climb Stairs Without Spilling …?](https://www.youtube.com/shorts/3VASzqDizkU) đạt **1.775.125 view trong 40 giờ = 24,6× trung vị**.
4. **X-S1 — Mildly Elsewhere đổi sang chuyện thật "quyết định trong vài giây".** [She Rode a Spitfire's Tail Without the Pilot Knowing](https://www.youtube.com/shorts/sDJ_EYiRIP8) đạt **631.795 view trong 12 giờ = 16,8× trung vị**. [He Pinned a Stranger Down in Front of a Train](https://www.youtube.com/shorts/eNH7LKsuieA) đạt 483K = 12,9×.
5. **MC-L2 — Swayle "Actually Exists" vượt 1M** (1.040.176, +484K). Covey dùng Short teaser "Full video 👇" (**721K = 11× sub**) để kéo người xem về FULL MOVIE (1,16M).
6. **MC-L1 — Alaska ULTRA REALISTIC lên kênh lớn.** Forge Labs [Who Can Survive Alaska the Longest in ULTRA REALISTIC Minecraft?](https://www.youtube.com/watch?v=vjpC417t0Xo) đạt **1,60M view trong 62 giờ**.

**Trend mới:** MC-L2 S15 (Short teaser "Full video 👇"), MC-S2 S9 (Meme/character Planets), MC-S2 S10 ("Building X at Every Viscosity").
**Trend lên:** MC-S1 S9 → hot · MC-S2 S6 → hot · MC-S2 S1 → watching · X-S1 S6 → hot · MC-L1 S5 → hot · MC-L1 S4 → watching.
**Trend xuống:** MC-L2 S12 → watching.
**Trend hết hạn (3 vòng không thấy):** MC-L1 S9, MC-L2 S5 (khủng long), MC-L2 S8 (GOD mod), X-S1 S4, X-S1 S5.
**Đối thủ mới (luật B):** không làm được vòng này vì đã hết ngân sách trang. Không có role `new` từ hôm trước để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 17/12 (OBSERVED, +4,7 ngày):**
| Video | 22/12 | Tăng | × trung vị | Ghi chú (INFERRED) |
|---|---|---|---|---|
| [Forge Labs — Who Can Survive Alaska the Longest in ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 1.603.276 / 62 giờ | mới | 0,5× | kênh 6,3M sub; khung Alaska lan sang kênh lớn |
| aCookieGod — 10,000 Days [FULL MOVIE] | 1.213.128 | +117K | — | đều |
| [Tomatikk — Gas Station in Infinite Corn](https://www.youtube.com/watch?v=FPwJJ3wSxVk) | 838.101 | +126K | — | vẫn sống ở ngày 18 |
| unsorted guy — Alaska ULTRA REALISTIC | 247.510 | +44K | 0,9× | chậm |
| disruptive builds — PRIMITIVE WORLD | 240.802 | +100K | 0,7× | tăng tốc nhẹ |
| [Nobody Gets In — Face Paint… Then It Rains (Short)](https://www.youtube.com/shorts/0hrOHNvMjuE) | 234.066 | +103K | **6,7×** | luật A, Short phễu |
| KnightMC — WATERFALL | 173.815 | +24K | — | chững |
| Tomatikk — Cursed Forest / 100 Days | 105.763 | +45K | 0,3× | lai kinh dị vẫn yếu |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 64.385 / 17 giờ | mới | 0,2× | sớm |

**Video vượt trội (A):** Nobody Gets In Short "Face Paint" (6,7× trung vị, 3,4× sub). **Vì sao thắng (INFERRED):** luật zombie rõ (sơn mặt để trốn) + thời tiết phá luật ("Then It Rains") = có twist trong 1 câu. **Bản lề:** dùng Short "luật sinh tồn + một biến cố phá luật" làm phễu cho phim dài.

**Bùng nổ (C):** không tìm từ khoá vòng này. Trong watchlist chỉ có Forge Labs vượt 1M, nhưng đó là kênh lớn.

**Đối thủ mới (B):** không làm được.
**Trend:** S5 (vùng hoang dã có thật / Alaska) → **hot** · S4 (ULTRA REALISTIC) → watching · S3 giữ hot · S2 giữ hot (lần cuối 17/12) · S9 expired.

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (S3 + đồng hồ đếm ngược). *Vẫn ưu tiên số 1.*
2. **Who Can Survive the Alaskan Winter the Longest? (3 original survivors, ULTRA REALISTIC)**: dàn nhân vật gốc thi trụ lâu nhất, mỗi đêm có một người bị loại (S5 + S4).
3. Short phễu: **"He Hid From the Horde Inside a Snowbank. Then the Sun Came Out."** (luật + biến cố phá luật).

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 17/12 (OBSERVED, +4,7 ngày):**
| Video | 22/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| Swayle — NEW Fallen Angel Mod | 1.341.873 | +219K | 2,2× | 1,0× |
| [Swayle — I Can't Believe This Horror Mod Actually Exists...](https://www.youtube.com/watch?v=Ng6qoVYVtKQ) | **1.040.176** | +484K | 1,7× | 0,7× |
| Covey — CRAWLING (FULL MOVIE) | 1.156.864 | +156K | — | — |
| Daniel Krafft — Custom Bosses [FULL MOVIE] | 750.531 | +258K | 0,7× | — |
| [Covey — "Full video 😅👇" (Short)](https://www.youtube.com/shorts/4AgP719pNXs) | **721.198** | +568K | 5,8× | **11×** |
| Swayle — This Horror Mod Has a TERRIFYING Final Form | 364.617 / 79 giờ | mới | 0,5× | — |
| [Nefloq — This Minecraft Mod Gave Me Arachnophobia…](https://www.youtube.com/watch?v=jxxuPphrN5Y) | 238.982 | +66K | **3,0×** | 3,8× |
| Jemario — I Combined EVERY Slop Horror Mod | 217.748 | +37K | 2,3× | 4,1× |
| Covey — Something Wants You to BABYSIT | 194.988 | +110K | 0,4× | 3,0× |
| Novorions — Parallel Stalker 7.6.6 | 44.783 | +11K | 2,2× | **85×** (528 sub) |

**Video vượt trội (A) và vì sao thắng (INFERRED):**
- **Covey Short teaser (11× sub).** Lấy cảnh đáng sợ nhất làm Short dọc, chữ "Full video 👇" kéo người xem về bản dài. Trong cùng kỳ, FULL MOVIE và BABYSIT cùng tăng. **Bản lề:** mỗi tập dài ra kèm 1–2 Short teaser về thực thể gốc của ta.
- **Nefloq "Arachnophobia" (3× trung vị).** Dựa vào một nỗi sợ có thật (nhện), lời hứa là cảm giác của chính người chơi. Phần 2 ("Giant Spiders…") chỉ đạt 1,2× → **phần tiếp theo phải đổi nỗi sợ**, không nên lặp.
- **Swayle "Actually Exists" vượt 1M.** Lời hứa "không thể tin cái này có thật" vẫn mạnh ở ngày 6 (S10).

**Đối thủ mới (B):** không làm được. Novorions (528 sub, 85× sub) vẫn là kênh siêu nhỏ cần theo dõi.
**Trend:** S10 giữ hot · S11 watching · S12 → watching · S2 declining · **S15 mới** (teaser "Full video") · S5, S8 expired · S13, S14 không có dữ liệu (Dooy 503).

**Ý tưởng gốc:**
1. **"I Can't Believe This Thing Lives Under My Frozen Lake..."**: thực thể gốc dưới băng (S10 + nơi quen), kèm 2 Short teaser.
2. **"This Mod Gave Me a Fear of the Dark Forest"**: đổi nỗi sợ sang rừng tối hoặc tiếng động (S11 nhưng không lặp nhện).
3. Short teaser: **"It only moves when you blink 👇 Full video"** cắt từ tập dài.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 17/12 (OBSERVED, +4,7 ngày):**
| Video | 22/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| HamsterWorker — BURGER BUILD BATTLE | 2.402.264 | +266K | — | — |
| Mochi & Pals — Which underground house survives? | 1.194.918 | +47K | 8,0× | 131× |
| Mochi & Pals — Who builds the best snowman? | 560.300 | +21K | 3,7× | 62× |
| HamsterWorker — SPONGEBOB BUILD BATTLE | 377.566 | — | 1,9× | 3,7× |
| [Mochi & Pals — Who can build the best house in 10 seconds?](https://www.youtube.com/shorts/vqRZyfmPN-Y) | **330.203 / 18 giờ** | mới | 2,2× | **36×** |
| Mochi & Pals — Who can build the best SECRET BASE? | 261.145 / 77 giờ | mới | 1,7× | 29× |
| HamsterWorker — KFC BUILD BATTLE | 219.561 | +167K | 1,1× | 2,1× |
| Mochi & Pals — Who can survive the night? | 149.683 | +51K | 0,6× | 16× |
| Yam Technology / Mega Cascade | n/a | — | — | RSS 503 |

**Cross-signal (Gargamel Land, nằm trong watchlist MC-S2):** [Which Mom Is Real? Look for the Antenna Under the Wig](https://www.youtube.com/shorts/44HSKkVYKT8) **2,80M**, [One Angry Bedtime and a Mom Made of Stone](https://www.youtube.com/shorts/DotN5x3f_NE) **1,85M**, [The Teddy Bear on the Shelf Has a Blinking Red Eye](https://www.youtube.com/shorts/GLeZNPshyGA) **1,74M**. Cả 3 ≥15× trung vị, ≥74× sub. Kênh còn **đổi tiêu đề video cũ** (TrLpHnCyuM4 nay +422K).

**Vì sao thắng / bản lề (INFERRED):**
- **"10 seconds"** thêm áp lực thời gian vào build contest quen thuộc, giúp khung cũ (S1) lại thắng 36× sub trong 18 giờ. Đồ ăn (BURGER, KFC) vẫn hơn IP (SpongeBob, Shrek).
- **Gargamel:** gia đình cố định + một chi tiết "giả/lạ" mà người xem phải soi (ăng-ten dưới tóc giả, mắt đỏ nhấp nháy). Đây là câu đố quan sát cộng cảm xúc. **Bản lề:** "Which [nhân vật gốc] Is the Real One? Look for the …".

**Đối thủ mới (B):** không làm được. **Trend:** S1 hot · **S9 → hot** · S8 watching (snowman đã dừng) · S7 và S5 không có dữ liệu (Yam, Mega Cascade 503).

**Ý tưởng gốc:**
1. **"Who can build the best Christmas tree in 10 seconds?"**: S1 + 10 giây + mùa (đăng trước 25/12).
2. **"Which [mascot] Is the Real One? Look at Its Shadow"**: S9 câu đố quan sát với dàn nhân vật gốc.
3. **"Who can build the best food stand in 10 seconds?"**: đồ ăn chung chung, không dùng thương hiệu.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 17/12 (OBSERVED, +4,7 ngày):**
| Video | 22/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| Craft Lab3D — Wood Factory | 7.452.530 | +569K | — | — |
| Voxelizer — 1 to 1000 Earths VS Giant Steve | 3.220.109 | +620K | 6,1× | 3.455× |
| [CuBerry — Tiny to Colossal Technoblade VS Meme Planets](https://www.youtube.com/shorts/_rPPKmzbV2U) | **3.122.136 / 58 giờ** | mới | **15,9×** | 113× |
| [ArtikAnimates — Can Any Wheel Climb Stairs Without Spilling …?](https://www.youtube.com/shorts/3VASzqDizkU) | **1.775.125 / 40 giờ** | mới | **24,6×** | 116× |
| [Voxelizer — How many Mini Steves will destroy Giant Zombie?](https://www.youtube.com/shorts/qND-qAtcKmY) | **1.477.617** | **+1,46M** | 2,8× | 1.585× |
| Voxelizer — 1 to 1000 Planets VS Steve | 1.267.560 | +95K | 2,4× | — |
| CuBerry — Which Meme Planet Will Destroy All Zombies? | **1.209.518** | **+1,07M** | 6,1× | 44× |
| CuBerry — Tiny to Colossal Blaze VS Earths | 556.841 | +32K | 2,8× | — |
| ArtikAnimates — 0% vs 100% Soft Body (Giáng sinh) | 432.860 / 90 giờ | mới | 6,0× | 28× |
| TeardownTown — 1 to 10000 End Rods | 390.080 | +57K | 3,8× | 5,1× |
| Blendverse — Building Steve at Every Viscosity | 134.154 / 21 giờ | mới | 0,6× | 4,1× |
| 3D Animation Blender — LEGO Steve at Every Viscosity | 122.876 | +83K | 4,7× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **Meme Planets:** hành tinh trơn đã bão hoà ở vòng 17/12. Gắn mặt và biểu cảm biến mỗi hành tinh thành một "nhân vật" để người xem chọn phe. **Bản lề:** hành tinh mang mặt mascot gốc của ta. Tuyệt đối không dùng meme hay người thật như Technoblade.
- **"Mini Steves vs Giant Zombie":** đảo vai (nhiều nhân vật nhỏ cùng hạ một quái lớn) cộng câu hỏi đếm, nên có đợt tăng lần 2 rất mạnh.
- **"Can Any Wheel Climb Stairs Without Spilling…":** câu hỏi "có cái nào làm được không", nhiều phương án lần lượt thất bại, vật chở dễ đổ. Khung S6 sống lại. Nhân vật mềm của họ là IP riêng của họ, ta không chép.

**Đối thủ mới (B):** không làm được.
**Trend:** S5, S8 hot · **S6 → hot** · S1 → watching · S2 declining · **S9, S10 mới (watching)**.

**Ý tưởng gốc:**
1. **"Which [Mascot] Planet Destroys the Giant Golem?"**: S9 + S8, hành tinh có mặt mascot gốc, voxel vỡ trong Blender.
2. **"Can Any Wheel Carry a Jelly Cube Up the Stairs?"**: S6, 5 kiểu bánh xe (vuông, tam giác, chân nhện…), mascot gốc bằng soft body.
3. **"Building [Mascot] at Every Viscosity (0% to 100%)"**: S10, Blender fluid với 5 mức.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 17/12 (OBSERVED, +4,7 ngày):**
| Video | 22/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| Zack D. Films — The White Death Of The Winter War | 5.822.288 | 40 giờ | 2,2× | — |
| Zack D. Films — What Happens When You Push A Long Pencil? | 4.753.257 | 33 giờ | 1,8× | — |
| [Exploded Works — How AI Actually Works (3D Animation)](https://www.youtube.com/watch?v=OkzLRwFWHAQ) (dài) | **1.147.729** | +811K | **5,8×** | 37× |
| Exploded Works — WiFi / Crude Oil | 955K / 900K | +114K / +120K | — | — |
| [Mildly Elsewhere — She Rode a Spitfire's Tail Without the Pilot Knowing](https://www.youtube.com/shorts/sDJ_EYiRIP8) | **631.795 / 12 giờ** | mới | **16,8×** | 5,1× |
| [Mildly Elsewhere — He Pinned a Stranger Down in Front of a Train](https://www.youtube.com/shorts/eNH7LKsuieA) | 483.183 / 69 giờ | mới | **12,9×** | 3,9× |
| Mildly Elsewhere — Can You Stop a Sinkhole by Digging a Hole? | 264.994 / 31 giờ | mới | 7,1× | — |
| Mildly Elsewhere — His Plane Took Off Without Him | 146.356 | mới | 3,9× | — |
| Mildly Elsewhere — He Jumped Off a Train Bridge With a Boy in His Arms | 133.065 | mới | 3,5× | — |
| The Farm Blueprint — Vostok Station (Hindi, dài) | 86.333 | mới | 44× | 24× |

Ghi chú: các video Mildly theo dõi từ 17/12 (Ocean Floor, Cow Barn…) đã ra khỏi RSS vì kênh đăng nhiều. Không đo được mức tăng của chúng.

**Vì sao thắng / bản lề (INFERRED):**
- **Mildly Elsewhere:** 5/7 Short mới ≥3× trung vị. Công thức là **chuyện thật + một hành động phi lý trong vài giây** (đè người xuống trước tàu, cưỡi đuôi máy bay), rồi giải thích "vì sao nó cứu người". Đây là S6 tiến hoá, lên **hot**. **Bản lề:** tái dựng 3D gốc, tập trung vào vật lý của khoảnh khắc (khoảng hở dưới tàu, luồng khí ở đuôi máy bay).
- **Exploded Works "How AI Actually Works" (+811K):** tiêu đề phẳng "How X Actually Works (3D Animation)" vẫn thắng ở format dài (S3 hot). Bằng chứng tốt cho kênh dài "3D history & engineering".

**Đối thủ mới (B):** không làm được.
**Trend:** S3 hot · **S6 → hot** · S11 hot (lần cuối 17/12, chưa đo lại được) · S1 declining · S4, S5 expired.

**Ý tưởng gốc:**
1. **"Why He Lay Flat Between the Rails When the Train Came"**: S6, cắt lớp khoảng hở gầm tàu (không dùng người thật cụ thể; nhân vật dựng 3D chung chung).
2. **"Why Pilots Tip Their Wing to Flip a Flying Bomb"**: S6 + lịch sử kỹ thuật, dẫn sang kênh dài.
3. **"How a Snowplow Actually Works (3D Animation)"**: S3, hợp mùa đông.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** để vòng sau chạy được API (luật B/C cần `search.list` + `channels.list`). Đã 18 vòng chạy bằng đường dự phòng.
- Lịch 18–21/12 bị lỡ. Vòng này so với 17/12 (4,7 ngày).
- RSS bị 503 cho 12 kênh. Vòng sau nên thử lại các kênh đó trước, chậm hơn.

---

# Cập nhật tối 22/12 (vòng 2, ~18:48 VN)

Nhãn: **OBSERVED** = RSS công khai 22/12 ~11:48–11:50 UTC + 12 trang tìm kiếm "this week" sắp theo view ~11:52 UTC. Dữ liệu: `research_notes/lanes_daily/2026-12-22/key_videos_evening.csv`, `search_evening.csv`.

- **API: vẫn KHÔNG chạy được** (Blender MCP `localhost:9876` từ chối). Không đọc `.env`, không gọi API.
- **RSS: 62/62 kênh có dữ liệu, không còn 503.** 12 kênh bị 503 sáng nay (Building Box, Yam, Dooy, VOXCRASH…) nay đã đo được.
- **Khoảng đo: ~6,6 giờ** từ vòng sáng → các số "+X" là **+X/6,6 giờ**, không phải 24 giờ.
- **Tải trang: 76** (1 mở + 62 RSS + 1 thử + 12 tìm kiếm) ≤ 80.
- **Giới hạn:** bộ lọc "type=video" chỉ trả video dài, nên **luật C cho Shorts bằng từ khoá chưa làm được**. **Luật B: không xác minh được ngày tạo kênh** (không mở About). Không thêm kênh `new`.

## Tín hiệu mạnh nhất tối nay

1. **X-S1 — khung S5 "Becomes … In Your Backyard" SỐNG LẠI (expired sáng nay → hot).** The Building Box (40,7K sub) có 3 Short ≥1M trong ≤63 giờ:
   - [How A Shark Reef Becomes A Lazy River](https://www.youtube.com/shorts/QVEctDyeNF0): **1.574.004 / 42 giờ = 21,5× trung vị, ~39× sub**.
   - [How A Hole In Your Backyard Becomes A Volcano](https://www.youtube.com/shorts/em9bqaPM3TU): **1.358.340 / 63 giờ = 18,5×**.
   - [How Your Lazy Friend Creates A Lazy River In Your Backyard](https://www.youtube.com/shorts/DjnuxfggJP0): **1.077.391 / 32 giờ = 14,7×**.
2. **X-S1 — Mildly Elsewhere "Spitfire" vượt 1M:** [She Rode a Spitfire's Tail…](https://www.youtube.com/shorts/sDJ_EYiRIP8) **1.042.553 (+411K/6,6 giờ, 18 giờ tuổi) = 18,5× trung vị**. S6 vẫn hot.
3. **MC-S1 — Yam Technology đổi sang câu hỏi "Which Steve Fits On/Through [X]?"** và có 3 bản luật A ≤5 ngày:
   - [Which Steve Fits On The Bed?](https://www.youtube.com/shorts/kIR0X1bFewI): **736.440 / 77 giờ = 10,5× trung vị**.
   - [Which Steve Fits On The Chair?](https://www.youtube.com/shorts/K0Qcbh1gz-c): **414.153 / 44 giờ = 5,9×**.
   - [Which Steve Fits Through The Gap?](https://www.youtube.com/shorts/M9LTAVaI5YY): **353.411 / 53 giờ = 5,1×**.
   - Các bản "3 Steves… Who Sinks/Hide?" chỉ 41–43K (0,4×).
4. **MC-L2 — S6 "Testing Myths" sống lại (expired → watching):** ProBoiz 95 [Testing Secret Minecraft Abandoned Myths That Are Actually Real…](https://www.youtube.com/watch?v=UYgml7DjE1g) **5.786.032 / 5 ngày**.
5. **MC-L1 — S8 "100 Days … Anomaly" sống lại (expired → watching):** PaYuDan [100 Days in Minecraft: … Anomaly](https://www.youtube.com/watch?v=fXNFxJ_Bg0E) **1.999.475 / 4 ngày**. Thêm SoyCubo [100 Days in the New ICE CAVES](https://www.youtube.com/watch?v=U3dCXQ-3vY0) **1.062.073 / 3 ngày**.

## Theo ngách

**MC-L1:**
- Forge Labs Alaska **1.713.837** (+111K/6,6 giờ) vẫn tăng đều.
- disruptive builds DAM 85.426 (+21K) và SirCloaked "Something On My Farm Wants Revenge…" 287K / 4,9 ngày đều yếu so với trung vị kênh (0,2–0,3×).
- Tìm kiếm: "100 Days as a [vai]" vẫn sống (S2 hot). Ryguy v2 "…as a MANTIS SHRIMP" 557K / 3 ngày. "100 Days of … Christmas Horror" 151K.
- **Ý tưởng gốc thêm:**
  - **"I Survived 100 Days in a Frozen Ice Cave That Is Slowly Closing"** (S3 + lạnh + đồng hồ đếm ngược).
  - **"100 Days of the [thực thể gốc] Anomaly"** (S8, dùng thực thể gốc của MC-L2 làm cầu nối L1×L2).

**MC-L2:**
- Covey teaser 749.902 (+29K).
- Dooy "Horror Minecraft But Drops Are OP Guns!" 139K = 5,8× trung vị (S13 watching).
- Tìm kiếm: 8-BitRyan "Probably the scariest Minecraft mod I have played.." 393K / 4 ngày; "NEW Alien Mod is HORRIFYING" 342K. Lời hứa "đáng sợ nhất" vẫn ăn, đúng với S10.
- **Ý tưởng gốc thêm:** **"We Tested Every Rumor About the [thực thể gốc] — Some Are Real"** (S6, tập phụ cho thực thể của ta).

**MC-S1:**
- Mochi "best house in 10 seconds" **414.332 / 25 giờ (+84K)**.
- Mega Cascade không có bản mới vượt trội (trung vị 25K).
- **Bản lề (INFERRED):** câu hỏi **"ai vừa"** (so kích thước với đồ vật quen) đang thắng câu hỏi "ai sống".
- **Ý tưởng gốc thêm:** **"Which [mascot] Fits In The Mailbox?"**: 3 nhân vật gốc khác hình khối, 7 giây, đồ vật đời thường.

**MC-S2:**
- Không có bùng nổ mới trong 6,6 giờ.
- Meme Planets đã chững: CuBerry "Technoblade VS Meme Planets" +2,4K, "Which Meme Planet…" +35K.
- VOXCRASH factory loop: 2 bản cũ 902K / 1,14M; các bản mới vẫn yếu (S2 giữ declining).
- Tìm kiếm Shorts không lấy được (giới hạn bộ lọc).

**X-S1:**
- Zack D. Films "Why Santa Stopped Eating Cookies" **3.812.805 (+1,29M/6,6 giờ)**. Đây là kênh lớn, mùa Giáng sinh.
- Kênh khác cũng dùng tiêu đề phẳng "How X Actually Works (3D Animation)": Ayuvam explain có 119K / 6 ngày (S3 hot).
- **Vì sao Building Box thắng (INFERRED, chỉ từ tiêu đề/số):**
  - điểm xuất phát tầm thường hoặc hài ("Lazy Friend", "Hole");
  - "Your Backyard" đặt người xem làm chủ;
  - đích đến là **công trình nước vui chơi** (lazy river, wave pool, phòng dưới nước), tức mơ ước mùa hè đăng giữa mùa đông.
- **Bản lề:** công trình nước có kỹ thuật thật, cắt lớp bơm/lọc/dòng chảy.
- **Ý tưởng gốc thêm:**
  1. **"How a Ditch in Your Backyard Becomes a Lazy River (and How the Pump Works)"**: S5 + S3, cắt lớp bơm tuần hoàn.
  2. **"How a Garden Hose Becomes a Wave Pool"**: cơ chế tạo sóng bằng buồng khí.

**Trend thay đổi tối nay:**
- **Sống lại:** X-S1 S5 → **hot** · MC-L2 S6 → watching · MC-L1 S8 → watching.
- **Cập nhật lần cuối 22/12:** MC-S1 S7 (hot), MC-L2 S13 (watching), MC-L1 S2 (hot).
- **Không có trend nào hết hạn thêm.**

**Việc cần owner (không đổi):** bật Blender 5.2 + MCP trên PC để vòng sau dùng API. Nếu có API, ta làm được luật B (xác minh ngày tạo kênh) và luật C cho Shorts.
