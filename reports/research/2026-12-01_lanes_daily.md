# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 01/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 01/12/2026 ~11:49–11:55 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-01/`:
- `watch_resnapshot_5d.csv`: 15 video chụp lại, cách lần chụp 26/11 đúng 120 giờ. **Đây là tăng trưởng 5 ngày, không phải 24 giờ**, vì từ 27/11 đến 30/11 không có vòng chạy nào.
- `new_watch_pages.csv`: 7 video mới, số view chính xác và giờ đăng.
- `channel_tab_highlights.csv`: 46 tab kênh.
- `search_hits_long.csv`: 6 tìm kiếm long-form.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 7 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối kết nối). Vì vậy không đọc được `.env`, không gọi API, không xác minh được `publishedAt` của kênh mới.
- **Algrow: KHÔNG dùng được.** `/api/viral-videos` vẫn trả `401 auth_required`.
- **Dự phòng:** trang công khai trong trình duyệt tích hợp, tốc độ người (~2,5 giây/lượt), **đúng 80 lượt tải**:
  - 46 tab kênh; trong đó 10 tab MC-L1 tải 2 lần vì YouTube đổi sang `lockupViewModel` nên parser cũ bỏ sót, nay đã sửa;
  - 23 trang video;
  - 6 tìm kiếm;
  - 1 trang chủ.
- **Bỏ qua vì hết ngân sách lượt tải:** 11 kênh yếu hoặc không đúng ngách (3 kênh 2D, Zombie Days Diaries, Marrow, Stickvival, eskrr, Novorions, Farm Blueprint, Keelprint, TALEYE).
- **Giới hạn:**
  - Tìm kiếm Shorts vẫn không xếp theo view, nên **phần B/C của 3 ngách Shorts vẫn mù**.
  - Tab Shorts không ghi tuổi video. View trên tab là số làm tròn → ESTIMATED.

## Tín hiệu mạnh nhất vòng này (cả 5 ngách)

