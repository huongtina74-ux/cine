# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 10/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 10/12/2026 ~11:48–11:56 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-10/`:
- `rss_watchlist.csv`: 642 video của 44 kênh, view chính xác.
- `watch_pages.csv`: 8 trang xem.
- `search_hits.csv`: kết quả đáng chú ý từ 20 lượt tìm kiếm.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 12 liên tiếp).** PC đang bật, nhưng Blender/MCP tắt (`localhost:9876` từ chối, thử 2 lần). Không đọc `.env`, không gọi API.
- **Algrow: KHÔNG dùng được** (`/api/viral-videos` vẫn `401 auth_required`).
- **Dự phòng: 80/80 lượt tải** trang công khai, ~2,3–3,5 giây/lượt.
- **Cải tiến:** dùng RSS công khai của kênh (`feeds/videos.xml?channel_id=…`). Một lượt tải cho 15 video mới nhất, view chính xác, loại Short/dài và ngày tạo kênh. Nhờ vậy quét được **41/57 kênh watchlist** (các vòng trước chỉ ~10 kênh).
- **Giới hạn:**
  - 16 kênh ngủ đông/lệch ngách chưa đọc vòng này.
  - "Trung vị" = trung vị các video **cùng định dạng khác** trong 15 video mới nhất, không phải cả đời kênh. Cách tính này khác 09/12 nên bội số không so trực tiếp được.
  - Số sub lấy từ watchlist (09/12 hoặc cũ hơn).
  - Chưa xem video nào. Mọi "vì sao thắng" là INFERRED từ tiêu đề và số liệu.
- Cách vòng trước ~24 giờ → "+X/24 giờ" là tăng trưởng thật (OBSERVED).

## Tín hiệu mạnh nhất vòng này

