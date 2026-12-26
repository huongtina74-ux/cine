# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 26/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 26/12/2026 ~11:49–11:51 UTC = 18:49–18:51 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-26/`:
- `key_videos.csv`: 12 kênh watchlist (RSS, view chính xác), kèm `delta_24h` so với vòng 25/12.
- `search.csv`: 2 trang tìm kiếm "this week" ("minecraft 100 days", "minecraft horror mod").

## 0. Nguồn dữ liệu và giới hạn hôm nay — vòng phủ HẸP

- **API YouTube: KHÔNG chạy được (vòng thứ 22 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không đụng key.
- **Algrow: không dùng dưới bất kỳ hình thức nào** (OWNER 24/12).
- **Dự phòng: trang công khai** qua built-in browser, **80/80 lượt tải**. Không có 403/429/CAPTCHA/cảnh báo.
- **Sự cố của ta:** lượt mở đầu (`youtube.com/about/`) bị chuyển hướng sang `about.youtube`, nên **64 yêu cầu RSS đầu tiên trả 404**. Tôi tính cả 64 yêu cầu vào ngân sách. Vì vậy chỉ còn đủ cho **12/64 kênh watchlist** (chọn các kênh có video nóng hôm qua) và 2 trang tìm kiếm. **52 kênh không được đo hôm nay.** Vòng sau sẽ mở thẳng trang `www.youtube.com/results…` trước khi fetch RSS.
- **Ảnh hưởng:** luật A chỉ áp được cho 12 kênh. Luật B không kiểm được: không còn lượt nào để mở trang About. Luật C chỉ có 2 từ khoá của 2 ngách long-form. Các trend không thấy hôm nay có thể là do phủ hẹp, nên **không trend nào bị cho hết hạn chỉ vì vòng này**.
- Khoảng đo vẫn là ~24 giờ so với vòng 25/12, nên "+X/24 giờ" là tăng trưởng thật. Chưa xem video hay thumbnail nào; mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1: SOME TIP [Concrete Vibration Explained — No vs Proper vs Over Vibration](https://www.youtube.com/shorts/QpG58EpzVsg): 887.404 view / 24 giờ = 25,8× trung vị, ~41× sub.** Luật A, bùng nổ ≤5 ngày. Đây là kênh thứ 2 cho S13 thắng lớn liên tiếp. Video cũng mở ra khung mới **S15 "thiếu / đúng / quá"**.
2. **X-S1: Mildly Elsewhere [You Can Swim in Sand, Until Someone Makes Toast](https://www.youtube.com/shorts/WyHxdKOqH_k): 1.302.047 / 33 giờ, +1,02M/24 giờ, đang tăng tốc**, 12,2× trung vị.
3. **MC-L1: Carvs [100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ): 933K / ~2 ngày (+286K/24 giờ).** S12 lên **hot**.
4. **MC-S1 hạ nhiệt.** Yam "Only One Steve Fits In The Chest" chững ở 626K (+30K, hôm qua +229K). Các Short mới "Which Steve…" chỉ 0,6–1,5× → S7 **declining**.
5. **X-S1: Building Box Shark Lagoon giảm tốc** (5,03M, +440K). Các bản mới không có sinh vật chỉ 0,4–0,8× → S5 **watching**.

**Trend mới:** X-S1 **S15** "[Quy trình] Explained — No vs Proper vs Over" (watching).
**Trend lên:** MC-L1 S12 → hot.
**Trend xuống:** MC-S1 S7 → declining, S10 → watching · MC-S2 S5 → watching · X-S1 S5 → watching.
**Hết hạn:** không trend nào (vòng phủ hẹp, xem mục 0).
**Đối thủ mới (luật B):** **không kiểm được** (không còn lượt tải About). Ứng viên để vòng sau kiểm: **Luke TheNotable** ("100 Days - [Just Tors]", 514K / 1 ngày, 75 phút), **Carvs**, **Vivilly**, **TrainerDario**. Hôm qua không có role `new` nào để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 25/12 (OBSERVED, +24 giờ):**
| Video | 26/12 | Tăng | Ghi chú |
|---|---|---|---|
| [Carvs — 100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) | 933.145 / ~2 ngày | +286K | 64 phút, gần 1M |
| [Forge Labs — Who Can Survive Alaska … ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 2.520.989 | +146K (giảm tốc đều) | 0,7× trung vị |
| [Luke TheNotable — 100 Days - [Just Tors]](https://www.youtube.com/watch?v=OJ6gJBoKT2s) | 513.996 / 1 ngày | mới | kênh chưa kiểm |
| ShadowMech — 100 Days Stranded in a HAUNTED HOLIDAY | 326.193 | +17K | |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 317.780 | +43K | |
| [Tomatikk — 100 Days in an Abandoned Barrel at the Bottom of the Ocean](https://www.youtube.com/watch?v=w5t1lBbzUzU) | 139.322 / 2 ngày | mới | 57 phút |
| Nobody Gets In — Short "Which Kid Gets Out of the Zombie School?" | 5.002 / 44 giờ | — | 0,2× |

**Vì sao thắng / bản lề (INFERRED):**
- **Carvs (S12):** người chơi là người tạo ra thế giới, nên mỗi bước đi vừa có lợi vừa có rủi ro. Tăng +286K ở ngày 2 cho thấy người xem xem lâu với video 64 phút. **Bản lề:** một luật thế giới gốc gắn với **một hành động duy nhất** của nhân vật (đi, đào, ngủ, thắp đèn).
- **Tomatikk "Barrel at the Bottom of the Ocean":** nơi cô lập cực nhỏ (L4/S3). Không gian càng nhỏ và càng sâu thì càng ăn khách.
- Mùa Giáng sinh/Đông (Winter Wonderland, Haunted Holiday, Christmas Dragon) có nhiều video nhưng view vừa phải. Từ 27/12 nên bỏ chủ đề theo mùa.

**Đối thủ mới (B):** không kiểm được. Ứng viên: Luke TheNotable (514K / 1 ngày, tiêu đề tên riêng, cần mở kênh xác minh lane + ngày tạo).
**Trend:** **S12 → hot** · S2, S3, S5 hot · S4, S11 watching.

**Ý tưởng gốc:**
1. **"I Survived 100 Days But Every Step I Take Freezes the World Behind Me"**: S12 + đông giá (S3). Quay lại là chết.
2. **"I Survived 100 Days But My World Only Exists Where My Lantern Shines"**: S12, giữ từ hôm qua. Dầu đèn là đồng hồ đếm ngược (L4).
3. **"100 Days Inside a Sunken Submarine at the Bottom of the Ocean: THE MOVIE"**: L4/S3, không gian nhỏ dưới đáy biển. Khác "barrel" của Tomatikk ở điểm có thể sửa tàu dần dần.

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 25/12 (OBSERVED, +24 giờ):**
| Video | 26/12 | Tăng | × trung vị |
|---|---|---|---|
| [Swayle — Sea Eater Mod Is TERRIFYING](https://www.youtube.com/watch?v=UpzAMxKijhA) | 710.542 | +87K | 1,1× |
| [Swayle — I Found Something WORSE Than the Sea Eater...](https://www.youtube.com/watch?v=e2pXm6kVTzs) | 272.524 / 36 giờ | +128K | 0,4× |
| Swayle — I Should've Kept My Eyes Closed on Christmas Eve.. | 46.301 / 27 giờ | mới | 0,1× |
| [Vivilly — Far Lands Horror Mod is TERRIFYING...](https://www.youtube.com/watch?v=hDKJwf3sjBY) | 148.213 / 16 giờ | mới | — |
| Vivilly — MANNEQUIN Horror Mod is TERRIFYING | 494.513 | +34K | — |
| Daiazone — Revisiting Minecraft's Best Horror Mod | 462.119 | +28K | — |
| Protagnst — Can I Survive Minecraft's Scariest Mod? | 359.885 | — | — |
| [TrainerDario — They Added Giant Insects To Minecraft…](https://www.youtube.com/watch?v=2fp3nWqzprY) | 135.044 / 3 ngày | mới | — |

**Vì sao thắng / bản lề (INFERRED):**
- **S10 "[X] Horror Mod is TERRIFYING..." vẫn là khung chuẩn của tuần** (Vivilly, Swayle, Chiefxd, Evident). Vivilly ra bản thứ 2 sau 6 ngày và đạt 148K / 16 giờ. Chỉ cần đổi **địa điểm/thực thể** là khung chạy tiếp.
- **Phần nối của Swayle mới đạt 0,4× ở giờ 36.** Phần nối ra ngay có giữ người xem cũ nhưng **không bằng tập gốc**. Bài học: phần nối phải có thực thể mới mạnh hơn, không chỉ là "WORSE than".
- **Kinh dị Giáng sinh tiếp tục thua (0,1×).** S16 sẽ hết hạn khi hết mùa.

**Đối thủ mới (B):** không kiểm được. Vivilly và TrainerDario là ứng viên cần kiểm About.
**Trend:** S10 hot · S15 hot (không đo hôm nay) · S11 watching (+ Giant Insects) · S16 declining.

**Ý tưởng gốc:**
1. **"The Thing in the Village Only Moves When You Make a Sound..."**: giữ từ hôm qua. Luật âm thanh, khác khung "moves when you blink".
2. **"Minecraft's Edge-of-the-World Horror Mod is TERRIFYING..."**: S10, thực thể gốc sống ở rìa bản đồ nơi địa hình vỡ. Ghi rõ "mod" là bản gốc của kênh.
3. **"They Added Giant Moths To Minecraft... and They Follow Your Torch"**: S11 (côn trùng khổng lồ) + L4 (luật ánh sáng rõ ràng).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 25/12 (OBSERVED, +24 giờ):**
| Video | 26/12 | Tăng | × trung vị |
|---|---|---|---|
| [Yam — Only One Steve Fits In The Chest!](https://www.youtube.com/shorts/9KjIgDtLf6Q) | 626.324 | +30K (chững) | 12,7× |
| Yam — Which Steve Fits Through The Gap? | 513.561 | +84K | 10,4× |
| Yam — Which Steve Will Jump Across? | 73.789 / 41 giờ | mới | 1,5× |
| Yam — Which Steve Can Stop the Treadmill? | 47.535 / 19 giờ | mới | 1,0× |
| Yam — Who Fits On The Bed? (bản lặp) | 29.767 / 29 giờ | mới | 0,6× |
| Mega Cascade — 10 Mobs, 1 Safe Color | 257.985 | +2K | 10,2× |
| Mega Cascade — Every Color I Say FALLS... What If I Say BLUE? | 21.580 / 11 giờ | mới | 0,9× |

Mochi, HamsterWorker, Cube Clash: không đo hôm nay.

**Vì sao thắng / bản lề (INFERRED):**
- **Khung "Which Steve fits…" bão hoà ngay trên kênh gốc.** Yam đăng 4 Short/ngày với cùng khung và mỗi bản mới thấp hơn. Bản lặp nguyên tiêu đề "Who Fits On The Bed?" chỉ 0,6×. Bài học: **người xem cần vật thử mới, không chấp nhận lặp lại.**
- Mega Cascade ra nhiều biến thể nhỏ, không bản nào vượt 1,3×.
- **Rút ra cho Lab:** đừng ra hàng loạt một khung. Mỗi khung chỉ 1–2 bản rồi đổi.

**Đối thủ mới (B):** không kiểm được.
**Trend:** S1 hot (không đo) · **S7 → declining** · **S10 → watching** · S9, S11 watching.

**Ý tưởng gốc:**
1. **"Only One Friend Fits In The Mailbox!"**: S7. Chỉ làm 1 bản thử vì khung đang xuống; vật chứa quen nhưng chưa ai dùng.
2. **"Who Can Hide in the Washing Machine?!"**: S11, dàn nhân vật gốc của Lab.
3. **"Who Can Build the Best House… on a Moving Train?"**: S1 (thi đấu có người thắng) + bối cảnh chuyển động, để ra khỏi khung "fits".

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 25/12 (OBSERVED, +24 giờ):**
| Video | 26/12 | Tăng | × trung vị |
|---|---|---|---|
| [ArtikAnimates — Can Any Wheel Climb Stairs …?](https://www.youtube.com/shorts/3VASzqDizkU) | **2.003.358** | +64K | 27,5× |
| ArtikAnimates — 0% vs 100% Soft Body (đồ Giáng sinh) | 598.678 | +21K (chậm lại) | 8,2× |
| [3D Animation Blender — Neutron Star vs Every Size Steve](https://www.youtube.com/shorts/Od24yZkbaDI) | 213.166 | +20K | 13× |
| 3D Animation Blender — Small to Big Saturn vs 100 Steves | 12.634 / 22 giờ | mới | 0,8× |
| Voxelizer — 10000 Villagers VS Giant Steve | 54.156 / 19 giờ | mới | **0,2×** |
| Voxelizer — How many Mini Steves will destroy Giant Zombie? | 1.519.729 | +3K | 6,2× |

Craft Lab3D, Blendverse, CuBerry, TeardownTown, Robinson: không đo hôm nay.

**Vì sao thắng / bản lề (INFERRED):**
- **S6 "Can it make it?" (mascot vượt chướng ngại) giữ sức lâu nhất** và đã vượt 2M ở ngày 6. Câu hỏi có/không về một vật mềm đi qua địa hình khó vẫn hiệu quả.
- **S8 voxel destroy đã đông:** chính kênh gốc chỉ được 0,2× với bản mới. Không nên vào khung này.
- **S5 Tiny → Colossal yếu đi:** 3 bản mới của 3D Animation Blender chỉ 0–0,8×. Chỉ những bản có "đối thủ" vũ trụ lạ (sao neutron) mới thắng.
- **Liên ngách:** khung so sánh mức độ "No vs Proper vs Over" của X-S1 (887K / 24 giờ) cùng logic với S1 "0% vs 100%". Có thể làm bản Minecraft 3 mức.

**Đối thủ mới (B):** không kiểm được.
**Trend:** S1 hot · S6 hot · S10 hot (không đo) · **S5 → watching** · S2, S8, S9 declining.

**Ý tưởng gốc:**
1. **"Can Any Shape Roll Down the Stairs Without Breaking [Mascot]? (Cube → Sphere)"**: S6. Mascot gốc, chuỗi hình dạng.
2. **"[Mascot] Too Soft vs Perfect vs Too Hard — Which Survives the Fall?"**: S1 + khung 3 mức S15 của X-S1.
3. **"Black Hole vs Every Size [Mascot]"**: S5, chỉ làm nếu có đối thủ vũ trụ lạ. Hạ ưu tiên xuống số 3.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 25/12 (OBSERVED, +24 giờ):**
| Video | 26/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| [The Building Box — Shark Lagoon You Can Sit Inside](https://www.youtube.com/shorts/hVFO8i8eWDM) | 5.031.417 | +440K (giảm tốc) | 28,4× | ~124× |
| The Building Box — Shark Reef → Lazy River | 3.467.389 | +178K | 19,6× | — |
| [Its Built Different — Supports Off](https://www.youtube.com/shorts/saWpNrzqsDE) | 2.402.434 | +200K | 43,6× | ~305× |
| The Building Box — Lazy Friend / Volcano | 2,05M / 1,86M | +225K / +165K | 11,6× / 10,5× | — |
| [Its Built Different — Great Pyramid's Secret Door](https://www.youtube.com/shorts/Py7cAnq-pe8) | 1.809.042 | +333K | 32,8× | ~230× |
| [Mildly Elsewhere — Buried His Truck to Save It From a Wildfire](https://www.youtube.com/shorts/TNg3ZsJPTAA) | 1.468.433 | +335K | 13,7× | ~12× |
| [Mildly Elsewhere — You Can Swim in Sand, Until Someone Makes Toast](https://www.youtube.com/shorts/WyHxdKOqH_k) | **1.302.047 / 33 giờ** | **+1,02M (tăng tốc)** | 12,2× | ~10× |
| [SOME TIP — Concrete Vibration: No vs Proper vs Over](https://www.youtube.com/shorts/QpG58EpzVsg) | **887.404 / 24 giờ** | mới | **25,8×** | ~41× |
| [Its Built Different — Scarf Seams woodworking trick](https://www.youtube.com/shorts/qh9rIVboKts) | 803.997 / 5,7 ngày | — | 14,6× | ~102× |
| SOME TIP — Cover Blocks in Footings | 488.989 | +31K (chững) | 14,2× | — |
| The Building Box — Lazy Morning → Waterslide | 385.348 | +98K | 2,2× | — |
| Mildly Elsewhere — House on an Elevator / Drained a Whole Lake | 252K / 251K (~40 giờ) | mới | 2,4× / 2,3× | — |
| The Building Box — Snow → Ski Track / Bad Pass → Waterpark | 135K / 67K | mới | 0,8× / 0,4× | — |

Zack D. Films, Exploded Works, TOONIX 3D và 11 kênh khác: không đo hôm nay.

**Vì sao thắng / bản lề (INFERRED):**
- **SOME TIP "No vs Proper vs Over" (S15 mới):** 3 mức đặt cạnh nhau bằng mặt cắt 3D. "Quá mức cũng hỏng" là cú bất ngờ. Đây là bản thắng thứ 3 của SOME TIP trong 6 ngày, và đều về **chi tiết nghề xây dựng**. Hình ảnh đơn giản (bê tông, cốt thép), đúng năng lực Blender của ta.
- **Mildly Elsewhere "Swim in Sand, Until…":** câu tiêu đề có luật lạ ở vế đầu và cú lật ở vế sau ("Until Someone Makes Toast"). Bản tăng tốc +1,02M/24 giờ là bản kiểu "luật thế giới lạ", không phải bản "người làm việc phi lý". Cấu trúc 2 vế "luật lạ, cho đến khi…" đáng thử.
- **Building Box:** từ ngày 3, chỉ những bản có **sinh vật/nguy hiểm thật** (cá mập, núi lửa) còn tăng. Bản thuần "How X Becomes Y" chỉ 0,4–0,8× → S5 xuống watching.

**Đối thủ mới (B):** không kiểm được (TOONIX 3D chưa đo).
**Trend:** S13 hot (mạnh nhất) · S6 hot · S11 hot · S3 hot · **S15 mới (watching)** · **S5 → watching** · S12, S14 watching · S1 declining.

**Ý tưởng gốc:**
1. **"Bolt Tightening Explained: Loose vs Right vs Over-Torqued (3D Cross Section)"**: S15 + S13. Ưu tiên số 1.
2. **"Why Bricklayers Leave This Tiny Gap (3D)"**: S13, giữ từ hôm qua.
3. **"You Can Walk on This Lake, Until the Sun Comes Up"**: S11, câu 2 vế; mặt cắt 3D lớp băng mỏng dần. Dẫn sang kênh dài.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** để vòng sau chạy được API. Đã 22 vòng phải dùng đường dự phòng. Hôm nay đường dự phòng chỉ phủ 12/64 kênh do lỗi chuyển hướng (đã ghi nhận, vòng sau sẽ tránh).
- Vòng sau (nếu vẫn chỉ có trang công khai): ưu tiên RSS đủ 64 kênh, rồi mở About của Luke TheNotable, Carvs, Vivilly và TrainerDario để kiểm luật B.
