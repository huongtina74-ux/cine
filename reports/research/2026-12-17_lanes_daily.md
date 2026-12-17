# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 17/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (RSS kênh + trang tìm kiếm công khai YouTube, 17/12/2026 ~11:48–11:53 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-17/`:
- `channel_summary.csv`: 62/62 kênh watchlist (số Short/video dài, trung vị, tuổi video mới nhất).
- `key_videos.csv`: 82 video chọn lọc (≤15 ngày có biến động + video theo dõi từ hôm qua), kèm mức tăng **đúng 24 giờ** so với vòng 16/12.
- `search_this_month.csv`: 20 video nổi bật từ 10 trang tìm kiếm (sắp theo lượt xem, lọc "tháng này") + ngày tạo kênh của 5 ứng viên.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 17 liên tiếp).** Blender/MCP tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API.
- **Algrow: không thử** (401 suốt các vòng trước).
- **Dự phòng: RSS công khai 62/62 kênh watchlist** qua built-in browser, **1 vòng lặp duy nhất có khoá chống chạy chồng** (sửa lỗi hôm qua).
- **Tổng tải trang: 78** (1 mở + 62 RSS + 10 tìm kiếm + 5 trang About) — trong giới hạn ≤80.
- **Khoảng đo:** so với vòng 16/12 (~11:50 UTC) → **đúng ~24 giờ** (OBSERVED).
- **Giới hạn:** tìm kiếm cho ngách Shorts gần như không trả Shorts (bố cục trang tìm kiếm), nên **luật C cho 3 ngách Shorts chỉ dựa vào RSS watchlist**. Chưa xem video nào; mọi "vì sao thắng" là INFERRED từ tiêu đề + số liệu.

## Tín hiệu mạnh nhất vòng này

