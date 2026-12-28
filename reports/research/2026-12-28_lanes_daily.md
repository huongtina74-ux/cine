# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 28/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 28/12/2026 ~15:30–15:45 UTC = 22:30–22:45 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-28/`:
- `channel_summary.csv`: trung vị theo định dạng của cả **64/64** kênh watchlist.
- `key_videos.csv`: video nổi bật, kèm số của vòng 26/12.
- `search_and_about.csv`: 7 trang tìm kiếm "this week" và 4 trang About.

## 0. Nguồn dữ liệu và giới hạn

- **API YouTube: không chạy được** (vòng thứ 23 liên tiếp). Blender/MCP trên PC đang tắt (`localhost:9876` từ chối kết nối). Tôi không đọc `.env`, không gọi API và không đụng tới key.
- **Algrow: không dùng** dưới bất kỳ hình thức nào (OWNER 24/12).
- **Dự phòng bằng trang công khai** qua built-in browser: **77/80 lượt tải**. Không gặp 403/429/CAPTCHA hay cảnh báo nào.
  - Hôm nay mở thẳng trang `www.youtube.com/results…` trước khi đọc RSS, nên không bị chuyển hướng như hôm 26/12.
  - Có một lỗi phía ta: lần đọc RSS đầu tiên tải đủ 64 feed nhưng parser trong trình duyệt hỏng (TrustedHTML). Tôi đọc lại cả 64 feed từ **bộ nhớ đệm của trình duyệt**, nên không phát sinh thêm yêu cầu mạng nào.