1. **MC-L2: tìm thấy kênh mẫu đúng ngách nhất — [Covey](https://www.youtube.com/@justcovey)** (64,6K sub, tạo 22/06/2026). Cả kênh là một series "Something is [động từ]ING…": [OBSESSED With You](https://www.youtube.com/watch?v=f84LTcIIN7s) 1,15M, [CRAWLING Through Your Hallways](https://www.youtube.com/watch?v=2DkW7LIRmoU) 910K. [Bản FULL MOVIE](https://www.youtube.com/watch?v=25TzBSO4-88) đạt **436K / 4,7 ngày = 6,8× sub**.
2. **MC-S2: phá huỷ voxel làm được bằng Blender.** [Robinson Animations](https://www.youtube.com/@RobinsonAnimations) (kênh 12 ngày tuổi, ~100 sub) ghi tag `#VoxelDestruction #Blender`: **8/8 Short voxel đạt 30–43K = 300–430× sub**.
3. **MC-S1: "cái nào VỪA?" vượt "ai SỐNG?".** Yam "Which Steve Fits…" 338K / 44 giờ và kênh thứ hai Love Keys 122K / 17 giờ. Trong khi đó bản "Who Survives?" mới chỉ 31K / 23 giờ.
4. **X-S1: "He [việc ngược đời] + [thảm hoạ]" thắng lần nữa.** [Phone Number on Every Cow](https://www.youtube.com/shorts/Wdak3qXjY5A) nhảy từ 16K lên **256K trong 24 giờ**.

**Sửa kết luận 09/12:** hôm qua ghi đợt nở lại của JAIL đã giảm. Sai: hôm nay **+211K/24 giờ** (hôm qua +80K). "Creeper → Cat" cũng từ +32K lên +82K. Short vật lý có thể nở nhiều đợt sau ngày 10, không nên chốt sớm.

**Bài học chung (OBSERVED → INFERRED): đa số kênh "mới nổ" hồi tháng 10–11 đã sụp.** Trung vị 15 bản gần nhất: Tekto Explains ~14K (từng có video 16,2M), The Cross Section ~6K, Bureau of Odd Things ~2,6K, Robots Taught Me ~1K, Fault Lines ~0,6K, Cube Clash ~26K. Kênh còn sống (Covey, VOXCRASH, Exploded Works, Mildly Elsewhere, HamsterWorker) đều giữ **một khung cố định** → một video nổ chưa phải ngách; nên chọn khung làm được ≥10 tập.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng 24 giờ (OBSERVED):**
| Video | 10/12 | +24 giờ | Hôm qua | Xu hướng (INFERRED) |
|---|---|---|---|---|
| [EYstreem — as a ROCK](https://www.youtube.com/watch?v=1N0-0PYgr1g) | **1.132.207** | **+113K** | +125K | bền ở ngày 4,5 |
| [JoofyLooby — Biggest Civilization: THE MOVIE](https://www.youtube.com/watch?v=b3WbX_30FMg) | 659.110 | +89K | — | khoẻ |
| [Gazer — ALPHA NIGHT FURY](https://www.youtube.com/watch?v=wXLtXtWMqoE) | 928.392 | +79K | +98K | giảm (IP, chỉ học công thức) |
| aCookieGod — 10,000 Days [FULL MOVIE] | 832.756 | +49K | +55K | ổn định |
| aCookieGod — EXPANDING BIOMES | 1.617.989 | +41K | +44K | đuôi dài |
| Mozi — DESERTED ISLAND | 291.175 | +37K | — | ổn định |
| Forge Labs — Appalachian | 2.812.928 | +35K | +39K | giảm nhẹ |
| LockDownLife — Safest Room (again) | 908.382 | +22K | +24K | giảm |

**Video vượt trội (A):** [KnightMC — 100 Days On a WATERFALL](https://www.youtube.com/watch?v=68M_oR_rP7Y): **115.873 / 7,7 ngày, 24,8× sub** (4,67K sub), 4,9× trung vị.
- **Vì sao thắng:** một chỗ đứng nguy hiểm nhìn thấy ngay trong thumbnail, rơi là chết; không cần lore. Hai bản khác cùng kênh ("Rebuilt a Village" 21K, "GIANT CRATER" 9K / 16 giờ) không có cảm giác rơi.
- **Bản lề:** chọn địa điểm mà **chính địa hình giết người chơi mỗi ngày**, không chỉ là bối cảnh đẹp.

**Video bùng nổ (C):** ROCK vẫn là video duy nhất ≥1M đúng ngách. Ngoài ngách: hai video SMP dài gần 4 tiếng ([Wemmbu](https://www.youtube.com/watch?v=rRcSULCJcAI) 12,1M / 5 ngày, FlameFrags 7,8M / 2 ngày) → người xem chấp nhận phim Minecraft ~4 tiếng (củng cố L1), nhưng đây là dàn cast SMP đã có fan, không chép được.

**Đối thủ mới (B):** không có (API tắt → không dò được có hệ thống).

**Trend:**
- **Lên hot:** S3 nơi cô lập (≥5 kênh trong tuần), S10 "CIVILIZATION" (3 kênh; Bulky Star 615K / 6 ngày).
- **Xuống:** S8 anomaly và S9 leo thang → watching; S6 Safest Room → declining.
- **Kết thúc:** S7 "ONE REALISTIC BLOCK" → **expired**.
- **Giữ:** S2 hot; S5 watching; S4 declining.

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (S3 × leo thang): đếm ngược bằng địa hình, ngày 100 chỉ còn ngọn đèn. *Đề xuất ưu tiên.*
2. **I Built the Last Civilization Inside a Hollow Mountain [FULL MOVIE]** (S10): dàn NPC gốc, mỗi thời đại ~15 phút.
3. *100 Days as a Lighthouse Stone* (giữ, S2).

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tăng trưởng 24 giờ (OBSERVED):**
| Video | 10/12 | +24 giờ |
|---|---|---|
| [Swayle — Fallen Angel / "WORSE Than THE GOD"](https://www.youtube.com/watch?v=nABINB9lMc0) | **448.827 / 39 giờ** | **+239K** |
| al1 — "It's Smarter Than Us" | 411.683 | +31K |
| Swayle — Why Is Nobody Talking… | 1.237.207 | +28K |
| Vrumpo + 2 — REAL ARACHNID VR | 425.237 | +28K |
| al1 — SCP: VOID | 1.537.047 | +23K |
| Muffinz — Two Of My WORST Fears | 59.969 | +5K |

**Video vượt trội (A):**
| Video | View | Tuổi | Luật |
|---|---|---|---|
| [Covey — Something is CRAWLING Through Your Hallways… (FULL MOVIE)](https://www.youtube.com/watch?v=25TzBSO4-88) | **436.313** | 4,7 ngày (29 phút) | **6,8× sub** |
| [Nefloq — I Entered a World Where Dinosaurs Still Rule…](https://www.youtube.com/watch?v=M8LAyAv1sBM) | 451.363 | 24,5 ngày | 7,3× trung vị, 7,1× sub |

**Bùng nổ (C):** [LookOut2DD — Something Wants You To Be A Good Boy…](https://www.youtube.com/watch?v=bVN5bXFlWu4) 771.421 / 4,3 ngày (10:37, kênh persona).

**Vì sao Covey thắng / bản lề (INFERRED, chưa xem video):**
- **"Your" đặt người xem vào phim**; nơi chốn trong nhà (hành lang, thư viện) ai cũng hình dung được. Nefloq dùng "Minecraft's Pacific Northwest" chỉ được 38K / 5,5 ngày.
- **Không phải động từ nào cũng thắng (OBSERVED):** chỉ 2 arc thắng là OBSESSED (1,15M → BEYOND 732K → SUPER 278K) và CRAWLING (Hallways 910K → Library 585K). HUNGRY 88K, HUNTING Me in the Woods 75K, Hurting His Friends 60K đều thua. → Thử 1 tập cho mỗi động từ, chỉ làm tiếp động từ thắng, và dừng sau 2–3 tập vì view giảm dần.
- **Mô hình phát hành:** 2–3 tập lẻ → ghép FULL MOVIE của cùng arc (639K và 436K) + Short "Full video 👇" làm phễu. Một lần sản xuất cho nhiều lần ra view.
- **Bản lề cho ta:** 1 thực thể gốc = 1 động từ; tập thử đạt thì làm thêm 1–2 phòng khác, rồi ghép FULL MOVIE.

**Đối thủ mới:** **thêm Covey** (leader, luật A; không phải luật B vì kênh 171 ngày tuổi). Đã kiểm 15 tiêu đề, chưa kiểm thumbnail.

**Trend:**
- **Lên hot:** S2 "Something + nơi quen thuộc" (từ declining).
- **Giữ hot:** S8 thực thể toàn năng.
- **Xuống:** S11 nỗi ám ảnh → **declining** (kênh vào sau chỉ 11–60K: cửa sổ đóng nhanh hơn dự đoán ~1 tuần hôm qua); S3 và S12 → watching.
- **Giữ watching:** S5, S9, S10.

**Ý tưởng gốc:**
1. **Something Is Knocking From Inside Your Walls…** → tập 2 *…Inside Your Lighthouse…* → **FULL MOVIE**. Thực thể gốc chỉ di chuyển khi người chơi gõ lại. *Đề xuất ưu tiên.*
2. **Something Is Borrowing Your Furniture…**: mỗi đêm thiếu một món, đêm cuối thấy căn phòng thứ hai được xếp y hệt.
3. *Something Worse Than the Storm Is Rewriting the Island…* (giữ, S8).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

| Video | 10/12 | +24 giờ | Ghi chú |
|---|---|---|---|
| [HamsterWorker — BURGER BUILD BATTLE](https://www.youtube.com/shorts/9KG0Qva18_0) | **1.192.681** | +127K | 5,5× trung vị |
| [Yam — Which Steve Fits In The Yellow Box?](https://www.youtube.com/shorts/apsWwGEVQuc) | **338.493** | +69K | **luật A**, 3,5× trung vị / 44 giờ |
| Yam — Cookie vs 3 Steves | 2.709.083 | +64K | giảm dần |
| Yam — Falls Off The Bridge First | 1.553.552 | +63K | |
| Yam — Who Survives The Bridge? | 314.671 | +56K | 3,2× trung vị |
| Mochi — Don't dig in the wrong spot… | 589.237 | +17K | gần dừng |

**Mới (OBSERVED):**
- [Mochi — Giant Netherite Pickaxe vs Diamond](https://www.youtube.com/shorts/pMAJS6bEd4w): **211.497 / 39 giờ**, 23× sub, 2,3× trung vị → luật A.
- [Mochi — Who can build the best roller coaster?](https://www.youtube.com/shorts/oWX_iMA_bWw): 99.431 / 14 giờ, ~11× sub, đã vượt trung vị ngay ngày đầu.
- [Love Keys — Which Steve will fit?](https://www.youtube.com/shorts/hj5B8Frh6sA): 121.505 / 17 giờ (945K sub).
- IP lại thua: HamsterWorker SPIDER-MAN 79K, SPONGEBOB 89K.

**Vì sao thắng / bản lề (INFERRED):**
- "Cái nào vừa?" có đáp án kiểm chứng bằng mắt, không cần chết chóc, 6–10 giây → loop. **Bản lề:** 3–4 nhân vật gốc khác dáng trước một khuôn lỗ; người tưởng vừa lại kẹt.
- "Who can build the best…" vẫn là khung gốc bền nhất của Mochi khi đề bài là **thứ chuyển động được** (tàu lượn), không chỉ là nhà.

**Ngoài ngách, chỉ ghi nhận:** XTEVE ANIMATION (12,6K sub, kênh 10 tháng) "Who is the Monster?!" 551.689 / 2,2 ngày = 44× sub; series đánh số "Minecraft with guns" part 11 đạt 897K = 71× sub. Có súng + IP người khác → **không thêm vào watchlist**. Điều học được: series đánh số có thể giữ đà ở kênh nhỏ.

**Đối thủ mới (B):** không có.

**Trend:**
- **Lên hot:** S5 câu đố vật lý "vừa hay không" (2 kênh).
- **Xuống watching:** S7 "Who Survives?" (cả 5 bản ≥1M đều đăng 02–04/12; bản mới 29–31K), S6 "Never/Don't".
- **Giữ hot:** S1.

**Ý tưởng gốc:**
1. **Which of Us Fits Through the Lighthouse Door?** (S5): 4 nhân vật gốc, 7 giây, người nhỏ nhất kẹt vì chiếc mũ. *Đề xuất ưu tiên.*
2. **Who can build the fastest minecart ride?** (S1): tàu thật chạy ở 5 giây cuối, một tàu bay khỏi ray.
3. *Who can build the best giant cake?* (giữ; lưu ý "CAKE" của HamsterWorker chỉ 179K, yếu hơn BURGER).

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

| Video | 10/12 | +24 giờ | Ghi chú |
|---|---|---|---|
| [CuBerry — Which Earth Will Destroy All Zombies?](https://www.youtube.com/shorts/gST3YuB0jfk) | **965.902 / 40 giờ** | **+367K** | 35× sub, luật A |
| [VOXCRASH — Nitwit vs Every Job Block](https://www.youtube.com/shorts/SdldIZPsHDY) | **880.820 / 48 giờ** | +251K | 27× sub, 4,6× trung vị |
| [Craft Lab3D — JAIL](https://www.youtube.com/shorts/fho64YZLnEo) | 3.309.169 | **+211K** | tăng tốc lại (hôm qua +80K) |
| [Voxelizer — Golden Apples](https://www.youtube.com/shorts/q2AqfnPdMB0) | 697.442 / 39 giờ | +206K | ~750× sub |
| VOXCRASH — Creeper → Cat | 1.836.728 | +82K | tăng tốc lại (hôm qua +32K) |
| 3D Animation Blender — Mercury | 477.874 | +72K | tăng tốc (hôm qua +52K) |
| Voxelizer — Hearts | 907.663 | +6K | dừng ở ~63 giờ |

**Khác (OBSERVED qua RSS):** [TeardownTown — Creeper VS Planets](https://www.youtube.com/shorts/d2vDDyCCAqE) 3.198.431 / 7 ngày (42× sub). [Craft Lab3D — Wood Factory](https://www.youtube.com/shorts/vg67O3xa6-Y) 5.215.720 / 14 ngày (15× trung vị).

**S8 voxel — cập nhật quan trọng:**
- **Làm được bằng Blender:** Robinson Animations ra 8 bản voxel "Steve vs [TNT / Meteorite / Wrecking Ball / Press / Bowling Balls / Domino / Sledgehammer / Shredder]", 30–43K mỗi bản. Trước đó kênh làm vải rơi chỉ 1–25K → **chính việc đổi sang voxel nâng sàn view**. Khác với bản Teardown, kênh này chưa có video nổ: sàn ổn định nhưng trần thấp (INFERRED: thiếu câu hỏi đếm ở tiêu đề).
- **Nạn nhân quan trọng hơn vật phẩm:** "Emeralds VS Giant Villager" 36K / 16 giờ, trong khi "Golden Apples VS Giant Steve" cùng tuổi ~491K → ta phải làm mascot gốc quen mặt trước khi trông vào khung này.
- **Cửa sổ đang hẹp lại:** TeardownTown và 3D Animation Blender đã chép khung; mỗi video chỉ sống ~2–3 ngày.

**Bản lề:** "1 to 10,000 [vật phẩm gốc] VS Giant [mascot]" = câu hỏi đếm của Voxelizer + cách dựng Blender của Robinson.

**Đối thủ mới:** **thêm Robinson Animations** (role `new`, **chưa đạt chuẩn B**: 12 ngày tuổi theo About "Joined Nov 29, 2026", chưa có video ≥1M). Theo quy tắc, vòng sau chuyển thành `leader`.

**Trend:**
- **Giữ hot:** S2 factory, S5 hành tinh, S8 voxel.
- **Xuống:** S1 "0% vs 100%" → declining.
- **Giữ:** S4 watching; S6, S7 declining.
- **Kênh rời ngách:** Gargamel Land chuyển sang truyện gia đình Steve, trung vị còn ~30K.

**Ý tưởng gốc:**
1. **1 to 10,000 Lanterns VS Giant [mascot]** (S8, Blender Cell Fracture/voxel): nấc 1 → 10 → 100 → 1.000 → 10.000, 28 giây. *Đề xuất ưu tiên, làm trong tuần vì cửa sổ hẹp.*
2. **[Mascot] vs Every Lighthouse Machine | Factory | Satisfying Loop** (S2, theo hướng "vs Every").
3. **Which Moon Will Crush the Lighthouse?** (S5 × S8).

---

## X-S1 — Giải thích 3D "How it works / How to build X"

| Video | 10/12 | +24 giờ | Ghi chú |
|---|---|---|---|
| [Zack D. Films — Blocks Balance Past A Table's Edge](https://www.youtube.com/shorts/vHE_9gQSU1U) | 6.141.527 | +465K | hôm qua +548K |
| [Mildly Elsewhere — 60-Foot Pool](https://www.youtube.com/shorts/_t8anb4e8gs) | 13.720.385 | +390K | hôm qua +461K |
| [Mildly Elsewhere — Phone Number on Every Cow](https://www.youtube.com/shorts/Wdak3qXjY5A) | **256.231 / 28 giờ** | ~+240K (ESTIMATED) | luật A, 3,0× trung vị |
| [Mildly Elsewhere — Plugged His Drain](https://www.youtube.com/shorts/OCquAzFlnMk) | 564.713 | +112K | 6,5× trung vị |
| [Exploded Works — Phone Signal](https://www.youtube.com/watch?v=tt9U3MjpTm0) | 115.293 / 47 giờ | +41K | 3,7× sub |
| Exploded Works — Crude Oil / WiFi | 454.323 / 659.170 | +39K / +31K | 5,2× / 7,6× trung vị |

**Khác (OBSERVED):**
- Zack D. Films "How This Machine Made Tiny Portraits" 4.077.581 / 22 giờ.
- [Tekto — How to Build a Secret Nuclear Bunker](https://www.youtube.com/shorts/l8PZDKQ3f9Q) 81.423 / 4,8 ngày = 6,7× trung vị: **làm lại chủ đề từng thắng** là bản duy nhất của kênh vượt 22K trong 2 tuần.
- Stumblework "Dot Matrix Printer" 139.577 / 9 ngày = 4,1× trung vị; các tập quanh đó chỉ 5–7K.

**Vì sao thắng / bản lề (INFERRED):**
- **"He [việc nghe điên rồ] + [thảm hoạ]":** người xem cần biết lý do. Con bò + số điện thoại là giải pháp thật, rẻ, nhìn thấy được. 4 bản ≥200K trong ~4 ngày → khung mạnh nhất của ngách lúc này. **Bản lề:** tìm mẹo cứu hộ có thật, đặt hành động lên trước, cơ chế giải thích ở nửa sau.
- **Thứ dùng hằng ngày nhưng không thấy bên trong thắng:** Internet, WiFi, điện, xăng 454–798K, hộp số 320K. Thua: máy bay quân sự (B-2, SR-71, A-10) 5–10K, "How Money Is Made" 15K, "How Cars Are Made" 58K.

**Đối thủ mới (B):** không có.

**Trend:**
- **Giữ hot:** S3, S6.
- **Xuống:** S8 "In This Town" → watching (vòng 2 không thấy).
- **Kết thúc:** S7 "This Truck Is Carrying" → **expired**.
- **Giữ declining:** S4, S5, S9. S10 vòng 2 không thấy.

**Ý tưởng gốc:**
1. **He Parked His Tractor on the Roof Before the Flood** (S6): cắt lớp tải trọng mái và mực nước; **phải tìm một trường hợp có thật trước khi viết**. *Đề xuất ưu tiên.*
2. **How Tap Water Actually Reaches the 50th Floor (3D Cross-Section)** (S3, hạ tầng vô hình): Short 45 giây, dẫn sang bản dài.
3. *How Your Phone Charger Actually Works* (giữ, S3).

---

## Thay đổi watchlist hôm nay

- **Thêm 2 kênh:** Covey (MC-L2, `leader`, luật A) · Robinson Animations (MC-S2, `new`, chưa đạt chuẩn B).
- **Cập nhật ghi chú 14 kênh**, gồm 2 kênh X-S1 đã sụp (Tekto Explains, Bureau of Odd Things) và Gargamel Land rời ngách.
- Không có role `new` từ vòng trước để chuyển sang `leader`.

## Việc cho vòng sau

1. **Mở Blender 5.2 + bật MCP trên PC.** 12 vòng không có API → luật B vẫn không dò được có hệ thống.
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp.
3. Dùng RSS làm nguồn dự phòng mặc định; quét 16 kênh chưa đọc; chuyển Robinson → `leader`.
4. Chụp lại: Cow/Banana Farm (Mildly), Yellow Box, Love Keys, Roller Coaster, Golden Apples, Nitwit, JAIL, Fallen Angel, Covey FULL MOVIE.
5. Owner quyết (vẫn chờ):
   - cho phép làm "voxel phá huỷ" (S8) bằng Blender cho kênh Lab không — nay đã có bằng chứng kênh khác làm được bằng Blender;
   - bỏ 3 kênh 2D + Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi chỉ 1 kênh nhưng ≥3 video thắng.
