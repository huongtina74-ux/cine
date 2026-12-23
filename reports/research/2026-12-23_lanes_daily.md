# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 23/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (RSS kênh công khai YouTube, 23/12/2026 ~11:49–11:51 UTC = 18:50 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-23/`:
- `channel_summary.csv`: 62/62 kênh watchlist (không còn 503).
- `key_videos.csv`: 210 dòng (video ≤15 ngày có ≥40K view hoặc ≥2× trung vị, cộng video đã theo dõi 22/12), kèm `delta_24h` (so với vòng tối 22/12) và `delta_30h` (so với vòng sáng 22/12).

## 0. Nguồn dữ liệu và giới hạn hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 19 liên tiếp).** PC online, nhưng Blender/MCP đang tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không đụng key.
- **Algrow: không thử** (các vòng trước đều 401).
- **Dự phòng: RSS công khai** qua built-in browser. **62/62 kênh có dữ liệu.**
- **Khoảng đo: đúng ~24 giờ** so với vòng tối 22/12 (~11:49 UTC) → các số "+X/24 giờ" là **tăng trưởng 24 giờ thật**. Video chỉ có ở vòng sáng 22/12 thì ghi "+X/30 giờ".
- **Tải trang: 125** (1 mở trang + 124 lần lấy RSS). **Vượt giới hạn ≤80** vì vòng lặp RSS đầu tiên bị lỗi phân tích XML (trả về rỗng), phải chạy lại cả 62 feed. Để không vượt thêm, **hôm nay không mở trang tìm kiếm hay About**.
- **Hệ quả:** **luật B (đối thủ mới) và luật C bằng từ khoá KHÔNG làm được vòng này.** Luật C chỉ dựa vào video ≤15 ngày trong watchlist.
- Chưa xem video nào. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu. Tên nhân vật/thương hiệu của bên thứ ba trong tiêu đề được thay bằng [placeholder] trong CSV.

## Tín hiệu mạnh nhất vòng này