- **Không có vòng 27/12**, nên mọi mức "tăng" dưới đây so với vòng 26/12, cách khoảng **~52 giờ** (ghi là "/48 giờ").
- Chưa xem video hay thumbnail nào. Mọi phần "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1, Mildly Elsewhere: [He's on Top of the Elevator, and Somebody Just Pressed the Top Floor](https://www.youtube.com/shorts/PZN3E-LqOn8) đạt 13.440.722 view sau 33 giờ**, bằng 35,7× trung vị và ~108× sub. Bản [He's Stuck in the Limo's Sunroof, and There's a Low Bridge Coming](https://www.youtube.com/shorts/4BAqEMmdiKM) đạt 9.430.525 sau 48 giờ. Đây là 2 video lớn nhất của cả 64 kênh. → Trend mới **S16**: tình huống nguy hiểm đang diễn ra, cộng mối đe doạ đang tới.
2. **X-S1, SOME TIP ra bản S15 thứ 2:** [Water Cement Ratio — Less vs Proper vs Excess Water](https://www.youtube.com/shorts/GFMnQbQMyw8) đạt **1.370.793 sau 28 giờ = 37,8× trung vị**. **S15 chuyển sang hot.**
3. **MC-S2, TeardownTown:** [1 to 5000 Saws VS Giant Steve](https://www.youtube.com/shorts/0By2MJ__td8) đạt **1.319.998 sau 45 giờ = 7,4×**. Khung phá huỷ voxel **S8 hồi lại thành hot**.
4. **MC-L1, Carvs:** [100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) đạt **1.345.310** (+412K/48 giờ), vẫn tăng ~200K/ngày. S12 giữ hot.
5. **MC-S1, Mega Cascade:** "They Can't See Him... Can YOU?" đạt **287K sau 47 giờ = 12,1×**. Khung chọn ô có câu hỏi gọi thẳng người xem đang sống lại, nên **S10 chuyển sang hot**.

**Trend mới:**
- X-S1 **S16** "He's [chỗ kẹt], and [nguy cơ đang tới]" (hot).
- X-S1 **S17** "What If [công trình] Ran on [năng lượng phi lý]?" (watching).
- MC-S2 **S11** "1 vs 4,096 Faces" (watching).

**Trend lên:**
- X-S1: S15 → hot.
- MC-S2: S8 declining → hot; S2 declining → watching.
- MC-S1: S9 → hot; S10 → hot.

**Trend xuống / sắp hết:**
- MC-L2 S16 (kinh dị Giáng sinh) tiếp tục declining.
- X-S1 S12 có vòng đầu tiên không thấy lại.
- Không trend nào hết hạn hôm nay.

**Đối thủ mới (luật B):** **không kênh nào đạt chuẩn.** Tôi đã kiểm About của 4 ứng viên và cả 4 đều là kênh cũ:

| Kênh | Ngày lập | Sub |
|---|---|---|
| Carvs | 07/04/2021 | 3,99M |
| Luke TheNotable | 02/11/2008 | 4,86M |
| Vivilly | 15/03/2021 | 1,93M |
| Mob + | 19/08/2022 | 885K |

Tôi không thêm role `new` nào. Hôm qua (26/12) cũng không có role `new` nên không có gì để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 26/12 (OBSERVED):**
| Video | 28/12 | Tăng /48 giờ | × trung vị |
|---|---|---|---|
| [Carvs — 100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) | 1.345.310 / 5 ngày | +412K | kênh 3,99M sub |
| [Forge Labs — Who Can Survive Alaska … ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 2.823.686 | +303K | 0,8× |
| [Luke TheNotable — 100 Days - [Just Tors]](https://www.youtube.com/watch?v=OJ6gJBoKT2s) | 654.762 / 3 ngày | +141K | kênh 4,86M sub |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 398.642 | +81K | 1,4× |
| [Tomatikk — Barrel at the Bottom of the Ocean](https://www.youtube.com/watch?v=w5t1lBbzUzU) | 215.477 / 4 ngày | +76K | 0,75× |
| KnightMC — 100 Days Building a WINTER WONDERLAND | 79.877 / 5 ngày | — | 2,4× |
| Desesko — 100 Days UNDERGROUND (tìm kiếm) | 99.141 / 2 ngày | — | — |

**Vì sao thắng / bản lề (INFERRED):**
- **Carvs (S12)** vẫn tăng mạnh ở ngày 5. Luật thế giới gắn vào **một hành động** của người chơi giữ được người xem qua video 64 phút. Tuy vậy, Carvs là kênh lớn (0,34× sub). Bằng chứng cho thấy **khung** này mạnh, không cho thấy kênh nhỏ làm được.
- **Không gian nhỏ và sâu (S3)** vẫn bán đều: thùng gỗ dưới đáy biển, đập thuỷ điện, dưới lòng đất.
- **Hàng loạt "100 Days in [modpack]" dài 3–4 giờ** (DefinitelyDead, Skyes, MuffinatorMan) chỉ đạt 27–116K. Đây không phải format của ta, nên bỏ qua.

**Đối thủ mới (B):** không có. Carvs và Luke TheNotable là kênh cũ (xem bảng ở trên).
**Trend:** S12 hot · S2, S3, S5 hot · S4, S11 watching.

**Ý tưởng gốc:**
1. **"I Survived 100 Days But Every Step I Take Freezes the World Behind Me"**: S12 + đông giá (S3). Giữ, ưu tiên số 1.
2. **"I Survived 100 Days But My World Only Exists Where My Lantern Shines"**: S12 + L4 (dầu đèn là đồng hồ đếm ngược).
3. **"100 Days Inside a Sunken Submarine at the Bottom of the Ocean: THE MOVIE"**: S3, nơi nhỏ dưới đáy biển, sửa tàu dần dần.

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 26/12 (OBSERVED):**
| Video | 28/12 | Tăng /48 giờ | × trung vị |
|---|---|---|---|
| [Swayle — Sea Eater Mod Is TERRIFYING](https://www.youtube.com/watch?v=UpzAMxKijhA) | 858.423 | +148K | 1,3× |
| [Mob + — You Shouldn't Have Repaired Him...](https://www.youtube.com/watch?v=DLvEgCaiKcw) | 829.983 / 3 ngày | mới | kênh 885K sub, **chưa kiểm lane** |
| Swayle — I Found Something WORSE Than the Sea Eater | 379.718 | +107K | 0,6× |
| [Vivilly — Far Lands Horror Mod is TERRIFYING...](https://www.youtube.com/watch?v=hDKJwf3sjBY) | 336.742 / 2 ngày | +189K | — |
| TrainerDario — They Added Giant Insects… | 166.332 | +31K | — |
| MadMello — This Minecraft Horror Mod Kills ALL Slop Mods | 112.990 / 6 ngày | mới | — |
| [Covey — Short "Full video 👇"](https://www.youtube.com/shorts/4AgP719pNXs) | 1.098.339 / 12 ngày | — | 7,6× (Short) |
| Nefloq — Something Woke Up on Christmas Eve | 50.892 / 4 ngày | — | 0,6× |

**Vì sao thắng / bản lề (INFERRED):**
- **S10 "[Địa điểm/thực thể] Horror Mod is TERRIFYING..."** vẫn là khung chuẩn. Vivilly tăng gấp đôi chỉ trong 2 ngày.
- **Mob + "You Shouldn't Have Repaired Him..."** đạt 830K sau 3 ngày. Lời hứa ở đây là **hậu quả từ lòng tốt của chính người chơi** (sửa, giúp, cứu một thứ rồi nó quay lại hại mình). Đây là một biến thể đáng thử. **Lưu ý:** chưa mở tab video của Mob + nên chưa biết kênh có đúng Minecraft hay không. Theo bài học 14/11, chưa xếp kênh này vào lane hay thành trend.
- **Short teaser "Full video 👇" (S15)**: Short của Covey vượt 1,1M. Phễu Short dẫn về FULL MOVIE vẫn hiệu quả.
- Kinh dị theo mùa Giáng sinh chỉ đạt 0,4–0,6×. S16 sẽ hết hạn.

**Đối thủ mới (B):** không có. Vivilly và Mob + là kênh cũ.
**Trend:** S10 hot · S15 hot · S11 watching · S13 watching · S2 declining · S16 declining.

**Ý tưởng gốc:**
1. **"I Shouldn't Have Fixed the Old Robot in the Village..."**: khung "lòng tốt → hậu quả", thực thể gốc (người máy gỉ trong làng). Chỉ làm sau khi kiểm được Mob + vào vòng sau.
2. **"Minecraft's Edge-of-the-World Horror Mod is TERRIFYING..."**: S10, thực thể gốc sống ở rìa bản đồ. Giữ.
3. **"The Thing in the Village Only Moves When You Make a Sound..."**: luật âm thanh rõ ràng (L4). Giữ, kèm 1 Short teaser S15.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 26/12 (OBSERVED):**
| Video | 28/12 | Tăng / tuổi | × trung vị |
|---|---|---|---|
| [Mochi & Pals — Who can build the best house in 10 seconds?](https://www.youtube.com/shorts/vqRZyfmPN-Y) | 488.857 / 7 ngày | — | **11,7×** |
| Mochi & Pals — Who can build the best SECRET BASE? | 324.140 | — | 7,8× |
| [Mega Cascade — They Can't See Him... Can YOU? (Color Floor)](https://www.youtube.com/shorts/Ufk2nK12b4I) | 287.000 / 47 giờ | mới | **12,1×** |
| Mega Cascade — Why Does NOBODY Pick Purple?! | 167.813 / 23 giờ | mới | 7,1× |
| Yam — Only One Steve Fits In The Chest! | 653.852 | +28K (đã dừng) | 8,7× |
| Yam — Which Steve Fits Through The Gap? | 594.159 | +81K | 7,9× |
| Gargamel Land — He Got an F… Then Grandma Opened Mom's Old School Box | 495.353 / 47 giờ | mới | 6,2× |

**Vì sao thắng / bản lề (INFERRED):**
- **S1 cổ điển ("Who can build the best X in 10 seconds?") vẫn chạy tốt nhất ngách.** Có giới hạn thời gian và có người thắng rõ ràng.
- **Mega Cascade:** câu hỏi đặt cho **người xem** ("Can YOU?", "Why does NOBODY pick…") biến khung chọn ô thành trò chơi tương tác. Hai bản liên tiếp đạt 7–12×, trong khi hôm 26/12 các bản không hỏi người xem chỉ 0,9×.
- **Khung "Which Steve fits…" đã hết lực**: không có bản mới nào ≥2× trong 3 ngày.
- **Kịch gia đình 2 nhịp (S9) bùng lên ở Gargamel Land**: 5 Short đạt 4–6× trong 3,5 ngày. Kênh này đang nằm ở watchlist MC-S2 nhưng đã đổi hẳn sang nội dung này. Tôi đã ghi chú "lane drift" vào watchlist.

**Đối thủ mới (B):** không có. Trang tìm kiếm "who can minecraft shorts" toàn meme và không hiện số view, nên không có ứng viên.
**Trend:** S1 hot · **S9 → hot** · **S10 → hot** · S7 declining · S11 watching.

**Ý tưởng gốc:**
1. **"Who Can Build the Best Snow Fort in 10 Seconds?"**: S1, thời hạn ngắn, dàn nhân vật gốc của Lab.
2. **"Only One Is Safe… Can YOU Find It?"**: S10 có câu hỏi cho người xem. 9 ô màu, nhân vật gốc đứng trên ô và người xem đoán trước khi sàn rơi.
3. **"He Said 'Later'… Then His Little Sister Built It Alone"**: S9, kịch gia đình 2 nhịp với dàn nhân vật gốc. Không dùng nhân vật hay tình tiết của Gargamel.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 26/12 (OBSERVED):**
| Video | 28/12 | Tăng / tuổi | × trung vị |
|---|---|---|---|
| [TeardownTown — 1 to 5000 Saws VS Giant Steve](https://www.youtube.com/shorts/0By2MJ__td8) | **1.319.998 / 45 giờ** | mới | 7,4× |
| TeardownTown — 1 to 5000 [vũ khí phim] VS Giant Steve | 845.166 / 20 giờ | mới | 4,7× |
| [ArtikAnimates — Can Any Wheel Climb Stairs …?](https://www.youtube.com/shorts/3VASzqDizkU) | 2.080.157 | +77K | 34,7× |
| ArtikAnimates — Can a Square Wheel Roll …? | 206.986 / 6 ngày | — | 3,5× |
| ArtikAnimates — 0% vs 100% Soft Body | 612.454 | +14K | 10,2× |
| Craft Lab3D — Minecraft's Most Dangerous Factory | 427.341 / 4 ngày | — | 3,1× |
| VOXCRASH — 1 Bee → 27 Bees, Factory Satisfying Loop | 130.048 / 4 ngày | — | 4,0× |
| Voxelizer — Tiny to Colossal Zombie VS Planets | 673.161 / 7 ngày | — | 2,7× |

**Vì sao thắng / bản lề (INFERRED):**
- **S8 không chết, nhưng chỉ thắng khi có vật phá huỷ mới.** Cưa và kiếm ánh sáng thắng; bản lặp của Voxelizer thì không. Bài học: **đổi vật là đổi lời hứa.**
- **"0% to 100% Viscosity" (S10) đang lan**: tuần này có ≥3 kênh khác làm theo. Ta nên làm sớm trước khi khung này đông.
- **Trend mới S11 "1 vs 4,096 Faces / 1 vs 262,144 Pieces"**: ≥3 kênh trong tuần, nhưng chưa có số view (trang tìm kiếm không hiện view của Shorts). Mới ở mức watching.

**Đối thủ mới (B):** không có.
**Trend:** S1 hot · S6 hot · S10 hot · **S8 → hot** · **S2 → watching** · S5 watching · **S11 mới (watching)** · S9 declining.

**Ý tưởng gốc:**
1. **"Building [Mascot] at Every Viscosity (0% to 100%)"**: S10, mascot gốc, dùng Blender fluid. Ưu tiên số 1 vì khung đang lan.
2. **"1 to 5000 Snowballs VS Giant [Mascot]"**: S8 với vật mới chưa ai dùng. Mascot của ta là "người khổng lồ" bị phá.
3. **"[Mascot] Falls Down the Stairs: 1 vs 64 vs 4,096 Pieces"**: S11 + S6.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 26/12 (OBSERVED):**
| Video | 28/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| [Mildly Elsewhere — On Top of the Elevator, Somebody Just Pressed the Top Floor](https://www.youtube.com/shorts/PZN3E-LqOn8) | **13.440.722 / 33 giờ** | mới | **35,7×** | ~108× |
| [Mildly Elsewhere — Stuck in the Limo's Sunroof, Low Bridge Coming](https://www.youtube.com/shorts/4BAqEMmdiKM) | **9.430.525 / 48 giờ** | mới | 25,1× | ~75× |
| Mildly Elsewhere — Tug of War / Giant Tuna / Fell Off a Ship | 617–674K / 12–20 giờ | mới | 1,6–1,8× | — |
| [SOME TIP — Water Cement Ratio: Less vs Proper vs Excess](https://www.youtube.com/shorts/GFMnQbQMyw8) | **1.370.793 / 28 giờ** | mới | **37,8×** | ~64× |
| SOME TIP — Concrete Vibration: No vs Proper vs Over | 1.399.135 | +512K | 38,6× | — |
| The Building Box — Shark Lagoon | 5.150.883 | +119K (đã dừng) | 39,0× | — |
| The Building Box — Waterslide Through A Shark Tank | 500.387 / 21 giờ | mới | 3,8× | — |
| [Its Built Different — Great Pyramid's Secret Door](https://www.youtube.com/shorts/Py7cAnq-pe8) | 2.356.190 | +547K | 19,4× | ~300× |
| Its Built Different — Supports Off | 2.597.298 | +195K | 21,4× | — |
| [Its Built Different — Why Road Reflectors Clean Themselves](https://www.youtube.com/shorts/VYvq3dnVf5g) | 898.685 / 42 giờ | mới | 7,4× | ~114× |
| [The Cross Section — What If a Power Plant Ran on Hydrogen Bombs?](https://www.youtube.com/shorts/pxGH4eQb-SE) | 307.854 / 50 giờ | mới | **51×** | — |
| Exploded Works — How AI Actually Works (dài) | 1.813.850 / 13 ngày | — | 8,8× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **S16 (Mildly Elsewhere):** tiêu đề dùng thì hiện tại, có **chỗ kẹt cụ thể** ("on top of the elevator") và **mối nguy đang tới** ("somebody just pressed the top floor"). Người xem thấy đồng hồ đếm ngược ngay trong 1 câu, rồi được mặt cắt 3D giải thích cơ chế. Kênh đã chuyển hẳn sang khung này: 11/15 tiêu đề mới đều theo dạng "…, and …". Từ ~1,5M/video, kênh nhảy lên 9–13M. Đây là bước nhảy lớn nhất trong 23 vòng.
- **S15 (SOME TIP):** bản thứ 2 thắng còn nhanh hơn bản đầu. "Thiếu / đúng / quá" kèm chi tiết nghề xây dựng là khung lặp lại được, và hình ảnh rất đơn giản (bê tông, nước, cốt thép).
- **S13 (Its Built Different):** mẹo kỹ thuật ít ai biết ("road reflectors tự làm sạch") vẫn đạt ~100× sub.
- **The Building Box:** chỉ những bản có sinh vật hoặc nước còn thắng; bản "Star Cave" và "Lava River" <0,2×.

**Đối thủ mới (B):** không có. Kungi ("How a Steam Train works", 187K / 2 ngày, 3:14 nên không phải Short) là ứng viên để vòng sau kiểm About.
**Trend:** **S16 mới (hot)** · **S15 → hot** · S13 hot · S11 hot · S6 hot · S3 hot · S5, S12, S14 watching · **S17 mới (watching)** · S1 declining.

**Ý tưởng gốc:**
1. **"He's Inside the Car Wash, and the Brushes Just Started"**: S16. Mặt cắt cơ chế máy rửa xe, nhân vật gốc. Ưu tiên số 1.
2. **"Mortar Explained: Too Dry vs Perfect vs Too Wet (3D Cross Section)"**: S15. Vật liệu đơn giản, dựng nhanh bằng Blender.
3. **"She's Standing on the Drawbridge, and It's Starting to Open"**: S16. Dẫn sang kênh dài với tập về cơ chế cầu nâng.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** nếu muốn vòng sau chạy bằng API (đã 23 vòng phải dùng dự phòng). Hôm nay dự phòng phủ đủ 64/64 kênh, nhưng không có view của Shorts trên trang tìm kiếm, và không làm được luật B đầy đủ (tìm kênh mới 0–30 ngày cần `search.list` + `channels.list`).
- Vòng sau: mở tab video của **Mob +** để kiểm lane, và mở About của **Kungi**.