**X-S1:** [Mildly Elsewhere — What If You Dug a 60-Foot Pool in Your Backyard?](https://www.youtube.com/shorts/_t8anb4e8gs)
- **10.653.544 view sau 104 giờ** (63 giây; ~102K/giờ).
- ≈74× trung vị kênh, 90× sub.
- Cùng kênh còn có [He Wrapped His Cabin in Foil Before a Wildfire](https://www.youtube.com/shorts/8RoN7jxYNJM): 5.981.033 view / 119 giờ.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tín hiệu mạnh nhất:** cụm REALISTIC vẫn dẫn đầu. **S7 "One Realistic Block" có kênh thứ 4:** [Blazzy — Minecraft but One Block Gets Realistic](https://www.youtube.com/watch?v=5Ljyumvym-Y), 773.180 / 9 ngày. Các video khác cùng cụm:
- [SoyCubo — I Survived 100 Days in ULTRA REALISTIC Minecraft Hardcore](https://www.youtube.com/watch?v=Z1qSqdYr6ZU): 2.833.968 / ~17 ngày (1h50).
- aCookieGod "REAL LIFE One Block": 1.204.451 (1h10).

**Tăng trưởng 5 ngày (OBSERVED 26/11 11:52 → 01/12 11:50 UTC; xu hướng INFERRED):**
| Video | 26/11 | 01/12 | +5 ngày | TB/ngày | So với 25→26/11 |
|---|---|---|---|---|---|
| [PaYuDan — THE LOCUST Anomaly](https://www.youtube.com/watch?v=TE3HKysiFWw) | 1.576.225 | 2.451.885 | +876K | 175K | giảm tốc (232K) |
| [Dagar — REALISTIC POOL](https://www.youtube.com/watch?v=4mjsOqlzvtU) | 3.293.450 | 4.060.533 | +767K | 153K | giảm tốc (494K) |
| [Forge Labs — Appalachian](https://www.youtube.com/watch?v=3sRUyWxVeWA) | 1.590.212 | 2.267.303 | +677K | 135K | giảm tốc (226K) |
| Nacho — Every MINUTE More Realistic | 3.720.968 | 4.010.284 | +289K | 58K | — |
| TechyCraft — REALISTIC BODIES | 833.081 | 1.097.812 | +265K | 53K | — |

**Thay đổi watchlist (OBSERVED, tab kênh):**
- **LockDownLife** ra phần 2 [Can I Die In Minecraft's Safest Room? (again)](https://www.youtube.com/watch?v=nTvnkOSC1P0): 498K / 2 ngày (19 phút). Bản gốc 3,8M / 2 tuần. → S6 thấy lại.
- **Tomatikk** "Wild Savannah": 18K → 79K / 5 ngày, ≈0,3× trung vị (~270K, ESTIMATED) → tập yếu.
- **BlakeCraft** [100 Days in ULTRA REALISTIC Extraction](https://www.youtube.com/watch?v=yxiTt100f_I): 21K / 4 ngày (3h57). Chữ "REALISTIC" không tự cứu được kênh nhỏ.
- **KnightMC** "Rebuilt a Village": 16K. **McDoubleAA** "CRAZIEST Build": 91K / 3 ngày. **Day Zero:** không có video mới.

**Video vượt trội (A):** không có video watchlist mới ≤5 ngày đạt ≥2× trung vị kênh.

**Vì sao thắng (INFERRED, chỉ dựa trên tiêu đề/độ dài/số liệu):**
- "One Block Gets Realistic": ghép S7 (1 khối) với S9 (leo thang). Bản 24 phút vẫn ra 773K → khung chạy được ở nhiều độ dài.
- Ba hit lớn của tuần trước giảm tốc đều 30–70%. Đỉnh của một video 100 Days dài kéo dài khoảng 1 tuần rồi tụt.

**Bản lề:** "100 Days, but Every Day the World Gets More Realistic" (giữ từ 26/11). Bằng chứng S7×S9 hôm nay củng cố ý này.

**Đối thủ mới (B):** không có kênh nào được xác minh 0–30 ngày (không có API). Ứng viên cần kiểm phong cách và ngày tạo: Blazzy, SoyCubo, aCookieGod.
- **Ngoài ngách:** Spoke "10,000 Players Simulate WORLD WAR" 10,09M / 7 ngày. Đây là mô phỏng nhiều người chơi, không phải định dạng của ta.

**Trend:**
- **Giữ hot:** S2, S3, S4, S5, S7, S8.
- **S6:** thấy lại (watching). **S9:** watching.
- **S1:** watching (vòng 2 không thấy lại).

**Ý tưởng gốc:**
1. *I Survived 100 Days While One Block Slowly Became Real*: S7 × S9. Khối gỗ vuông → vân gỗ thật theo từng 10 ngày (Blender, vật liệu leo thang).
2. *100 Days, but Every Day the World Gets More Realistic*: bản dài 60–90 phút (giữ).
3. *I Survived 100 Days in the Safest Bunker on Earth...*: khung "an toàn tuyệt đối → bị phá dần" (S6) gắn vào phim sinh tồn gốc. Mỗi 20 ngày một lớp phòng thủ thất thủ.

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tín hiệu mạnh nhất:** [al1 — Searching For The Missing SCP](https://www.youtube.com/watch?v=_7NVTLmJvjU) **757.299 view sau 48 giờ** (23 phút; ~15,8K/giờ), khởi đầu nhanh nhất ngách.
- Mô tả video: nhân vật được *thuê* để tìm và tiêu diệt một thực thể bị lãng quên.
- SCP là vũ trụ bên thứ ba → **chỉ học công thức**. Mở **S9 mới (watching)**.

**Video watchlist (OBSERVED, tab kênh):**
| Video | View | Tuổi | Ghi chú |
|---|---|---|---|
| al1 "We Played THE UPDATED GOD MOD" | 874K | 9 ngày | 703K → 874K (S8) |
| [Nefloq — Dinosaurs Still Rule](https://www.youtube.com/watch?v=M8LAyAv1sBM) | 375K | 2 tuần | 289K → 375K |
| Nefloq "We Are No Longer at the Top of the Food Chain..." | 47K | 4 ngày | phần tiếp của S5 yếu (46 phút) |
| Syllo "Something in the Desert Is Hunting Me..." | 128K | 7 ngày | ≈0,7× trung vị |
| ENF1NITY "Something Giant Is Stalking My Base" | 12K | 2 ngày | S3 ở kênh nhỏ không ăn |
| Jemario "shiver me timbers" / "eye contact tho" | 70K / 188K | 1 / 7 ngày | ổn định ~1–1,8× |
| SirCloaked "Something On My Farm Is Hunting Me..." | 1.031.971 | 2 tuần | gần dừng |

**Ngoài watchlist (tìm kiếm, OBSERVED):** chỉ học công thức, không dùng IP/mod của họ.
- Maizen "Dinosaur Horror Mod": 4.839.494 / 3 tuần (S5).
- Junkeyy "BUNKER to Survive SCARY MYTHS": 2.552.781 / 2 tuần (S6).
- Pepper "Remade The JERRY DOG Mod": 1.192.433 / 13 ngày (S7).
- Carry Depie "My World is Getting Delete...": 3.390.739 / 3 tuần (họ S8).

**Video vượt trội (A):** chưa có video ≤5 ngày ≥2× trung vị. al1 SCP đạt 0,76× sau 2 ngày; theo tốc độ này có thể vượt 2× vào ngày 5 (INFERRED, cần chụp lại).

**Vì sao thắng (INFERRED):**
- **SCP:** nhân vật có *nhiệm vụ và hồ sơ* (được thuê đi tìm), không chỉ là nạn nhân bị săn. Cấu trúc điều tra cho người xem lý do ở lại theo từng manh mối.
- **Phần tiếp yếu:** Nefloq, ENF1NITY và tập mới của Syllo đều dưới trung vị. Lặp khung của chính mình ngay tuần sau không còn ăn.

**Bản lề:** "We Were Hired to Find [thực thể gốc]...". Thực thể có hồ sơ do ta viết, đúng L4 (luật rõ).

**Đối thủ mới (B):** không có.

**Trend:**
- **Bắt đầu:** S9 (watching).
- **Giữ hot:** S2, S3, S5, S7.
- **S6, S8:** watching. **S4:** declining.

**Ý tưởng gốc:**
1. *We Were Hired to Find What Escaped the Lighthouse...*: S9 × S2. Hồ sơ thực thể gốc, 3 manh mối, FULL MOVIE sau 3 tập.
2. *Every Night I Survive, the Stoneback Gets Closer...* (giữ; tên tạm, kiểm trùng trước).
3. *The World Keeps Rewriting Itself...* (giữ; S8 nay có 3 kênh cùng họ).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Tín hiệu mạnh nhất (A):** [Mega Cascade — Can a Giant Pig Hold On to Its Beetroot All the Way Down?](https://www.youtube.com/shorts/xmMMrL18ymI) **484K** ≈ 13× trung vị 12 Short (~36K, ESTIMATED), 77× sub.
- Đây là lần thắng thứ 2 liên tiếp của **S5 "câu hỏi dự đoán vật lý"** (sau Snow Golem 843K).
- Tuổi chưa đo; INFERRED ≤4 ngày vì kênh đăng nhiều Short mỗi ngày.

**Thay đổi (OBSERVED):**
- **Mochi & Pals đang nguội:**
  - 4 tập "Who can" mới nhất chỉ 49K–76K. "House on a cliff" 4,5K → 276K.
  - "Rocket" 521K → 597.811 (+77K / 5 ngày).
  - Trung vị 12 Short tụt còn ~100K (từ ~246K, ESTIMATED).
  - Kênh thử khung khác "Never dig straight down…" 1,7K. Sub 7,6K → 8,06K.
- **Cube Clash** chuyển sang "60 SECONDS to Build a [X]-PROOF House": EARTHQUAKE 101K, FLOOD 47K, TORNADO 11K. Đang giảm.
- **HamsterWorker:** CAKE 77K, STAR WARS 157K. Không có bản mới thắng.

**Vì sao thắng (INFERRED):** mob khổng lồ + câu hỏi có/không về vật lý → người xem đoán trước rồi xem để kiểm. Cú rơi là cao trào ở giây cuối, Short 9–15 giây nên loop tự nhiên. Ngược lại, khung "Who can" lặp tuần thứ 7 bắt đầu mỏi.

**Bản lề:** giữ dàn nhân vật gốc nhưng đổi câu hỏi sang **dự đoán kết quả vật lý** ("Who can… / Will it…?"), không chỉ "ai giỏi nhất". Kết bằng một sự kiện vật lý thật.

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts mù).

**Trend:**
- **S1:** giữ hot nhưng ghi rõ đối thủ dẫn đầu đang hụt hơi.
- **S5:** watching, thắng lần 2.
- **S2:** watching (vòng 2 không thấy lại). **S3:** declining.
- **S4:** expired (vòng 3 không thấy lại).

**Ý tưởng gốc:**
1. *Who can catch the falling giant [mascot]?* (giữ; S5 × S1).
2. *Will the giant [mascot] keep its hat all the way down?*: S5 thuần, 10–15 giây, loop.
3. *Who can build a parachute for an egg?*: thả từ tháp, kết quả vật lý ở giây cuối.

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

**Tín hiệu mạnh nhất:** [Blendverse 3D — Can it make it to the end? 🟢](https://www.youtube.com/shorts/dIWlHUtSCLQ) **1.141.198 view sau 52 giờ** (17 giây) ≈ 4,8× trung vị kênh (~236K, ESTIMATED), 35× sub → **bùng nổ 5 ngày đầu (luật A)**.
- Từ khoá: soft body / satisfying / blender, **không có Minecraft**.
- Mở **S6 mới "vật mềm vượt chướng ngại" (watching)**. S1 soft body chuyển declining → watching ở dạng mới.

**Tăng trưởng 5 ngày (OBSERVED):**
| Video | 26/11 | 01/12 | +5 ngày | TB/ngày | Xu hướng (INFERRED) |
|---|---|---|---|---|---|
| [Mars vs Every Size Steve](https://www.youtube.com/shorts/dh7igxQOUvk) | 2.362.213 | 3.452.321 | **+1,09M** | 218K | **tăng tốc** (182K) |
| VOXCRASH "Creeper → Cat" loop | 802.439 | 1.236.519 | +434K | 87K | không giảm (76K) |
| How Many Earths to Destroy Giant Steve? | 1.072.483 | 1.396.448 | +324K | 65K | giảm mạnh (274K) |

**Thay đổi khác (OBSERVED, tab Shorts):**
- **3D Animation Blender:**
  - "How Many Suns" 210K → 328K; "How Many Saturns" 36K; "Tsunami vs Giant Steve" 5,7K.
  - Khung mới "Upgrading the Wheel Until It Crushes 100 Steves!" 190K.
- **Bản chép thất bại:** Gargamel Land chép câu hỏi đếm "How Many to Balance Enderman?" chỉ 1,2K.
- **Craft Lab3D** "Steve Goes to JAIL": 1,1M (≈1,7× trung vị, không vượt trội).
- **Ender** "vs Real": 3 Short mới nhất 45K–77K → S4 hạ xuống declining.

**Vì sao thắng (INFERRED):**
- **"Can it make it to the end?":** câu hỏi có/không + đường chướng ngại → người xem cổ vũ đến giây cuối. 17 giây → loop.
- **Sửa kết luận 26/11:** câu hỏi đếm tắt nhanh. Thứ giữ view lâu là **thang kích thước + hành tinh** (Mars tăng tốc ở tuần thứ 2).

**Bản lề:** "Can [mascot gốc mềm] make it to the end?" là cầu nối với MC-S1 S5. Song song làm "[Hành tinh] vs Every Size [mascot]".

**Trend:**
- **Bắt đầu:** S6 (watching). **S1:** thấy lại ở dạng mới → watching.
- **S5:** hot (bản thang kích thước).
- **S2, S3:** watching. **S4:** declining.

**Ý tưởng gốc:**
1. *Can [mascot] make it to the end?*: soft body, 15–20 giây, đường ống/bánh răng gốc.
2. *Mars vs Every Size [mascot]*: thang kích thước (giữ).
3. *How Many Lava Buckets to Melt Giant Ice [mascot]?* (giữ, nhưng hạ ưu tiên vì câu hỏi đếm tắt nhanh).

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Tín hiệu mạnh nhất (cả 5 ngách):** Mildly Elsewhere tiếp tục thắng lớn. Sub 105K → 118K. Trung vị 12 Short ~144K (ESTIMATED).
| Video | View (OBSERVED) | Tuổi | × trung vị | Trend |
|---|---|---|---|---|
| [What If You Dug a 60-Foot Pool in Your Backyard?](https://www.youtube.com/shorts/_t8anb4e8gs) | **10.653.544** | 104 giờ | 74× | **S9 mới** |
| [He Wrapped His Cabin in Foil Before a Wildfire](https://www.youtube.com/shorts/8RoN7jxYNJM) | 5.981.033 | 119 giờ | 42× | S6 |
| [Why This Island Digs Tunnels Just for Crabs](https://www.youtube.com/shorts/SkK1hoNocQY) | 3,3M (tab) | chưa đo | ~23× | S8 → hot |
| [What Force-Feeding Does to a Duck's Liver](https://www.youtube.com/shorts/5cIBz5tByGU) | 1.844.966 | 94 giờ | 13× | **S10 mới** |
| What If You Dug a Pickleball Court Under Your House? | 170.356 | 95 giờ | 1,2× | bản chép S9 yếu |

**Tăng trưởng 5 ngày (OBSERVED):**
- **Grain Silo:** 1.888.565 → 2.474.127 (+586K, ~117K/ngày, **giảm tốc mạnh** từ 1,07M/ngày).
- **Boat/Hose:** +360K. **Oasis:** +170K.
- **Truck/Shark:** 908K → 1.104.076, vượt 1M.

**Thay đổi khác (OBSERVED):**
- **The Building Box** chuyển sang "trả đũa hàng xóm" (44K–45K) → đang nguội.
- **Exploded Works không có tab Shorts, chỉ làm long-form 10–30 phút:**
  - "How Electricity Actually Works (3D Animation)": 305K / 6 ngày (30 phút) = 19× sub.
  - Sub 11,3K → 16,4K.
  - Đây là tín hiệu cho kênh dài "3D history & engineering".
- **Tekto, Stumblework, Bureau, Robots Taught Me, Rewynd3D, The Cross Section:** đều nguội (<12K cho Short mới).

**Vì sao thắng (INFERRED, chỉ dựa trên tiêu đề + số liệu, chưa xem video):**
- **60-Foot Pool:** "What if" đặt người xem vào sân nhà mình. Con số cụ thể + rủi ro vật lý thật (áp lực nước, tường đất) → tò mò kỹ thuật. Pickleball không có rủi ro nên thua.
- **Foil Cabin:** hành động kỳ quặc trước thảm hoạ, rồi vật lý giải thích (S6). "Chặt cây thông trước mùa cháy" (65K) thua vì không có cơ chế bất ngờ.
- **Crabs:** tập quán kỹ thuật lạ của cả một cộng đồng + câu hỏi "vì sao".

**Bản lề:**
- "What If You Dug a [công trình có rủi ro + con số] in Your Backyard?"
- "He Wrapped/Filled/Buried [vật] Before the [thảm hoạ]" + cắt lớp.
- "Why This Town [tập quán kỹ thuật lạ]".

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts mù). Tìm "what if you dug" chỉ ra video dài về đào xuyên Trái Đất → chưa thấy kênh khác chép S9 (INFERRED: còn sớm, đúng thời điểm đi trước).

**Trend:**
- **Bắt đầu:** S9 và S10 (watching).
- **S8 lên hot.** Giữ hot S5, S6.
- **S1:** expired. **S2, S4:** declining. **S3, S7:** watching.
- **Rủi ro (INFERRED):** cả ngách dựa vào 1 kênh (Mildly Elsewhere). Nếu kênh đổi hướng, các trend S5–S10 cùng mất bằng chứng.

**Ý tưởng gốc:**
1. *What If You Dug a 40-Foot Well Next to Your House?*: S9. Cắt lớp mạch nước ngầm, áp lực, sụt lún.
2. *He Buried His Car in Sand Before the Hurricane*: S6. Cắt lớp neo giữ, dòng nước. Chỉ dùng cơ chế có thật.
3. *Why This Village Builds Its Houses on Stilts*: S8. Cắt lớp lũ, gió, nền đất (dẫn sang kênh dài).

---

## Thay đổi watchlist hôm nay

- **Cập nhật sub:** 42 kênh (OBSERVED 01/12).
- **Ghi chú mới:**
  - Exploded Works: xác minh long-form only.
  - Blendverse: thêm video bùng nổ.
  - Mildly Elsewhere: thêm 60-Foot Pool / Foil Cabin.
- **Không thêm kênh:** không ứng viên nào xác minh được ngày tạo 0–30 ngày. Không có role `new` từ hôm qua để chuyển sang `leader`.

## Việc cho vòng sau

1. **Mở Blender 5.2 + MCP trên PC.** Đã 7 vòng không có API. Phần B (kênh mới) không thể đạt chuẩn khi không xác minh được ngày tạo.
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp (vẫn 401).
3. Chụp lại: al1 SCP (đo xem có vượt 2× trung vị ở ngày 5), 60-Foot Pool, Foil Cabin, Blendverse "make it to the end", Mega Cascade Pig.
4. Kiểm phong cách + ngày tạo: Blazzy, SoyCubo, aCookieGod, Vivilly, DoodleSurvivals, Bunker Days.
5. Owner quyết (vẫn chờ):
   - có bỏ 3 kênh 2D và Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi 1 kênh nhưng ≥3 video thắng (áp dụng cho MC-S2 S5, MC-S1 S5, X-S1 S8).
6. Chạy mỗi ngày để có lại tăng trưởng 24 giờ thật. Lần này 5 ngày không chạy nên chỉ có trung bình 5 ngày.