1. **X-S1 — Mildly Elsewhere "Spitfire" đang tăng tốc.** [She Rode a Spitfire's Tail Without the Pilot Knowing](https://www.youtube.com/shorts/sDJ_EYiRIP8): **3.561.885 view, +2.519.332/24 giờ, = 49,8× trung vị, ~28× sub**. Đây là video tăng nhanh nhất trong cả watchlist (trừ kênh 30M sub Zack D. Films). Short mới [He Fell 70 Feet Into a Glacier Getting Water for Coffee](https://www.youtube.com/shorts/tUldp_qkusM) đạt **419K trong 8 giờ = 5,9×**.
2. **X-S1 — The Building Box tiếp tục thắng.** [How A Shark Reef Becomes A Lazy River](https://www.youtube.com/shorts/QVEctDyeNF0) đạt **2.154.413 (+580K/24 giờ, ~53× sub)**. Bản mới [How A Taxi In Your Pool Becomes An Underwater City In Your Backyard](https://www.youtube.com/shorts/1uCfD-oiGnk) đạt **557K trong 35 giờ (+364K/24 giờ) = 5×**.
3. **MC-S1 — trend mới S10, "chọn ô an toàn".** Mega Cascade [10 Mobs, 1 Safe Color... Who Survives?](https://www.youtube.com/shorts/pu7MloXttG8) đạt **199.772 view trong 31 giờ = 8,1× trung vị, ~32× sub**. Cùng kênh, [Left or Right? Which Mob Crosses the Lava? (Glass Bridge)](https://www.youtube.com/shorts/z06SHGFnxR0) đạt 69K trong 23 giờ = 2,8×.
4. **MC-S1/S2 — kịch gia đình Gargamel vẫn tăng.** [The Teddy Bear on the Shelf Has a Blinking Red Eye](https://www.youtube.com/shorts/GLeZNPshyGA) đạt **2.128.286 (+287K/24 giờ) = 27,8× trung vị, ~91× sub**.
5. **MC-L1 — Forge Labs Alaska vượt 2M.** [Who Can Survive Alaska the Longest in ULTRA REALISTIC Minecraft?](https://www.youtube.com/watch?v=vjpC417t0Xo) đạt **2.005.499 (+292K/24 giờ)**.
6. **MC-L2 — Short teaser của Covey vẫn tăng ở ngày 6,8.** [Full video 😅👇](https://www.youtube.com/shorts/4AgP719pNXs) đạt **841.805 (+92K/24 giờ, ~13× sub)** → S15 lên **hot**.

**Trend mới:** MC-S1 S10 ("chọn ô an toàn" / loại trừ) · X-S1 S12 ("How [X] Was Invented", watching).
**Trend lên:** MC-L2 S15 → hot · X-S1 S11 sống lại (hot) · MC-L2 S14 → declining.
**Trend hết hạn (3 vòng không thấy):** MC-S1 S5, MC-S1 S6, MC-S2 S4, MC-S2 S7, MC-L1 S10.
**Đối thủ mới (luật B):** không làm được (không có tìm kiếm/About). Không có role `new` từ hôm qua để nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 22/12 tối (OBSERVED, +24 giờ):**
| Video | 23/12 | Tăng | × trung vị | Ghi chú (INFERRED) |
|---|---|---|---|---|
| [Forge Labs — Who Can Survive Alaska the Longest in ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | **2.005.499** / 93 giờ | +292K | 0,6× | tăng đều, kênh lớn |
| aCookieGod — Minecraft But Health = Mob Size | 543.759 / 5 ngày | +42K/30 giờ | 0,4× | không phải 100 Days |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 157.131 / 48 giờ | +72K | 0,5× | tăng đều, dưới trung vị |
| SirCloaked — Something On My Farm Wants Revenge… | 296.816 | +9,5K | 0,2× | yếu |
| Tomatikk — Gas Station in Infinite Corn | 874.204 / 19,5 ngày | — | 2,8× | ra khỏi cửa sổ 15 ngày |
| Nobody Gets In — Face Paint… Then It Rains (Short) | 238.346 | +4K/30 giờ | 7,5× | đã chững |

**Video vượt trội (A):** không có video mới vượt trội trong 24 giờ. Short "Face Paint" (7,5×) đã chững.
**Bùng nổ (C):** chỉ Forge Labs (kênh lớn) ≥1M. Không tìm bằng từ khoá vòng này.
**Đối thủ mới (B):** không làm được.
**Trend:** S5 (Alaska) giữ hot · S4 (ULTRA REALISTIC) watching · S3 hot (DAM tăng đều) · S2, S8 không có dữ liệu mới (cần tìm kiếm) · **S10 expired**.

**Ý tưởng gốc (giữ thứ tự ưu tiên):**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (S3 + đồng hồ đếm ngược).
2. **Who Can Survive the Alaskan Winter the Longest? (3 original survivors)**: mỗi đêm loại một người (S5 + S4). Forge Labs đã vượt 2M, chứng minh khung này ăn với khán giả lớn.
3. **I Survived 100 Days Inside a Frozen Dam That's About to Burst** (S3 + công trình bỏ hoang + đồng hồ).

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 22/12 tối (OBSERVED, +24 giờ):**
| Video | 23/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| Swayle — NEW Fallen Angel Mod | 1.391.093 | — | 2,2× | — |
| Covey — CRAWLING (FULL MOVIE) | 1.186.727 | — | 4,6× | — |
| [Swayle — I Can't Believe This Horror Mod Actually Exists...](https://www.youtube.com/watch?v=Ng6qoVYVtKQ) | 1.094.392 | +42K | 1,7× | — |
| [Covey — "Full video 😅👇" (Short)](https://www.youtube.com/shorts/4AgP719pNXs) | **841.805** | **+92K** | 6,7× | ~13× |
| Daniel Krafft — Custom Bosses [FULL MOVIE] | 788.809 | — | 0,7× | — |
| Nefloq — Arachnophobia | 254.798 | +16K/30 giờ | 3,2× | ~4× |
| [Swayle — Minecraft's Sea Eater Mod Is TERRIFYING...](https://www.youtube.com/watch?v=UpzAMxKijhA) | 211.946 / 12 giờ | mới | 0,3× | — |
| Dooy — Horror Minecraft, But Drops Are OP Guns! | 146.208 | +7K | 6,0× | ~12× |
| Syllo — OPIUM.jar [FULL MOVIE] | 57.189 / 82 giờ | +17K | 0,3× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **Covey teaser vẫn tăng ở ngày 6,8.** Một Short dọc lấy khoảnh khắc đáng sợ nhất, chữ "Full video 👇", nuôi FULL MOVIE. Đây là cách rẻ nhất để mỗi tập dài của ta có thêm một nguồn view. **S15 → hot.**
- **Swayle "Sea Eater" đạt 212K trong 12 giờ.** Thực thể biển khổng lồ cộng "TERRIFYING" (S10). Cần đo lại vòng sau xem có thành outlier không.
- Syllo FULL MOVIE yếu (0,3×). Series "Something + nơi" (S2) tiếp tục declining.

**Đối thủ mới (B):** không làm được. Novorions (528 sub) "Parallel Stalker 7.6.6" 46K, vẫn ~88× sub, đáng theo dõi.
**Trend:** S10 hot · **S15 → hot** · S11 watching · S13 watching · **S14 → declining** · S2 declining · S6, S12 chưa có dữ liệu mới.

**Ý tưởng gốc:**
1. **"Something Lives Under My Frozen Lake..."**: thực thể gốc dưới băng, đi kèm 2 Short teaser "Full video 👇" (S15 + S10).
2. **"The Thing in the Deep Water Is TERRIFYING"**: thực thể biển gốc, tận dụng tín hiệu "Sea Eater". Chỉ học khung "sinh vật biển khổng lồ", không chép thiết kế.
3. Short teaser: **"It only moves when the lights go out 👇 Full video"**, cắt từ tập dài.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 22/12 tối (OBSERVED, +24 giờ):**
| Video | 23/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| HamsterWorker — BURGER BUILD BATTLE | 2.457.291 | — | 19,1× | — |
| Mochi & Pals — Which underground house survives? | 1.200.121 | +5K/30 giờ | 15,6× | 132× |
| [Yam — Which Steve Fits On The Bed?](https://www.youtube.com/shorts/kIR0X1bFewI) | 746.879 | +10K | 14,7× | 5,7× |
| [Mochi & Pals — Who can build the best house in 10 seconds?](https://www.youtube.com/shorts/vqRZyfmPN-Y) | **470.186** / 49 giờ | +56K | 6,1× | 52× |
| [Yam — Which Steve Fits On The Chair?](https://www.youtube.com/shorts/K0Qcbh1gz-c) | 461.669 | +48K | 9,1× | 3,5× |
| Yam — Which Steve Fits Through The Gap? | 373.406 | +20K | 7,3× | 2,9× |
| [Mega Cascade — 10 Mobs, 1 Safe Color... Who Survives?](https://www.youtube.com/shorts/pu7MloXttG8) | **199.772 / 31 giờ** | mới | **8,1×** | ~32× |
| [Mega Cascade — Left or Right? Which Mob Crosses the Lava? (Glass Bridge)](https://www.youtube.com/shorts/z06SHGFnxR0) | 69.074 / 23 giờ | mới | 2,8× | ~11× |
| HamsterWorker — các bản IP/meme mới (phim, sói, meme) | 40–47K | mới | 0,2× | — |

**Cross-signal (Gargamel Land, trong watchlist MC-S2):** [The Teddy Bear on the Shelf Has a Blinking Red Eye](https://www.youtube.com/shorts/GLeZNPshyGA) **2,13M (+287K/24 giờ)**; [One Angry Bedtime and a Mom Made of Stone](https://www.youtube.com/shorts/DotN5x3f_NE) 2,06M. Các bản Giáng sinh mới của kênh chỉ 41–133K.

**Vì sao thắng / bản lề (INFERRED):**
- **Mega Cascade (S10 mới):** người xem **tự đoán** (trái hay phải, màu nào an toàn) trước khi thấy kết quả. Nhiều nhân vật cùng chơi nên trong một Short có nhiều lần bị loại. Khung "đoán rồi xem" giữ người xem đến giây cuối. **Bản lề:** dàn nhân vật gốc của Lab đứng trên ô màu hoặc cầu kính, mỗi nhân vật có tính cách riêng (đứa liều, đứa nhát). Không dùng tên hay thiết kế của gameshow có thật.
- **"Which Steve Fits" đang giảm tốc** (bản Bed +10K, bản Chair +48K). Hai bản mới cùng khung ("Lands In The Box", "Hide Behind Pillar") chỉ 0,6–1,8× → khung bắt đầu mỏi sau ~4 ngày.
- **Mochi "10 seconds"** giảm tốc ở ngày 2 như mọi tập Mochi, nhưng vẫn là tập tốt nhất của kênh tuần này.

**Đối thủ mới (B):** không làm được.
**Trend:** S1 hot · S7 hot (đang giảm tốc) · S9 hot · S8 watching · **S10 mới (watching)** · **S5, S6 expired**.

**Ý tưởng gốc:**
1. **"5 Friends, 1 Safe Color... Who Makes It?"**: S10, dàn nhân vật gốc, 8–10 giây, màu đổi theo nhịp.
2. **"Left or Right? Which Friend Crosses the Ice Bridge?"**: S10 + mùa đông, ô băng nứt.
3. **"Who can build the best Christmas tree in 10 seconds?"**: S1 + giới hạn thời gian. Phải đăng trước 25/12 thì mới kịp mùa.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 22/12 tối (OBSERVED, +24 giờ):**
| Video | 23/12 | Tăng | × trung vị | × sub |
|---|---|---|---|---|
| Craft Lab3D — Wood Factory | 7.533.589 / 27 ngày | — | 59,7× | — |
| Voxelizer — 1 to 1000 Earths VS Giant Steve | 3.235.880 | +16K/30 giờ | 9,1× | — |
| CuBerry — Tiny to Colossal [người thật] VS Meme Planets | 3.143.206 | +19K | 15,5× | ~114× |
| [ArtikAnimates — Can Any Wheel Climb Stairs Without Spilling …?](https://www.youtube.com/shorts/3VASzqDizkU) | 1.837.948 | +48K | 25× | ~120× |
| Voxelizer — How many Mini Steves will destroy Giant Zombie? | 1.507.170 | +30K/30 giờ | 4,2× | — |
| [CuBerry — Which Meme Planet Will Destroy All Zombies?](https://www.youtube.com/shorts/FuV1SQaEp-M) | **1.410.500** | **+166K** | 7,0× | ~51× |
| ArtikAnimates — 0% vs 100% Soft Body (Giáng sinh) | 491.455 | +59K/30 giờ | 6,7× | ~32× |
| ArtikAnimates — When Does [nhân vật của họ] Become a Saw? | 244.507 | +42K | 3,3× | ~16× |
| Blendverse — Building Steve at Every Viscosity | 179.076 | +27K | 0,8× | — |
| ArtikAnimates — Can a Square Wheel Roll Without Spilling …? | 126.146 / 24 giờ | mới | 1,7× | ~8× |
| [3D Animation Blender — Neutron Star vs Every Size Steve! (Tiny to Colossal)](https://www.youtube.com/shorts/Od24yZkbaDI) | **110.032 / 25 giờ** | mới | **5,6×** | — |
| CuBerry — How Many Shovels…? / TeardownTown — Snowballs | 84K / 129K | mới | 0,3× / 1,2× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **"Neutron Star vs Every Size Steve":** kênh nhỏ, 5,6× trung vị trong 25 giờ. Khung Tiny→Colossal (S5) được làm mới bằng **một vật thể vũ trụ cực đoan** thay vì hành tinh thường. **Bản lề:** "Black Hole / Neutron Star vs Every Size [mascot gốc]", voxel bị hút hoặc ép dẹt theo cỡ.
- **Vũ khí thường đã bão hoà** (xẻng, cầu tuyết 0,3–1,2×). Chỉ bản có "nhân vật" (hành tinh có mặt) còn tăng.
- **ArtikAnimates:** các bản tiếp theo của "wheel" chỉ 1,7×. Chuỗi phải đổi câu hỏi ("When does it become a saw?" 3,3×) thì mới thắng tiếp.

**Đối thủ mới (B):** không làm được.
**Trend:** S5 hot · S6 hot · S8 hot (đang bão hoà) · S1, S9, S10 watching · S2 declining · **S4, S7 expired**.

**Ý tưởng gốc:**
1. **"Black Hole vs Every Size [Mascot] (Tiny to Colossal)"**: S5 + vật thể vũ trụ, voxel bị kéo dài.
2. **"Which [Mascot] Planet Destroys the Giant Golem?"**: S9 + S8, hành tinh mang mặt mascot gốc.
3. **"When Does a Jelly Cube Become a Wheel?"**: S6 đổi câu hỏi, soft body từ khối vuông dần thành tròn.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 22/12 tối (OBSERVED, +24 giờ):**
| Video | 23/12 | Tăng / tuổi | × trung vị | × sub |
|---|---|---|---|---|
| Zack D. Films — Why Santa Stopped Eating Cookies | 7.054.676 | +3,24M | 3,3× | — |
| Zack D. Films — How [game nổi tiếng] Was Invented | 6.428.450 | 22 giờ | 3,0× | — |
| [Mildly Elsewhere — She Rode a Spitfire's Tail Without the Pilot Knowing](https://www.youtube.com/shorts/sDJ_EYiRIP8) | **3.561.885** | **+2,52M** | **49,8×** | ~28× |
| [The Building Box — How A Shark Reef Becomes A Lazy River](https://www.youtube.com/shorts/QVEctDyeNF0) | **2.154.413** | +580K | 19,5× | ~53× |
| The Building Box — Hole In Your Backyard → Volcano | 1.461.092 | +103K | 13,2× | ~36× |
| The Building Box — Lazy Friend → Lazy River | 1.326.988 | +250K | 12,0× | ~33× |
| [Exploded Works — How AI Actually Works (3D Animation)](https://www.youtube.com/watch?v=OkzLRwFWHAQ) (dài) | 1.293.897 | +119K | 9,8× | ~42× |
| [The Building Box — How A Taxi In Your Pool Becomes An Underwater City In Your Backyard](https://www.youtube.com/shorts/1uCfD-oiGnk) | **557.139** / 35 giờ | +364K | 5,0× | ~14× |
| Mildly Elsewhere — Can You Stop a Sinkhole by Digging a Hole? | 440.318 | +137K | 6,2× | — |
| [Mildly Elsewhere — He Fell 70 Feet Into a Glacier Getting Water for Coffee](https://www.youtube.com/shorts/tUldp_qkusM) | **419.119 / 8 giờ** | mới | 5,9× | ~3,4× |
| Mildly Elsewhere — He Drove a Tractor Straight Into Molten Iron | 364.647 / 35 giờ | +292K | 5,1× | — |
| Mildly Elsewhere — Seattle Washed Away the Hill Around His House | 290.038 | +187K | 4,1× | — |
| Exploded Works — How Quantum Computers Actually Work | 54.793 / 23 giờ | mới | 0,3× | — |

**Vì sao thắng / bản lề (INFERRED):**
- **Mildly Elsewhere (S6/S11):** "Spitfire" tăng tốc ở ngày 2 (+2,5M/24 giờ). 5/10 Short đăng trong 48 giờ qua ≥3× trung vị. Công thức là **một người thật + một hành động phi lý trong vài giây hoặc ở nơi cực đoan**, rồi cắt lớp vật lý. Bản "Glacier… for Coffee" cho thấy chỉ cần lý do tầm thường cộng nơi cực đoan là đủ (S11 sống lại). **Bản lề:** tái dựng 3D gốc, nhân vật dựng chung chung, tập trung vào vật lý của khoảnh khắc.
- **The Building Box (S5):** đích đến "thành phố/phòng dưới nước" và "lazy river" thắng. Điểm xuất phát chế giễu người khác ("Fat Friend → Wave Pool" 80K) thua. **Ta không dùng khung chế giễu.**
- **Exploded Works (S3):** tiêu đề phẳng chỉ thắng khi chủ đề là thứ ai cũng dùng hoặc đang nóng (AI, WiFi, xăng dầu). "Quantum" và "GPS" yếu.
- **Zack D. Films "How [X] Was Invented" (S12 mới, watching):** kênh lớn, chủ đề là IP người khác. Ta chỉ học khung với đồ vật đời thường.

**Đối thủ mới (B):** không làm được.
**Trend:** S3, S5, S6 hot · **S11 hot (sống lại)** · S1 declining (chỉ thắng ở kênh tí hon) · **S12 mới (watching)**.

**Ý tưởng gốc:**
1. **"He Lay Flat on the Ice to Save a Dog — Here's the Physics"**: S6 + mùa đông, cắt lớp phân bố lực trên băng mỏng.
2. **"How a Swimming Pool Becomes an Underwater Bedroom (and How the Glass Holds)"**: S5 + S3, cắt lớp áp lực nước lên kính.
3. **"How the Escalator Was Invented (3D)"**: S12 với đồ vật đời thường. Dẫn sang kênh dài "3D history & engineering".

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** để vòng sau chạy được API. Đã 19 vòng liên tiếp phải chạy bằng đường dự phòng. Luật B (xác minh ngày tạo kênh) và luật C bằng từ khoá cần `search.list` và `channels.list`.
- Vòng này vượt giới hạn tải trang (125 > 80) vì lỗi phân tích XML ở vòng lặp đầu. Vòng sau dùng parser đã sửa (regex) nên chỉ cần 62 feed, còn ~17 trang cho tìm kiếm/About.
