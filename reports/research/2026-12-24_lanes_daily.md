# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 24/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 24/12/2026 ~11:49–11:56 UTC = 18:49 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-24/`:
- `channel_summary.csv`: 62/62 kênh watchlist (không có 503).
- `key_videos.csv`: tập rút gọn (video ≤15 ngày tăng ≥10K/24 giờ, hoặc video mới ≥2× trung vị/≥100K), kèm `delta_24h` so với vòng 23/12.
- `search_and_about.csv`: 10 trang tìm kiếm "this week" + 5 trang About + 1 RSS ứng viên.

## 0. Nguồn dữ liệu và giới hạn hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 20 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không đụng key.
- **Algrow: không dùng dưới bất kỳ hình thức nào** (OWNER 24/12). Không mở, không gọi.
- **Dự phòng: trang công khai** qua built-in browser, **đúng 80 lượt tải** (1 mở + 62 RSS + 11 tìm kiếm + 5 About + 1 RSS ứng viên). Không có 403/429/CAPTCHA/cảnh báo. (Lần kiểm tra đầu báo nhầm "captcha" vì trang có khoá `RECAPTCHA_V3_SITEKEY` trong cấu hình. Đã tải lại 1 lần để xác nhận trang bình thường, có tính vào 80.)
- **Khoảng đo: đúng ~24 giờ** so với vòng 23/12 (11:49 UTC) → "+X/24 giờ" là **tăng trưởng 24 giờ thật**.
- **Giới hạn tìm kiếm:** dữ liệu trang tìm kiếm **không có số view của Shorts** → luật C cho 3 ngách Shorts chỉ dựa vào watchlist, kèm tên các tiêu đề Shorts tìm được (không có số).
- Chưa xem video nào. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1: The Building Box có bản mới bùng nổ.** [How A Hole In Your Backyard Becomes A Shark Lagoon You Can Sit Inside](https://www.youtube.com/shorts/hVFO8i8eWDM) đạt **2.118.923 view trong 15 giờ = 12,9× trung vị, ~52× sub**. Bản [Shark Reef → Lazy River](https://www.youtube.com/shorts/QVEctDyeNF0) **tăng tốc**: 2,95M, +798K/24 giờ (hôm qua +580K).
2. **X-S1: Mildly Elsewhere "Glacier".** [He Fell 70 Feet Into a Glacier Getting Water for Coffee](https://www.youtube.com/shorts/tUldp_qkusM) đạt **2.715.925 view (+2,30M/24 giờ) = 19,5× trung vị**. "Spitfire" đạt 5,37M (+1,81M, đang giảm tốc).
3. **X-S1: kênh cũ, nhỏ, view ≫ sub.** **Its Built Different** (lập 03/2023, 6,82K sub): [Why You Should Turn 3D Printer Supports Off](https://www.youtube.com/shorts/saWpNrzqsDE) đạt **1,79M / 5 ngày ≈ 263× sub**; [What Robots Found Behind the Great Pyramid's Secret Door](https://www.youtube.com/shorts/Py7cAnq-pe8) đạt **1,23M / 2 ngày ≈ 181× sub**. Từ đây có 2 trend mới: S13, S14.
4. **MC-S1: S10 "chọn ô an toàn" lên hot.** Mega Cascade có 4 Short ≥2× trong 3 ngày, và đã thấy kênh khác dùng cùng khung.
5. **MC-S1: Yam** [Only One Steve Fits In The Chest!](https://www.youtube.com/shorts/9KjIgDtLf6Q) đạt **368K / 21 giờ = 8,2×** (luật A).
6. **MC-S2: S10 "At Every Viscosity" đang lan rất nhanh** (≥7 Short của các kênh khác tuần này). Hai khung S8 và S9 (meme planets) đã bị chép đồng loạt, bản mới chỉ 0,2–0,7× → **declining**.

**Trend mới:** MC-L1 S11 (nơi cô lập đang di chuyển, không được dừng) · MC-L2 S16 (kinh dị Giáng sinh, theo mùa) · X-S1 S13 (mẹo chế tạo/in 3D) · X-S1 S14 ("What Robots Found Behind…"). Tất cả đều ở mức watching.
**Trend lên:** MC-S1 S10 → hot · MC-S2 S10 → hot.
**Trend xuống:** MC-S1 S9 → watching · MC-S2 S8 → declining · MC-S2 S9 → declining.
**Hết hạn:** không có (MC-L1 S8, MC-L2 S6/S12, MC-S1 S8 mới vắng 2 vòng).
**Đối thủ mới (luật B):** **không kênh nào đạt chuẩn.** Ứng viên gần nhất: **TOONIX 3D** (X-S1, lập **17/12/2026**, xác minh qua About; 182 sub; 12 video; 351K view kênh). Video [How to Build a Bridge Over a River](https://www.youtube.com/shorts/PQmgUiAXyng) đạt 332K / 4 ngày ≈ 1.800× sub, nhưng kênh có 0/2 Short ≥1M. **Chưa thêm vào watchlist** vì chưa kiểm tra 10 tiêu đề mới nhất và thumbnail (bài học 14/11) và đã hết ngân sách tải trang. Its Built Different cũng **chưa thêm**, vì chưa đọc được handle (@) mà watchlist bắt buộc. Cả hai được ưu tiên vòng sau. Hôm qua không có role `new` nào để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 23/12 (OBSERVED, +24 giờ):**
| Video | 24/12 | Tăng | × trung vị |
|---|---|---|---|
| [Forge Labs — Who Can Survive Alaska the Longest in ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 2.217.931 | +212K (giảm tốc) | 0,6× |
| aCookieGod — Minecraft But Health = Mob Size | 574.988 | +31K | 0,5× |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 225.427 | +68K | 0,7× |
| McDoubleAA — I Collected EVERY Item in Hardcore | 222.785 | +32K | 0,5× |
| Tomatikk — Gas Station in Infinite Corn | 897.039 | +23K | 3,4× (ra khỏi cửa sổ 15 ngày) |

**Bùng nổ (C), tìm kiếm "this week":** Doobly "100 Days as [nhân vật bên thứ ba]" 964K / 2 ngày (IP của người khác, ta không làm) · Bionic "100 Days on a [IP] SMP" 794K / 3 ngày · **Ryguy v2 [100 Days as a MANTIS SHRIMP](https://www.youtube.com/watch?v=pndiMImMBy8) 717K / 5 ngày** · **LegitExplainer [60 Days Living on a Train That Can Never Stop in a Zombie Apocalypse](https://www.youtube.com/watch?v=TeKBoE_m5dk) 333K / 4 ngày** · ShadowMech "100 Days Stranded in a HAUNTED HOLIDAY" 279K / 3 ngày. Tuần này không có video dài ≥1M nào trong 2 từ khoá này.

**Vì sao thắng / bản lề (INFERRED):**
- **"Mantis Shrimp"**: vai trò là một sinh vật có thật nhưng lạ (S2). Tiêu đề đã chứa sẵn bộ kỹ năng và luật chơi. Ta làm bằng sinh vật hoặc vai trò gốc.
- **"Train That Can Never Stop" (S11 mới)**: nơi cô lập đang di chuyển, kèm luật cứng ngay trong tiêu đề. Đây là bước kế tiếp của L4 "nơi cô lập làm đồng hồ".

**Đối thủ mới (B):** không có. Trang tìm kiếm chỉ ra kênh đã lớn.
**Trend:** S2 hot · S3 hot · S5 hot (giảm tốc) · S4 watching · **S11 mới (watching)** · S8 vắng 2 vòng.

**Ý tưởng gốc:**
1. **"I Survived 100 Days on a Train That Can Never Stop (Frozen World)"**: S11 + S3. Mỗi toa là một biome hoặc một mối đe doạ. Ta dùng thế giới gốc, không dùng zombie của ai.
2. **"I Survived 100 Days on a Lighthouse That Sinks One Block Every Day"**: giữ từ hôm qua (S3 + đồng hồ đếm ngược).
3. **"Who Can Survive the Alaskan Winter the Longest? (3 original survivors)"**: S5 + S4. Lưu ý Forge Labs đang giảm tốc, nên phải ra sớm.

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 23/12 (OBSERVED, +24 giờ):**
| Video | 24/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| [Swayle — Minecraft's Sea Eater Mod Is TERRIFYING...](https://www.youtube.com/watch?v=UpzAMxKijhA) | 484.465 / 36 giờ | **+273K** | 0,7× | — |
| Swayle — NEW Fallen Angel Mod | 1.424.138 | +33K | 2,2× | — |
| Swayle — I Can't Believe This Horror Mod Actually Exists... | 1.121.097 | +27K | 1,8× | — |
| [Covey — teaser Short "Full video 👇"](https://www.youtube.com/shorts/4AgP719pNXs) | **914.206** | +72K | 7,2× | ~14× |
| Covey — CRAWLING (FULL MOVIE) | 1.203.759 | +17K | 4,6× | ~19× |
| Daniel Krafft — Custom Bosses [FULL MOVIE] | 814.800 | +26K | 0,8× | — |
| Syllo — OPIUM.jar [FULL MOVIE] | 65.879 | +8,7K | 0,4× | — |

**Bùng nổ (C), tìm kiếm:** [Vivilly — Minecraft's MANNEQUIN Horror Mod is TERRIFYING...](https://www.youtube.com/watch?v=Q89F7RK0JEk) 427K / 4 ngày (kênh 1,93M sub) · 8-BitRyan "Probably the scariest Minecraft mod I have played.." 429K / 6 ngày · Daiazone "Is This Still The Best Horror Mod?" 403K / 3 ngày · Protagnst "Best ARG Horror Mod" 293K / 3 ngày (gần 3 giờ). Các bản mod Giáng sinh (Tom, Burps) đạt 30–40K / 1 ngày.

**Vì sao thắng / bản lề (INFERRED):**
- **"[Thực thể] Mod Is TERRIFYING"** (S10) đang thắng ở ≥3 kênh lớn. Thực thể là **một đồ vật quen bị làm sai** (ma-nơ-canh) hoặc **một sinh vật biển khổng lồ**. Bản lề: thực thể gốc của ta là một đồ vật trong nhà (ví dụ tượng gỗ trong làng) có luật chơi rõ (L4).
- **Teaser Short** (S15): Covey vẫn tăng ở ngày 7,8 (+72K). Các kênh khác đã dùng chữ "(Full Video Now On YT)". Mỗi tập dài của ta phải có sẵn 1–2 Short teaser.

**Đối thủ mới (B):** không có. Swaylemc (218K sub) là kênh cũ từ 03/2024 (About), có vẻ là kênh phụ của Swayle (INFERRED).
**Trend:** S10 hot · S15 hot · S11, S13 watching · S2, S14 declining · **S16 mới (Giáng sinh, watching, theo mùa)** · S6, S12 vắng 2 vòng.

**Ý tưởng gốc:**
1. **"Something Is Standing Still in the Village Square..."**: thực thể gốc trông như tượng, chỉ di chuyển khi người chơi quay đi. Kèm 2 Short teaser "Full video 👇" (S10 + S15 + L4).
2. **"The Thing in the Deep Water Is TERRIFYING"**: thực thể biển gốc (giữ từ hôm qua; Sea Eater +273K/24 giờ chứng minh khung biển khổng lồ).
3. Short teaser: **"Don't look away from it 👇 Full video"**, cắt từ tập 1.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 23/12 (OBSERVED, +24 giờ):**
| Video | 24/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| [Yam — Only One Steve Fits In The Chest!](https://www.youtube.com/shorts/9KjIgDtLf6Q) | **367.684 / 21 giờ** | mới | **8,2×** | 2,8× |
| Yam — Which Steve Makes It Into The Box? | 45.688 / 29 giờ | mới | 0,7× | — |
| Yam — Which Steve Fits On The Bed? / Chair / Gap | 751K / 478K / 394K | +4K / +17K / +21K | — | — |
| [Mega Cascade — 10 Mobs, 1 Safe Color... Who Survives?](https://www.youtube.com/shorts/pu7MloXttG8) | 232.797 | +33K | 7,7× | ~37× |
| [Mega Cascade — Left or Right? … Glass Bridge](https://www.youtube.com/shorts/z06SHGFnxR0) | 115.664 | +47K | 3,8× | ~18× |
| [Mega Cascade — Which Hole Is REAL? Can You Get 5/5? Christmas Dropper](https://www.youtube.com/shorts/MNxc0cslWDo) | 61.033 / 20 giờ | mới | 2,0× | ~10× |
| Mega Cascade — The Floor Is a Giant CREEPER! Who Reaches the Eyes? | 59.994 / 36 giờ | mới | 2,0× | ~9× |
| Mochi — Who can build the best house in 10 seconds? | 478.494 | +8K (chững) | 9,8× | 53× |
| HamsterWorker — [phim] BUILD BATTLE | 90.215 | +44K | 0,5× | — |

**Cross-signal (Gargamel, watchlist MC-S2):** "Teddy Bear" 2,32M (+196K), "Mom Made of Stone" 2,16M (+100K). Cả 6 Short mới ngày 23/12 chỉ 16–38K → kênh đang nguội. **S9 → watching.**

**Vì sao thắng / bản lề (INFERRED):**
- **Mega Cascade (S10)**: mỗi Short là một **trò đoán của khán giả** (màu nào, hố nào, trái hay phải, "Can You Get 5/5?"). Chữ "5/5" biến Short thành một bài kiểm tra, nên người xem xem lại và bình luận điểm. **Bản lề:** dàn nhân vật gốc của Lab, mỗi Short có 5 lượt đoán liên tiếp và đếm điểm trên màn hình.
- **Yam "Only One … Fits In The Chest"**: vẫn thắng khi vật chứa là đồ quen và tiêu đề hứa chỉ một người lọt. Bản "Makes It Into The Box" thua (0,7×) vì tiêu đề lặp khung cũ.

**Đối thủ mới (B):** không có (Shorts tìm được không có số view trong trang).
**Trend:** **S10 → hot** · S1 hot (không có bản thắng mới) · S7 hot · **S9 → watching** · S8 vắng 2 vòng.

**Ý tưởng gốc:**
1. **"Which Door Is SAFE? Can You Get 5/5?"**: S10, 5 cửa liên tiếp, nhân vật gốc lần lượt chọn, khán giả tự chấm điểm.
2. **"5 Friends, 1 Safe Color... Who Makes It?"**: giữ từ hôm qua, nay đã có thêm bằng chứng.
3. **"Only One Friend Fits In The Mailbox!"**: S7, vật chứa quen và nhỏ.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 23/12 (OBSERVED, +24 giờ):**
| Video | 24/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| [ArtikAnimates — Can Any Wheel Climb Stairs Without Spilling …?](https://www.youtube.com/shorts/3VASzqDizkU) | 1.887.498 | +50K | 25× | ~123× |
| [CuBerry — Which Meme Planet Will Destroy All Zombies?](https://www.youtube.com/shorts/FuV1SQaEp-M) | 1.551.239 | +141K | 8,4× | ~56× |
| [3D Animation Blender — Neutron Star vs Every Size Steve!](https://www.youtube.com/shorts/Od24yZkbaDI) | 164.925 | **+55K** | **7,8×** | — |
| ArtikAnimates — Can a Square Wheel Roll Without Spilling …? | 168.647 / 48 giờ | +43K | 2,3× | ~11× |
| ArtikAnimates — When Does [nhân vật của họ] Become a Saw? | 276.268 | +32K | 3,7× | ~18× |
| Blendverse — Building Steve at Every Viscosity | 206.624 | +28K | 1,1× | ~6× |
| CuBerry — How Many Shovels Will Destroy Giant Steve? | 176.596 | +93K | 0,9× | — |
| CuBerry — Which Meme Planet Will Destroy Giant [creator]? | 134.143 / 15 giờ | mới | 0,7× | — |
| TeardownTown — How many Meme Planets will Destroy Giant Steve??? | 90.959 / 16 giờ | mới | 0,7× | — |
| Voxelizer — 1 to 30000 Swords VS Giant Zombie | 62.774 / 27 giờ | mới | 0,2× | ~67× |

**Tìm kiếm "this week" (không có số view Shorts):** ≥7 Short "at Every Viscosity" của kênh khác (Alex, Villager, Skeleton, Zombie, Creeper) và "Building Minecraft Steve With Different Physics".

**Vì sao thắng / bản lề (INFERRED):**
- **Meme planets (S9) và "How many X destroy" (S8)** bị 3 kênh chép trong 48 giờ, và bản mới đều thua (0,2–0,7×). Đây là ví dụ rõ: khi một khung có ≥3 kênh copy thì lợi thế đã hết. **Ta không làm S8/S9 nữa.**
- **Viscosity (S10)** đang ở giai đoạn copy hàng loạt. Nếu làm, phải ra trong 2–3 ngày và đổi biến: **mascot gốc + vật liệu khác** (mật ong, cát, kẹo dẻo), không dùng Steve.
- **Neutron Star (S5)** vẫn tăng ở ngày 2. Khung "vật thể vũ trụ cực đoan × mọi cỡ" là mới, ít người chép.

**Đối thủ mới (B):** không có.
**Trend:** S5 hot · S6 hot · **S10 → hot (đang có làn sóng chép)** · S1 watching · S2 declining · **S8 → declining** · **S9 → declining**.

**Ý tưởng gốc:**
1. **"Black Hole vs Every Size [Mascot] (Tiny to Colossal)"**: S5, ưu tiên số 1.
2. **"Building [Mascot] at Every Stickiness (Water → Honey → Caramel)"**: S10 đổi biến, mascot gốc, Blender fluid.
3. **"Can a Jelly Cube Climb Stairs Without Losing Its Shape?"**: S6 đổi câu hỏi.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 23/12 (OBSERVED, +24 giờ):**
| Video | 24/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| Zack D. Films — Why Santa Stopped Eating Cookies | 8.781.688 | +1,73M | 3,5× | — |
| Zack D. Films — Why Airplane Bathrooms Have Ashtrays | 6.882.719 | 13 giờ | 2,7× | — |
| [Mildly Elsewhere — She Rode a Spitfire's Tail…](https://www.youtube.com/shorts/sDJ_EYiRIP8) | 5.372.461 | +1,81M (giảm tốc) | 38,5× | ~43× |
| [The Building Box — Shark Reef → Lazy River](https://www.youtube.com/shorts/QVEctDyeNF0) | **2.952.706** | **+798K (tăng tốc)** | 18× | ~73× |
| [Mildly Elsewhere — He Fell 70 Feet Into a Glacier…](https://www.youtube.com/shorts/tUldp_qkusM) | **2.715.925** | **+2,30M** | **19,5×** | ~22× |
| [The Building Box — Hole In Your Backyard → Shark Lagoon You Can Sit Inside](https://www.youtube.com/shorts/hVFO8i8eWDM) | **2.118.923** | **15 giờ** | **12,9×** | ~52× |
| The Building Box — Lazy Friend → Lazy River | 1.674.164 | +347K | 10,2× | ~41× |
| [Exploded Works — How AI Actually Works (dài)](https://www.youtube.com/watch?v=OkzLRwFWHAQ) | 1.398.299 | +104K | 10,5× | ~45× |
| [Mildly Elsewhere — He Buried His Brand-New Truck to Save It From a Wildfire](https://www.youtube.com/shorts/TNg3ZsJPTAA) | 665.098 | 21 giờ | 4,8× | ~5× |
| The Building Box — Taxi → Underwater City | 637.426 | +80K (giảm tốc) | 3,9× | ~16× |
| Fault Lines Official — He Reclined His Seat | 33.086 | 15 giờ | **96×** (trung vị Short của kênh 638) | 3× |

**Ngoài watchlist (tìm kiếm + About + RSS):**
- **Its Built Different** (UCWmLxJGKqO-PS4McEBT7S2A, lập 10/03/2023, 6,82K sub, 23 video, 4,30M view kênh): Supports Off **1,79M / 5 ngày**, Pyramid Door **1,23M / 2 ngày**, Woodworking Trick 637K / 4 ngày. Đây là kênh cũ, không tính luật B, nhưng là "đối thủ cũ view ≫ sub, bùng nổ 5 ngày đầu". Đa số 15 tiêu đề mới nhất là Short #3danimation giải thích kỹ thuật. **Chưa thêm vào watchlist** (thiếu handle, chưa xem thumbnail).
- **TOONIX 3D** (lập 17/12/2026): "How to Build a Bridge Over a River" 332K / 4 ngày. Ứng viên luật B, chưa đạt chuẩn.
- **Tenda** (552K sub, kênh cũ) chép khung Building Box: "How a Trench Becomes a Castle Moat" 58K / 1 ngày.

**Vì sao thắng / bản lề (INFERRED):**
- **Building Box "Shark Lagoon You Can Sit Inside"**: thêm một sinh vật sống (cá mập) và **vị trí của người xem bên trong công trình** ("sit inside"). Lời hứa trải nghiệm thắng lời hứa công trình. **Bản lề:** "How a Hole in Your Yard Becomes an Aquarium Room You Can Sleep In", kèm mặt cắt 3D kính chịu áp lực nước.
- **Mildly Elsewhere / Fault Lines (S11/S6)**: "một người + hành động phi lý nhỏ + nơi cực đoan". Fault Lines (kênh tai nạn dài, 11K sub) vừa chuyển sang khung này và đạt 96× trung vị Short của kênh ngay lần đầu. Khung đang lan.
- **Its Built Different (S13/S14)**: lời hứa "làm ngược thói quen thì kết quả tốt hơn" cho khán giả maker, và chuyện khám phá có thật ở nơi nổi tiếng. Cả hai đều là **vật thật với 3D cắt lớp**, đúng năng lực của ta.

**Đối thủ mới (B):** không đạt chuẩn. Ứng viên TOONIX 3D (xem trên).
**Trend:** S3, S5, S6, S11 hot · S12 watching · S1 declining · **S13 mới, S14 mới (watching)**.

**Ý tưởng gốc:**
1. **"How a Hole in Your Yard Becomes an Aquarium Bedroom (and Why the Glass Doesn't Break)"**: S5 + S3, dẫn sang kênh dài.
2. **"Why Bricklayers Leave This Tiny Gap (3D)"**: S13, vật đời thường, mặt cắt giãn nở nhiệt.
3. **"He Lay Flat on the Ice to Save a Dog — Here's the Physics"**: S6/S11, giữ từ hôm qua.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** để vòng sau chạy được API. Đã 20 vòng phải dùng đường dự phòng. Luật B (ngày tạo kênh hàng loạt) và số view Shorts trong luật C chỉ đo được bằng `search.list` + `videos.list`.
- Vòng sau (đường dự phòng): ưu tiên kiểm tra TOONIX 3D và Its Built Different (10 tiêu đề, thumbnail, handle) rồi thêm vào watchlist X-S1.