1. **X-S1: khung "việc thường ở nơi cực đoan" (S11) bùng nổ.** Mildly Elsewhere [They Changed Drivers on the Ocean Floor](https://www.youtube.com/shorts/mL1Fgdc1EQs) **1.776.146 / 38 giờ, +1,06M trong 24 giờ, đang tăng tốc = 26× trung vị**. Cùng khung thêm 3 video ≥3× → S11 lên **hot**.
2. **Gia đình cảm xúc 2 nhịp (cross-signal cho MC-S1).** Gargamel Land [Steve Failed His Test… But Mom's Reaction Changed His Whole Life](https://www.youtube.com/shorts/O9M4aRcYD68) **1.558.633 / 33 giờ (+1,30M) = 19,9× trung vị**; [Steve Drained His Mom's Battery… Until She Shut Down](https://www.youtube.com/shorts/g6sSHXFLKU8) 759K / 26 giờ.
3. **MC-S1: Yam thắng ngày thứ 3.** [Pushed Off The Blocks](https://www.youtube.com/shorts/n-o0VUGL4rs) 1,49M (+365K); [Only One Steve Makes It Into The Box!](https://www.youtube.com/shorts/cLceVSG38A8) 226K / 29 giờ = 5,2× trung vị (luật A).
4. **MC-L2: mod nhện sống lại ở kênh lớn + Covey FULL MOVIE vượt 1M.** Bizzle [I Nearly Fainted playing this Spider Mod...](https://www.youtube.com/watch?v=IwG7lK49F1E) **2,26M / 4 ngày = 8,3× sub**; Covey CRAWLING (FULL MOVIE) **1.001.202**; Swayle "Actually Exists" 557K (+294K).
5. **MC-S2: hành tinh bão hoà.** Voxelizer "1 to 1000 Planets" dừng (+18K/24 giờ); 4 bản hành tinh mới đều ≤0,8×. Voxel "Small to Giant" của Robinson (101 sub) vẫn +69K.

**Trend mới:** MC-S1 S9 (kịch gia đình 2 nhịp), MC-L2 S14 ("CAUGHT on CAMERA").
**Trend lên:** X-S1 S11 → hot; MC-L2 S11 (nhện/phobia) declining → watching.
**Trend xuống:** MC-L2 S2 → declining; MC-S1 S5 → watching; MC-S2 S2 (factory) → declining; X-S1 S6 → watching.
**Trend hết hạn:** MC-L2 S3 (thực thể khổng lồ tưởng địa hình), MC-L2 S6 (Testing Scary Myths).
**Đối thủ mới (luật B):** không kênh nào đạt chuẩn (5 ứng viên kiểm ngày tạo, đều > 30 ngày).

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 17/12 | Mức tăng | × trung vị | Ghi chú (INFERRED) |
|---|---|---|---|---|
| aCookieGod — 10,000 Days [FULL MOVIE] | 1.095.878 | +36K | 1,2× | đều |
| [Tomatikk — Gas Station in Infinite Corn](https://www.youtube.com/watch?v=FPwJJ3wSxVk) | 711.900 | +28,5K | 2,3× | vẫn tăng ở ngày 13,5 |
| unsorted guy — Alaska ULTRA REALISTIC | 203.775 | +14K | 0,7× | giảm tốc |
| KnightMC — WATERFALL | 150.248 | +3K | 6,2× | đã chững |
| disruptive builds — PRIMITIVE WORLD | 140.791 | +21K | 0,4× | yếu |
| Nobody Gets In — Face Paint… Then It Rains (Short) | 130.813 | +22K | 2,8× | Short phễu |
| Tomatikk — TRAPPED IN A HORROR FOREST / 100 DAYS | 60.497 / 35 giờ | +33K | 0,2× | lai kinh dị thua |
| KnightMC — CAVE ONLY World | 8.133 / 16 giờ | mới | 0,3× | yếu |

**Video vượt trội (A):** không có bản mới trong watchlist.

**Bùng nổ (C) — tìm kiếm "tháng này" (OBSERVED):** EYstreem [100 Days as a ROCK](https://www.youtube.com/watch?v=1N0-0PYgr1g) 1,62M / 11 ngày; Gazer "as the ALPHA NIGHT FURY" 1,30M / 11 ngày; Obiromo (1,54M sub) [100 Days in a Ravine](https://www.youtube.com/watch?v=NqI84fx6Igk) 1,74M / 3 tuần; Athos (17,6M sub) "100 Days ON A RAFT [FULL MOVIE]" 1,19M; Junkeyy "FLOOD APOCALYPSE" 1,44M / 2 tuần. Không có video ≤15 ngày ≥1M từ kênh nhỏ.

**Vì sao thắng / bản lề (INFERRED):** top tháng vẫn là 2 khung: **vai trò lạ (S2)** và **nơi cô lập (S3/L4)**. Bản lai kinh dị của Tomatikk và bản "Cave Only" của KnightMC đều yếu → nơi cô lập phải có **một đồng hồ đếm ngược rõ** (lũ dâng, băng tan), không chỉ "chỉ có hang".

**Đối thủ mới (B):** không có. **Trend:** S2, S3 giữ hot · S4 declining · S5, S10 watching · S9 vòng 1 không thấy.

**Ý tưởng gốc:**
1. **I Survived 100 Days on a Lighthouse That Sinks One Block Every Day** (L4 + S3). *Vẫn ưu tiên số 1.*
2. **I Survived 100 Days as the Last Snowplow Driver in an Endless Blizzard** (S2 vai trò + mùa đông).
3. **100 Days in a Frozen Ravine Where the Ice Rises One Block a Night** (S3 + đồng hồ đếm ngược).

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 17/12 | Mức tăng | × trung vị | Ghi chú |
|---|---|---|---|---|
| [Covey — CRAWLING… (FULL MOVIE)](https://www.youtube.com/watch?v=25TzBSO4-88) | **1.001.202** | +50K | 5,2× | **vượt 1M ở ngày 11,7** |
| [Swayle — Fallen Angel Mod](https://www.youtube.com/watch?v=nABINB9lMc0) | 1.122.480 | +53K | 1,9× | đều |
| [Swayle — I Can't Believe This Horror Mod Actually Exists...](https://www.youtube.com/watch?v=Ng6qoVYVtKQ) | **556.624 / 39 giờ** | **+294K** | 0,8× | vẫn mạnh ngày 2 |
| Daniel Krafft — Custom Bosses [FULL MOVIE] | 492.778 | +57K | 0,5× | giảm tốc |
| Dooy — Horror Minecraft, But Drops Are OP Guns! | 96.221 | +16K | 4,8× | giảm tốc |
| Covey — Something Wants You to BABYSIT... | 85.448 / 41 giờ | +45K | 0,2× | yếu |
| Nefloq — Arachnophobia | 172.768 | +12K | 2,4× | chững |
| Jemario — no way they made this a horror mod | 48.520 / 22 giờ | mới | 0,5× | |

**Bùng nổ (C) — tìm kiếm (OBSERVED):** **Bizzle (271K sub, tạo 01/11/2023) [I Nearly Fainted playing this Spider Mod...](https://www.youtube.com/watch?v=IwG7lK49F1E) 2.258.373 / 4 ngày, 44 phút = 8,3× sub**; FroggyDude Extra "Play FroggyDude HORROR MOD" 1,72M (S12); RaHul iS liT "Scary … CAUGHT on CAMERA" 2,95M / 5 ngày; Carry Depie "Scary BUS EATER" 1,81M / 5 ngày.

**Vì sao thắng / bản lề (INFERRED):**
- **Bizzle Spider Mod:** cùng một mod nhện mà 5 kênh khác đã làm từ 08/12, nhưng vẫn thắng lớn: video dài 44 phút + phản ứng cơ thể ("I Nearly Fainted") thay cho mô tả mod. **Bản lề:** tiêu đề nói **phản ứng của người chơi** với thực thể gốc ("I Couldn't Look at the Screen…"), không mô tả quái.
- **Covey FULL MOVIE vượt 1M**, trong khi tập lẻ mới chỉ 0,2× → củng cố **L2**: gom tập thành FULL MOVIE mới là bản thắng.
- **"CAUGHT on CAMERA":** lời hứa "có bằng chứng". **Bản lề:** phong cách camera an ninh cho một cảnh của thực thể gốc (không nhắm trẻ em).

**Đối thủ mới (B):** không. Bizzle là ứng viên "leader" nhưng **chưa kiểm 10 tiêu đề mới nhất** (hết ngân sách tải trang) → chưa thêm vào watchlist, kiểm vòng sau.

**Trend:** S10, S12 giữ hot · S13 watching · **S11 declining → watching** · **S2 watching → declining** · **S3, S6 → expired** · **mới S14 "CAUGHT on CAMERA" (watching)**.

**Ý tưởng gốc:**
1. **I Designed a Monster That Learns From Every Death… Then Let It Hunt Me [FULL MOVIE]** (S12 + L2). *Ưu tiên.*
2. **I Couldn't Look at the Screen: Something Lives Inside My Walls [FULL MOVIE]**: tiêu đề phản ứng (bản lề Bizzle) + L1.
3. **My Base Camera Caught Something at 3:00 AM…**: S14, kể qua camera cố định trong căn cứ.

---

## MC-S1 — "Who can…?" Shorts dàn nhân vật gốc

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 17/12 | Mức tăng | × trung vị |
|---|---|---|---|
| [Yam — Pushed Off The Blocks — Who Hits The Box?](https://www.youtube.com/shorts/n-o0VUGL4rs) | **1.491.524** | **+365K** | 34× |
| [Yam — Only One Steve Makes It Into The Box!](https://www.youtube.com/shorts/cLceVSG38A8) | **225.631 / 29 giờ** | +159K | **5,2×** |
| HamsterWorker — BURGER BUILD BATTLE | 2.135.899 | +60K | 11× |
| Mochi — Which underground house survives? | 1.147.782 | **+16K (dừng)** | 10× |
| [Mochi — Who builds the best snowman?](https://www.youtube.com/shorts/8KAj_Lvyjc8) | 538.955 | +86K | 4,9× |
| Mochi — Who can survive the night? | 98.616 / 14 giờ | mới | 0,5× |
| Mega Cascade — Giant Alex or Her Own Water Bucket? | 74.851 | +0,6K | 2,1× |
| HamsterWorker — KFC BUILD BATTLE | 52.508 / 16 giờ | mới | 0,2× |
| *(cross-signal)* [Gargamel — Steve Failed His Test… But Mom's Reaction](https://www.youtube.com/shorts/O9M4aRcYD68) | **1.558.633 / 33 giờ** | **+1,30M** | **19,9×** |

**Vì sao thắng / bản lề (INFERRED):**
- **Yam "Only One… Makes It Into The Box":** khung S7 lặp lần thứ 3 vẫn thắng vì câu hỏi trả lời được chỉ bằng mắt trong 1 giây ("ai lọt?"). **Bản lề:** cố định 3 nhân vật gốc + 1 vật chứa; mỗi tập đổi vật chứa (xe trượt tuyết, ống khói, hộp quà).
- **Mochi:** mỗi outlier sống ~2 ngày rồi dừng hẳn → cần **nhịp đăng 1 Short/ngày** để luôn có bản đang chạy.
- **Gargamel (kịch gia đình):** tiêu đề 2 nhịp "lỗi nhỏ… But/Until hậu quả cảm xúc" — dàn nhân vật cố định nhưng cảm xúc là cảm động, không phải thắng/thua. **Bản lề:** xen 1/5 tập cảm động với dàn nhân vật gốc.
- **Cảnh báo:** đồ ăn lặp lại (FRIES, KFC) tiếp tục thua.

**Đối thủ mới (B):** không đo được (tìm kiếm không trả Shorts).

**Trend:** S1, S7 hot · **S5 hot → watching** · S8 watching · S6 declining · **mới S9 kịch gia đình 2 nhịp (watching)**.

**Ý tưởng gốc (dàn nhân vật gốc, không Steve):**
1. **Only One Fits Down the Chimney!** — S7 + mùa đông (S8). *Ưu tiên, đăng trước 25/12.*
2. **Who builds the best snow fort?… then the avalanche hits** — S1 + S7.
3. **[Nhân vật nhỏ] Broke the Team's Sled… Until [nhân vật lớn] Saw Why** — S9 cảm động.

---

## MC-S2 — Satisfying / vật lý Blender với mascot gốc

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 17/12 | Mức tăng | × trung vị |
|---|---|---|---|
| Voxelizer — 1 to 1000 Earths VS Giant Steve | 2.599.941 | +139K | 16,9× |
| Voxelizer — 1 to 1000 Planets VS Minecraft Steve | 1.172.200 | **+18K (dừng)** | 7,6× |
| [CuBerry — Tiny to Colossal Blaze VS Earths](https://www.youtube.com/shorts/P9-cfimWfO8) | 524.631 | +90K | 3,0× |
| [3D Animation Blender — Upgrading Earth vs Mobs](https://www.youtube.com/shorts/-pt7bkGIIII) | 374.622 | +71K | **14,8×** |
| TeardownTown — 1 to 10000 End Rods VS Mobs | 333.338 | +115K | 1,7× |
| Voxelizer — 1 to 10000 Diamonds VS Giant Steve | 159.435 / 24 giờ | mới | 0,8× |
| [Robinson — Monster Truck Tire, Small to Giant](https://www.youtube.com/shorts/cXf735THt6s) | 153.539 | +69K | 4,6× (~1.520× sub) |
| CuBerry — Which Meme Planet… / How Many Earths… | 139K / 93K | mới | 0,7× / 0,5× |
| Craft Lab3D — Wood Factory / JAIL | 6,88M / 4,16M | +31K / +37K | đuôi |
| VOXCRASH — Wrong Heads at MAX Speed (factory) | 10.957 / 24 giờ | mới | 0,0× |

**Vì sao thắng / bản lề (INFERRED):**
- **Hành tinh bão hoà nhanh:** 4 bản hành tinh mới trong 1 ngày đều ≤0,8×, bản thắng hôm qua dừng ở ngày 2. **Bản lề:** đừng làm thêm "hành tinh vs nhân vật" — giữ khung leo thang "1 → 1000" nhưng đổi sang **vật thể đời thường cỡ khổng lồ** (lốp xe, quả bóng tuyết), như Robinson đang thắng với kênh 101 sub.
- **Factory nguội:** bản mới VOXCRASH/Craft Lab3D ≤0,1×. L4 (khung dài hạn) giữ, S2 hạ declining.

**Trend:** S5 hot (sắp hạ) · S8 hot · S7, S4 watching · **S2 watching → declining** · S1, S6 declining.

**Ý tưởng gốc (mascot gốc):**
1. **Can [mascot] Survive a Giant Snowball? Small to Giant** — S8 voxel + mùa đông. *Ưu tiên (thay cho "1 to 1000 Moons" hôm qua vì hành tinh đã bão hoà).*
2. **1 to 1000 Bowling Balls VS Giant [mascot] Ice Castle** — leo thang + vật đời thường + mùa.
3. **Which Sled Breaks the Ice First?** — câu hỏi lựa chọn (L2) + fracture băng.

---

## X-S1 — Shorts giải thích 3D "How it works / How to build X"

**Tăng trưởng (OBSERVED, +24 giờ):**
| Video | 17/12 | Mức tăng | × trung vị |
|---|---|---|---|
| Zack D. Films — How The Hollow Mask Illusion Works | 5.436.918 | **+2,24M** | 2,3× |
| [Mildly Elsewhere — They Changed Drivers on the Ocean Floor](https://www.youtube.com/shorts/mL1Fgdc1EQs) | **1.776.146 / 38 giờ** | **+1,06M** | **26×** |
| Mildly Elsewhere — Cow Barn During an Ice Storm | 680.857 | +47K | 10× (giảm tốc) |
| [Mildly Elsewhere — How a Whirlpool Powers This Cabin](https://www.youtube.com/shorts/nBPMLE3NC_o) | 410.894 | +204K | 6,1× |
| [Exploded Works — How AI Actually Works (3D Animation)](https://www.youtube.com/watch?v=OkzLRwFWHAQ) (dài) | 336.494 / 47 giờ | **+237K** | 1,8× |
| [Mildly Elsewhere — Why This Train Splits in Half](https://www.youtube.com/shorts/AvnBKfzvmnY) | 269.386 | +131K | 4,0× |
| Mildly Elsewhere — He Blew Snow Through Her Front Window | 33.423 / 13 giờ | mới | 0,4× |
| TALEYE / Rewynd3D / Fault Lines (tái dựng tai nạn) | 51–1.660 | — | ≤0,2× (trừ TALEYE 7,5× của kênh tí hon) |

**Vì sao thắng / bản lề (INFERRED):**
- **"Ocean Floor" tăng tốc ở ngày 2** (+1,06M so với 717K ngày đầu): tiêu đề không có thảm hoạ, chỉ có **một việc vô lý ở một nơi không thể** → người xem phải xem để hiểu "làm sao". Câu trả lời là mặt cắt 3D — đúng thế mạnh Blender. Cùng kênh có 4 video ≥3× trong 3 ngày → S11 **hot**.
- **Khung "He… before disaster" (S6) đã nhường chỗ:** bản mới cùng kênh 0,4×.
- **Exploded Works "How AI Actually Works"**: +237K/24 giờ ở bản dài → bằng chứng tiếp cho kênh dài "3D history & engineering".

**Trend:** **S11 watching → hot** · S3 hot · **S6 hot → watching** · S1, S4, S5 declining.

**Ý tưởng gốc:**
1. **Why They Drive Trucks Across a Frozen Lake Every Winter** — S11 + mùa đông, mặt cắt lớp băng chịu tải. *Ưu tiên.*
2. **How a Lighthouse Keeper Got Fresh Water in the Middle of the Sea** — S11, dùng chung asset hải đăng với MC-L1.
3. **They Change Train Wheels at the Border Without Stopping** — S11 (việc thường + nơi lạ), mặt cắt cơ cấu đổi khổ đường ray.

---

## Video nên nghiên cứu kỹ (cổng `competitor-complete-study`, chưa xem)
- X-S1: https://www.youtube.com/shorts/mL1Fgdc1EQs
- MC-S1: https://www.youtube.com/shorts/cLceVSG38A8 · (cross) https://www.youtube.com/shorts/O9M4aRcYD68
- MC-S2: https://www.youtube.com/shorts/cXf735THt6s
- MC-L2: https://www.youtube.com/watch?v=IwG7lK49F1E · https://www.youtube.com/watch?v=25TzBSO4-88
- MC-L1: https://www.youtube.com/watch?v=1N0-0PYgr1g

## Việc cần owner
- **Mở Blender 5.2 + MCP trên PC** để chạy đường API chính thức (17 vòng liên tiếp chỉ dùng RSS công khai; luật B/C cho Shorts không đo tốt được).
