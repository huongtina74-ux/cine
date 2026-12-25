# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 25/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 25/12/2026 ~11:49–11:53 UTC = 18:49 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-25/`:
- `channel_summary.csv`: 62/62 kênh watchlist (HTTP 200 cả 62).
- `key_videos.csv`: tập rút gọn (video ≤15 ngày tăng ≥10K/24 giờ, hoặc video mới ≥2× trung vị / ≥100K), kèm `delta_24h` so với vòng 24/12.
- `search_and_about.csv`: 10 trang tìm kiếm "this week" + 3 RSS ứng viên + 2 trang About.

## 0. Nguồn dữ liệu và giới hạn hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 21 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không đụng key.
- **Algrow: không dùng dưới bất kỳ hình thức nào** (OWNER 24/12).
- **Dự phòng: trang công khai** qua built-in browser, **78/80 lượt tải** (1 mở + 62 RSS + 10 tìm kiếm + 3 RSS ứng viên + 2 About). Không có 403/429/CAPTCHA/cảnh báo.
- **Khoảng đo: đúng ~24 giờ** so với vòng 24/12 (11:49 UTC) → "+X/24 giờ" là **tăng trưởng 24 giờ thật**.
- **Giới hạn:** trang tìm kiếm **không có số view của Shorts** → luật C cho 3 ngách Shorts chỉ dựa vào watchlist + tên tiêu đề Shorts. Luật B (ngày tạo kênh hàng loạt) chỉ kiểm được cho vài ứng viên.
- Chưa xem video nào, chưa xem thumbnail. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1: The Building Box "Shark Lagoon You Can Sit Inside" tăng tốc mạnh.** [Link](https://www.youtube.com/shorts/hVFO8i8eWDM): **4.591.640 / 39 giờ, +2,47M/24 giờ** (15 giờ đầu được 2,12M) = 26,4× trung vị, ~113× sub. Đây là Short tăng nhanh nhất trong cả 5 watchlist (trừ Zack D. Films 30M sub).
2. **X-S1: S13 "chi tiết nghề + mặt cắt 3D" lên hot.** Đã có 2 kênh độc lập. **Its Built Different** (7,88K sub): [Supports Off](https://www.youtube.com/shorts/saWpNrzqsDE) 2,20M (+408K) ≈ 279× sub. **SOME TIP** (21,5K sub): [Why Are Cover Blocks Used in Footings?](https://www.youtube.com/shorts/FSk3KLO10a0) 458K / 4 ngày ≈ 21× sub. Cả 2 kênh đã vào watchlist X-S1.
3. **MC-S1: Yam** [Only One Steve Fits In The Chest!](https://www.youtube.com/shorts/9KjIgDtLf6Q) **596K (+229K/24 giờ) = 12,7× trung vị** (hôm qua 8,2×). Vẫn tăng tốc ở giờ 45.
4. **MC-L1: luật thế giới mới.** [Carvs — I Survived 100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) **647K / 1 ngày** (64 phút) → trend mới S12.
5. **MC-S2: S1 soft body sống lại.** ArtikAnimates bản soft body chủ đề Giáng sinh đạt 577K (+54K) = 7,7× → S1 lên hot.

**Trend mới:** MC-L1 S12 ("100 Days But [hành động tạo ra thế giới]") · MC-S1 S11 ("Who Can Hide in the [vật chứa]?!"). Cả hai ở mức watching.
**Trend lên:** X-S1 S13 → hot · MC-S2 S1 → hot.
**Trend xuống:** MC-L2 S16 (Giáng sinh) → declining.
**Hết hạn (3 vòng không thấy):** MC-L1 S8 · MC-L2 S6, S12 · MC-S1 S8.
**Đối thủ mới (luật B):** **không kênh nào đạt chuẩn.** TOONIX 3D (lập 17/12) có video Bridge lên 370K (+38K), nhưng 11 video còn lại chỉ 47–10,8K view, nên **0/2 Short ≥1M**. Chưa thêm. Đã thêm 2 kênh cũ, role `leader`, theo luật đối thủ cũ (view ≫ sub): **Its Built Different** và **SOME TIP**. Cả hai đã xác minh ngày tạo qua About và đọc 15 tiêu đề mới nhất. Hôm qua không có role `new` nào để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 24/12 (OBSERVED, +24 giờ):**
| Video | 25/12 | Tăng | × trung vị |
|---|---|---|---|
| [Forge Labs — Who Can Survive Alaska … ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 2.375.443 | +158K (giảm tốc, hôm qua +212K) | 0,7× |
| aCookieGod — Minecraft But Health = Mob Size | 597.999 | +23K | 0,5× |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 275.099 | +50K | 0,8× |
| McDoubleAA — I Collected EVERY Item in Hardcore | 248.839 | +26K | 0,5× |
| Tomatikk — 100 Days in a Cursed Forest | 123.227 / 9,5 ngày | — | 0,4× |
| [Nobody Gets In — Short "He's Hiding From Zombies in Face Paint. Then It Rains."](https://www.youtube.com/shorts/0hrOHNvMjuE) | 240.635 / 10,8 ngày | — | 12,2× trung vị Short |

Watchlist yên ắng: không video dài mới nào ≥2× trung vị.

**Bùng nổ (C), tìm kiếm "this week":**
- **[Carvs — 100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) 647K / 1 ngày.**
- Evbo "Minecraft but I survive in MONEY CIVILIZATION" 3,15M / 4 ngày (kênh lớn).
- Doobly "100 Days as [nhân vật bên thứ ba]" 1,19M (IP của người khác).
- Ryguy v2 "MANTIS SHRIMP" 771K (+54K).
- Salt "Mob Cards: THE MOVIE" 730K / 3 ngày.
- GupMC "Infinity Skyblock: THE MOVIE" 539K / 5 ngày.
- LegitExplainer "Train That Can Never Stop" 394K (+61K).
- ShadowMech "HAUNTED HOLIDAY" 309K (+30K).

**Vì sao thắng / bản lề (INFERRED):**
- **Carvs (S12 mới):** một luật thế giới gắn vào chính hành động của người chơi ("đi thì thế giới mới sinh ra"). Tiêu đề tự đặt câu hỏi, và mỗi bước đi đều là rủi ro. **Bản lề:** luật gốc, thế giới gốc.
- **Hậu tố "…: THE MOVIE"** xuất hiện ở 3 kênh lớn tuần này (Salt, GupMC, Doobly "[MOVIE]"). Điều này củng cố nguyên tắc dài hạn về gói "FULL MOVIE". Đây là cách đóng gói, không phải trend nội dung.

**Đối thủ mới (B):** không có. Các kênh lên tìm kiếm đều là kênh đã lớn (chưa kiểm About vì hết ngân sách).
**Trend:** S2 hot · S3 hot · S5 hot (đang giảm tốc) · S4 watching · S11 watching · **S12 mới (watching)** · **S8 expired**.

**Ý tưởng gốc:**
1. **"I Survived 100 Days But My World Only Exists Where My Lantern Shines"**: S12. Bóng tối là "chưa sinh ra"; dầu đèn là đồng hồ đếm ngược (L4).
2. **"I Survived 100 Days on a Train That Can Never Stop (Frozen World)"**: S11 + S3, giữ từ hôm qua; LegitExplainer vẫn tăng đều.
3. **"I Survived 100 Days But Every Block I Break Brings Winter Closer: THE MOVIE"**: S12 + hậu tố "THE MOVIE".

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 24/12 (OBSERVED, +24 giờ):**
| Video | 25/12 | Tăng | × trung vị |
|---|---|---|---|
| [Swayle — Sea Eater Mod Is TERRIFYING](https://www.youtube.com/watch?v=UpzAMxKijhA) | 623.748 | +139K (giảm tốc từ +273K) | 1,0× |
| [Swayle — I Found Something WORSE Than the Sea Eater...](https://www.youtube.com/watch?v=e2pXm6kVTzs) | 144.629 / 12 giờ | mới | 0,2× (còn sớm) |
| Swayle — NEW Fallen Angel Mod | 1.453.643 | +30K | 2,4× |
| [Covey — teaser Short "Full video 👇"](https://www.youtube.com/shorts/4AgP719pNXs) | 957.186 | +43K | 7,4× |
| Daniel Krafft — Custom Bosses [FULL MOVIE] | 838.660 | +24K | 0,8× |
| Nefloq — This Minecraft Mod Gave Me Arachnophobia… | 268.378 / 15 ngày | — | 3,3× |
| Dooy — Horror Minecraft, But Drops Are OP Guns! | 153.224 / 12,7 ngày | — | 6,2× |
| Nefloq — Something Woke Up on Christmas Eve... | 22.291 / 18 giờ | mới | 0,3× |

**Bùng nổ (C), tìm kiếm:**
- [Vivilly — MANNEQUIN Horror Mod is TERRIFYING](https://www.youtube.com/watch?v=Q89F7RK0JEk) 461K (+34K).
- Daiazone "Revisiting Minecraft's Best Horror Mod" 434K.
- Protagnst "Best ARG Horror Mod" 328K.
- [CaylusCraft — This Mod Only Had 100 Downloads.. (WTF)](https://www.youtube.com/watch?v=NtazhYPxOtw) 264K / 6 ngày.
- Chiefxd "NEW Jurassic Horror Mod is TERRIFYING" 210K / 5 ngày.
- Tiêu đề Shorts đáng chú ý: "THE STATUE MOVES WHEN YOU BLINK!", "In This Village, Sleeping Is Illegal", "(Full Video Now On YT)".

**Vì sao thắng / bản lề (INFERRED):**
- **S10 vẫn là khung mạnh nhất:** ≥4 kênh dùng "[thực thể] Mod Is TERRIFYING". Biến thể **"Only Had 100 Downloads"** cho thấy lời hứa "thứ bị bỏ quên, hiếm" ăn khách.
- **Swayle làm phần nối ngay 2 ngày sau** ("WORSE Than the Sea Eater"). Đây là cách giữ người xem cũ, nhưng 12 giờ đầu mới 0,2× trung vị kênh. Cần xem vòng sau.
- **Cảnh báo cạnh tranh:** đã có Short "THE STATUE MOVES WHEN YOU BLINK!", rất gần ý tưởng tượng gỗ của ta hôm qua. Cần đổi luật của thực thể để khác.
- **Kinh dị Giáng sinh thua** (0,3× ở 2 kênh) → S16 declining.

**Đối thủ mới (B):** không có.
**Trend:** S10 hot · S15 hot · S11, S13 watching · S2, S14 declining · **S16 → declining** · **S6, S12 expired**.

**Ý tưởng gốc:**
1. **"The Thing in the Village Only Moves When You Make a Sound..."**: thực thể gốc với luật âm thanh, để tránh trùng khung "moves when you blink". Kèm 2 Short teaser "Full video 👇" (S10 + S15 + L4).
2. **"This Horror Mod Only Had 12 Downloads... Now I Know Why"**: S10 biến thể "bị bỏ quên". Thực thể và "mod" đều do ta tạo, ghi rõ là bản gốc của kênh.
3. **"I Found Something WORSE Than [thực thể tập 1 của ta]..."**: kế hoạch phần nối ra trong 48 giờ sau tập 1. Đây là bài học từ Swayle; theo dõi xem nó có thắng không.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 24/12 (OBSERVED, +24 giờ):**
| Video | 25/12 | Tăng | × trung vị |
|---|---|---|---|
| [Yam — Only One Steve Fits In The Chest!](https://www.youtube.com/shorts/9KjIgDtLf6Q) | **596.316 / 45 giờ** | **+229K** | **12,7×** |
| Yam — Which Steve Fits Through The Gap? | 429.122 | +35K | 9,1× |
| [Mega Cascade — Which Hole Is REAL? Can You Get 5/5?](https://www.youtube.com/shorts/MNxc0cslWDo) | 109.205 | +48K | 4,6× |
| Mega Cascade — 10 Mobs, 1 Safe Color... Who Survives? | 255.848 | +23K | 10,9× |
| Mega Cascade — Left or Right? Glass Bridge | 132.987 | +17K | 5,7× |
| Mochi — Who can build the best SECRET BASE? | 309.355 | +15K (chững) | 6,3× |
| HamsterWorker — [phim IP] BUILD BATTLE | 120.437 | +30K | 0,6× |

**Tìm kiếm Shorts (không có số view):** một kênh LEGO-Minecraft ra ≥5 Short liền "Who Can Hide in the [Gift Box/Safe/Dumpster/Locker/Closet]?!". Có thêm các khung kiểm tra người xem: "One of these Minecraft facts is FAKE… (IMPOSSIBLE MODE)", "Can You Get Past Question 4".

**Vì sao thắng / bản lề (INFERRED):**
- **Yam "Only One … Fits"** tăng tốc ở giờ 45. Lời hứa "chỉ một người lọt" cho ra một câu trả lời duy nhất, nên người xem ở lại đến cuối. Vật chứa càng quen càng tốt (rương).
- **"Who Can Hide in…"** (S11 mới) là cùng họ với S7: vật chứa quen, loại dần. Chưa có số view → watching.
- **S10 (chọn ô an toàn, 5/5)** vẫn tăng ở ngày 2–3.

**Đối thủ mới (B):** không có.
**Trend:** S1 hot · S7 hot · S10 hot · S9 watching (vòng 1 không thấy) · **S11 mới (watching)** · **S8 expired**.

**Ý tưởng gốc:**
1. **"Only One Friend Fits In The Mailbox!"**: S7, giữ từ hôm qua; bằng chứng mạnh hơn (+229K/24 giờ).
2. **"Who Can Hide in the Washing Machine?!"**: S11 + loại dần, dàn nhân vật gốc của Lab.
3. **"Which Door Is SAFE? Can You Get 5/5?"**: S10, giữ.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 24/12 (OBSERVED, +24 giờ):**
| Video | 25/12 | Tăng / tuổi | × trung vị |
|---|---|---|---|
| [ArtikAnimates — Can Any Wheel Climb Stairs …?](https://www.youtube.com/shorts/3VASzqDizkU) | 1.939.781 | +52K | 25,9× |
| [ArtikAnimates — 0% vs 100% Soft Body (Glass Ornament, Snowman, Gingerbread)](https://www.youtube.com/shorts/FXG49CEOoAk) | 577.183 | +54K | 7,7× |
| [3D Animation Blender — Neutron Star vs Every Size Steve](https://www.youtube.com/shorts/Od24yZkbaDI) | 192.864 | +28K (giảm tốc) | 12× |
| [Voxelizer — 1 to 1000 Earths VS Giant Steve](https://www.youtube.com/shorts/k-8cgrESUOo) | 3.245.129 | 14,8 ngày | 15,9× |
| Voxelizer — How many Mini Steves will destroy Giant Zombie? | 1.516.962 | 8 ngày | 7,4× |
| Voxelizer — Tiny to Colossal Zombie VS Planets | 662.289 | 4 ngày | 3,2× |
| CuBerry — Which Meme Planet Will Destroy Giant [creator]? | 236.631 | +102K | 1,2× |
| TeardownTown — Which Helmet Will Survive a Giant [vũ khí IP]? | 254.787 | 17 giờ | 2,0× |
| Craft Lab3D — Minecraft's Most Dangerous Factory | 237.713 | 28 giờ | 1,9× |
| [Robinson Animations — Can Steve Survive a Monster Truck Tire Small to Giant](https://www.youtube.com/shorts/cXf735THt6s) | 154.759 | 9,5 ngày | 4,4×, ~1.500× sub (101 sub) |
| Blendverse — Building Steve at Every Viscosity | 228.260 | +22K | 1,2× |

**Tìm kiếm "this week" (không có số view Shorts):** thêm các bản "Building Alex at Every Viscosity", "Villager At Every Viscosity", "Building Minecraft Steve With Different Physics". Video dài: Kawaken 3DCG "Oddly Satisfying 3D Physics Simulations" 949K / 6 ngày (tổng hợp 8 phút).

**Vì sao thắng / bản lề (INFERRED):**
- **Soft body 0% vs 100% có đồ Giáng sinh** (thuỷ tinh, người tuyết, bánh gừng) thắng lại. Cùng khung cũ, chỉ đổi **vật liệu quen theo mùa**. **Bản lề:** mascot gốc × "0% vs 100% [vật liệu]" với vật liệu đời thường.
- **S8 voxel destroy:** kênh gốc Voxelizer vẫn có 3 Short ≥1M trong 15 ngày, còn kênh chép thì quanh trung vị. Bài học: **người đầu tiên ăn phần lớn**, người thứ ba trở đi chỉ ăn phần còn lại. TeardownTown đảo câu hỏi sang "cái nào sống sót" (2,0×). Đảo câu hỏi là cách duy nhất để vào lại một khung đã đông.
- **Robinson Animations** (101 sub) có "Small to Giant [vật đời thường]" đạt ~1.500× sub. Khung S5 vẫn mở cho kênh mới.

**Đối thủ mới (B):** không có.
**Trend:** **S1 → hot** · S5 hot · S6 hot · S10 hot (cửa sổ đổi biến còn ~1–2 ngày) · S2, S8, S9 declining.

**Ý tưởng gốc:**
1. **"Black Hole vs Every Size [Mascot] (Tiny to Colossal)"**: S5, vẫn ưu tiên số 1.
2. **"[Mascot] 0% vs 100% Soft — Jelly, Glass, Rubber, Ice"**: S1, vật liệu đời thường, Blender soft body/cloth.
3. **"Which Shell Survives a Giant Anvil? (Egg → Steel)"**: S8 đảo câu hỏi kiểu "cái gì sống sót", mascot gốc chọn.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 24/12 (OBSERVED, +24 giờ):**
| Video | 25/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| Zack D. Films — Why Airplane Bathrooms Have Ashtrays | 12.748.639 | +5,87M | 4,9× | — |
| [The Building Box — Shark Lagoon You Can Sit Inside](https://www.youtube.com/shorts/hVFO8i8eWDM) | **4.591.640** | **+2,47M (tăng tốc)** | **26,4×** | ~113× |
| [Mildly Elsewhere — Glacier](https://www.youtube.com/shorts/tUldp_qkusM) | 3.681.601 | +966K (giảm tốc) | 26,1× | ~29× |
| The Building Box — Shark Reef → Lazy River | 3.289.067 | +336K (giảm tốc) | 18,9× | ~81× |
| [Its Built Different — Supports Off](https://www.youtube.com/shorts/saWpNrzqsDE) | 2.202.056 | +408K | — | ~279× |
| The Building Box — Lazy Friend / Volcano | 1,82M / 1,69M | +149K / +165K | 10,5× / 9,7× | — |
| Exploded Works — How AI Actually Works (dài) | 1.497.896 | +100K | 9,6× | ~48× |
| [Its Built Different — Great Pyramid's Secret Door](https://www.youtube.com/shorts/Py7cAnq-pe8) | 1.476.424 | +243K | — | ~187× |
| [Mildly Elsewhere — Buried His Truck to Save It From a Wildfire](https://www.youtube.com/shorts/TNg3ZsJPTAA) | **1.133.093** | **+468K** | 8,0× | ~9× |
| [SOME TIP — How Does a Motorcycle Engine Work?](https://www.youtube.com/shorts/hyk7OYwfVEE) | 780.255 | 6,2 ngày | ~39× | ~36× |
| [SOME TIP — Why Are Cover Blocks Used in Footings?](https://www.youtube.com/shorts/FSk3KLO10a0) | 457.636 | 4,2 ngày | ~22× | ~21× |
| The Building Box — Lazy Morning → Waterslide From Your Bedroom | 287.572 | 18 giờ | 1,7× | — |
| [Mildly Elsewhere — You Can Swim in Sand, Until Someone Makes Toast](https://www.youtube.com/shorts/WyHxdKOqH_k) | 279.381 | 8 giờ | 2,0× | — |
| TOONIX 3D (lập 17/12) — How to Build a Bridge Over a River | 370.247 | +38K | — | — |

Fault Lines Official: Short "Dog vs Cat" 34.876 / 15 giờ. Kênh tai nạn này đang trôi sang hài đời thường, tức ra khỏi ngách → chỉ theo dõi.

**Vì sao thắng / bản lề (INFERRED):**
- **Shark Lagoon tăng tốc ở ngày 2** (+2,47M sau 2,12M của 15 giờ đầu). Lời hứa "**ngồi bên trong**" + sinh vật sống thắng mọi bản Building Box khác. Bản mới nhất ("Bedroom → Waterslide") chỉ 1,7×. Điều này cho thấy **sinh vật/nguy hiểm thật** mới là bản lề, chứ không phải khung "How X Becomes Y" đơn thuần.
- **S13 (hot):** hai kênh không liên quan cùng thắng với "**chi tiết nghề ít ai biết + mặt cắt 3D**": in 3D (Its Built Different) và xây dựng (cover blocks, column starter của SOME TIP). Cả hai đều là kênh nhỏ, view ≫ sub. Hình ảnh là vật thật đơn giản, đúng năng lực Blender của ta.
- **Mildly Elsewhere** giữ nhịp mỗi ngày nhiều Short. Bản thắng đều là "một người + hành động phi lý + lý do thông minh" (chôn xe để tránh cháy rừng).

**Đối thủ mới (B):** không đạt chuẩn. TOONIX 3D vẫn 0/2 Short ≥1M.
**Thêm watchlist (role `leader`, kênh cũ, không phải luật B):** Its Built Different (@ItsBuiltDifferent12, lập 10/03/2023, 7,88K sub) · SOME TIP (@Sometip, lập 12/07/2019, 21,5K sub). Cả hai đã xác minh About và đọc 15 tiêu đề; **chưa xem thumbnail**.
**Trend:** S3, S5, S6, S11 hot · **S13 → hot** · S12, S14 watching · S1 declining.

**Ý tưởng gốc:**
1. **"Why Bricklayers Leave This Tiny Gap (3D)"**: S13. Mặt cắt giãn nở nhiệt, vật đời thường. Ưu tiên số 1 vì 2 kênh đã chứng minh.
2. **"How a Hole in Your Yard Becomes an Aquarium Room You Can Sleep Inside (and Why the Glass Doesn't Break)"**: S5 + "bên trong" + sinh vật (cá), dẫn sang kênh dài.
3. **"He Buried His Boat in Sand to Save It From a Hurricane — Here's Why It Worked"**: S6, mặt cắt 3D cát và áp lực.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** để vòng sau chạy được API. Đã 21 vòng phải dùng đường dự phòng. Không có API thì luật B và số view Shorts trong luật C gần như không đo được.
- Nếu owner muốn, vòng sau sẽ xem thumbnail của Its Built Different và SOME TIP (thêm trang tải), và kiểm About của Carvs.
