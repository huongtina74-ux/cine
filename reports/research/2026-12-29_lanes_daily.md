# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 29/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 29/12/2026 ~11:40–11:55 UTC = 18:40–18:55 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-29/`:
- `channel_summary.csv`: trung vị theo định dạng của cả **64/64** kênh watchlist.
- `key_videos.csv`: video nổi bật, kèm số của vòng 28/12.
- `search_and_about.csv`: 6 trang tìm kiếm "this week", 1 trang About, 2 lần kiểm lane bằng RSS.

## 0. Nguồn dữ liệu và giới hạn

- **API YouTube: không chạy được** (vòng thứ 24 liên tiếp). Blender/MCP trên PC đang tắt (`localhost:9876` từ chối kết nối). Không đọc `.env`, không gọi API, không đụng tới key.
- **Algrow: không dùng** dưới bất kỳ hình thức nào (OWNER 24/12).
- **Dự phòng bằng trang công khai** qua built-in browser: **75/80 lượt tải** (1 trang tìm kiếm + 64 RSS + 5 tìm kiếm + RSS Mob + + trang xem/About/RSS/trang kênh của Kungi). Không gặp 403/429/CAPTCHA hay cảnh báo nào.
- Vòng 28/12 chạy lúc ~15:40 UTC, nên mọi mức "tăng" dưới đây là **/20 giờ**, không phải 24 giờ.
- Chưa xem video hay thumbnail nào. Mọi phần "vì sao thắng" là INFERRED từ tiêu đề và số liệu.
- Trang tìm kiếm không hiện view của Shorts, nên số view Shorts chỉ có cho kênh trong watchlist (qua RSS).

## Tín hiệu mạnh nhất vòng này

1. **X-S1, Mildly Elsewhere (S16) nhân rộng:** [He Fell Off a Ship in the Middle of the Pacific, and Nobody Saw Him Go](https://www.youtube.com/shorts/H6u375Xpmpk) đạt **3.423.221 sau 32 giờ (+2,81M/20 giờ, tăng tốc)**. Thêm 3 bản khác ≥1M (Tug of War, Giant Tuna, Burning Weeds). Như vậy kênh có **5 Short ≥1M trong ~2 ngày**. Bản Elevator lên 15,3M nhưng đang giảm tốc (+1,89M/20 giờ).
2. **MC-S2, TeardownTown (S8):** [1 to 5000 [vũ khí phim] VS Giant Steve](https://www.youtube.com/shorts/kadA_pr1Csc) đạt **1.833.654 sau 40 giờ (+989K/20 giờ, tăng tốc) = 9,6×**. Bản Saws đạt 1,72M. Kênh có 2 Short ≥1M trong chưa đầy 3 ngày.
3. **X-S1, The Building Box (S5 hồi sinh):** [Sheet of Plastic … Never Ending Wave Pool Around Your House](https://www.youtube.com/shorts/usGLUrzZXjo) đạt **1.572.607 sau 29 giờ = 14,3×**. **S5: watching → hot.**
4. **X-S1, Its Built Different (S13):** [Why Road Reflectors Clean Themselves](https://www.youtube.com/shorts/VYvq3dnVf5g) vượt **1,22M** (13,7×).
5. **MC-L2, Vivilly (S10):** bản mới [MANNEQUIN Horror Mod UPDATE is DISTURBING...](https://www.youtube.com/watch?v=VDFDTns-RaE) đạt 150K sau 16 giờ. Khung "[mod] is TERRIFYING/DISTURBING..." vẫn là chuẩn.

**Trend lên:** X-S1 S5 watching → hot.
**Trend xuống:**
- X-S1 S15 (SOME TIP) **chững**: cả hai bản chỉ +32–42K/20 giờ và chưa có bản mới.
- MC-L1 S12 (Carvs) giảm tốc từ ~200K/ngày xuống ~107K/ngày (ESTIMATED từ +89K/20 giờ).
- MC-S1 S10 (Mega Cascade) chững sau ngày thứ 2–3.

**Trend kết thúc:** MC-S1 **S11** "Who Can Hide in the…" → **expired** (3 vòng không thấy: 26/12, 28/12, 29/12).
**Trend mới:** không có.

**Đối thủ mới (luật B):** **không kênh nào đạt chuẩn.** Ứng viên gần nhất:
- **Kungi** (X-S1): lập **04/12/2026 = 25 ngày** (OBSERVED, About), 787 sub, 6 video.
  - Video ~3 phút (không phải Short), [How a Steam Train works](https://www.youtube.com/watch?v=Q8xsSCoYxaU) đạt 215K, [How an Excavator Works](https://www.youtube.com/watch?v=6jxHj5EDGCU) đạt 204K, tức ~270× sub.
  - Đã thêm vào watchlist X-S1 với role `new`, ghi rõ **"chưa đạt chuẩn B"**.
- Hôm qua (28/12) không có role `new`, nên không có gì để nâng lên `leader`.
- Kiểm lane (việc tồn từ 28/12): **Mob + KHÔNG thuộc MC-L2.** 15 tiêu đề mới nhất là stream và nội dung variety ("ThatMob PLAYS…"). Không đưa vào watchlist, và không dùng "You Shouldn't Have Repaired Him..." làm bằng chứng của lane.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 28/12 (OBSERVED):**
| Video | 29/12 | Tăng /20 giờ | × trung vị |
|---|---|---|---|
| [Carvs — 100 Days But Walking Generates My World](https://www.youtube.com/watch?v=23hWF-AlHEQ) | 1.434.661 / 5 ngày | +89K (giảm tốc) | kênh 3,99M sub |
| [Forge Labs — Who Can Survive Alaska … ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 2.923.660 | +100K | 0,8× |
| disruptive builds — Abandoned HYDROELECTRIC DAM | 429.721 | +31K | 1,5× |
| Tomatikk — Barrel at the Bottom of the Ocean | 235.951 | +20K | 0,8× |
| Desesko — 100 Days UNDERGROUND (tìm kiếm) | 136.562 / 3 ngày | +37K | — |
| [MinuteTech — I Hunted All 1,242 Minecraft Advancements](https://www.youtube.com/watch?v=G69IbTAQc6E) (tìm kiếm, 2:14:52) | 2.037.223 / 5 ngày | mới thấy | — |
| Quangg Replay — 100 Days in Minecraft's Creepy Tall Grass Biome (36:19) | 87.638 / 3 ngày | mới thấy | — |
| KnightMC — 100 Days Building a WINTER WONDERLAND | 83.964 | +4K | 2,4× |

**Vì sao thắng / bản lề (INFERRED):**
- **MinuteTech (2,04M sau 5 ngày)** thắng nhờ **con số hoàn tất cụ thể** ("All 1,242"): người xem biết chính xác đích đến và đếm theo. Đây là kênh lớn và format "săn thành tựu" không phải phim kịch bản, nên chưa thành trend. Phần dùng được cho ta là **mục tiêu đếm được, ghi thẳng trên tiêu đề** (ví dụ "100 ngày để xây đủ 30 trạm").
- **Biome lạ và đáng sợ (Quangg, "Creepy Tall Grass")** là cầu nối giữa L1 và L2: nơi chốn tự nó là mối đe doạ. Hợp với vũ trụ chung của ta.
- **S12 (luật thế giới gắn vào hành động)** vẫn bán, nhưng đã giảm tốc ở ngày 5 và chưa kênh nào khác làm theo. Ta còn cơ hội đi trước.
- Có video "[nhân vật bên thứ ba] MOVIE" đạt 1,66M, nhưng dùng nhân vật của người khác nên bỏ qua.

**Đối thủ mới (B):** không có. MinuteTech, Doobly và Desesko chưa kiểm About, nhưng là kênh lâu năm (INFERRED từ quy mô, chưa xác minh). Vòng sau mở About của Quangg Replay.
**Trend:** S12 hot · S2, S3, S5 hot · S4, S11 watching.

**Ý tưởng gốc:**
1. **"I Survived 100 Days But Every Step I Take Freezes the World Behind Me"** (S12 + S3). Giữ, ưu tiên số 1.
2. **"100 Days in a Grass Sea Where Something Moves When the Wind Stops: THE MOVIE"**: biome gốc vừa là địa hình vừa là đe doạ, nối sang MC-L2.
3. **"I Have 100 Days to Light All 40 Lighthouses Before the Fog Comes"**: mục tiêu đếm được ghi trên tiêu đề, cộng đồng hồ đếm ngược (L4).

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 28/12 (OBSERVED):**
| Video | 29/12 | Tăng /20 giờ | × trung vị |
|---|---|---|---|
| [Swayle — Sea Eater Mod Is TERRIFYING...](https://www.youtube.com/watch?v=UpzAMxKijhA) | 901.904 | +44K | 1,4× |
| Swayle — I Found Something WORSE Than the Sea Eater... | 411.010 | +31K | 0,6× |
| [Vivilly — Far Lands Horror Mod is TERRIFYING...](https://www.youtube.com/watch?v=hDKJwf3sjBY) | 371.222 | +34K | — |
| [Vivilly — MANNEQUIN Horror Mod UPDATE is DISTURBING...](https://www.youtube.com/watch?v=VDFDTns-RaE) | 150.297 / 16 giờ | mới | — |
| TrainerDario — Giant Insects… Terrifying... | 172.062 | +6K | — |
| Tom — Minecraft, But Horror Mods Drop MODDED Items (1:23:59) | 131.191 / 5 ngày | mới thấy | — |
| Dooy — Minecraft, But Everything I Touch Turns To [đồ chơi] | 119.809 / 64 giờ | mới | 4,1× |
| Covey — Short "Full video 👇" | 1.122.064 | +24K | 7,8× (Short) |

**Vì sao thắng / bản lề (INFERRED):**
- **S10** vẫn là khung chuẩn. Vivilly giữ nhịp 1 bản mới mỗi 2–3 ngày, và chữ "UPDATE" báo rằng thực thể có thêm hành vi mới. Bài học cho ta: **thực thể gốc cần được "cập nhật" theo mùa**, mỗi tập thêm một luật mới.
- **"Horror Mods Drop MODDED Items" (Tom):** kinh dị trở thành phần thưởng (giết quái thì nhận đồ). Đây là biến thể của S13 (đảo vai). Mới thấy ở 1 kênh, chưa đủ để thành trend.
- Video của Mob + bị loại vì kênh không thuộc lane. Ý tưởng "lòng tốt → hậu quả" vẫn giữ, nhưng chỉ là INFERRED từ một tiêu đề, không có bằng chứng của lane.

**Đối thủ mới (B):** không có.
**Trend:** S10 hot · S15 hot (chững) · S11, S13 watching · S2, S16 declining.

**Ý tưởng gốc:**
1. **"Minecraft's Edge-of-the-World Horror Mod is TERRIFYING..."**: S10, thực thể gốc ở rìa bản đồ. Giữ.
2. **"The Lantern Keeper UPDATE Is Even WORSE..."**: phần 2 của thực thể gốc, thêm 1 luật mới (L4), kèm 1 Short teaser S15.
3. **"The Thing in the Village Only Moves When You Make a Sound..."**: giữ, luật âm thanh rõ ràng.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 28/12 (OBSERVED):**
| Video | 29/12 | Tăng /20 giờ | × trung vị |
|---|---|---|---|
| [Mochi & Pals — Who can build the best house in 10 seconds?](https://www.youtube.com/shorts/vqRZyfmPN-Y) | 489.957 | +1K (dừng) | 12,0× |
| [Mega Cascade — They Can't See Him... Can YOU?](https://www.youtube.com/shorts/Ufk2nK12b4I) | 297.447 | +10K | 12,4× |
| Mega Cascade — Why Does NOBODY Pick Purple?! | 197.433 | +30K | 8,2× |
| Yam — Only One Steve Fits In The Chest! | 656.123 | +2K (dừng) | 8,7× |
| Gargamel Land — He Got an F… | 519.266 | +24K | 6,7× |
| Gargamel Land — Mom Thought It Was Trash… | 383.057 | — | 5,0× |
| HamsterWorker — BUILD BATTLE Noob vs Pro vs Hacker vs God | 357–406K | — | 1,5–1,7× |

**Vì sao thắng / bản lề (INFERRED):**
- Hôm nay **không có video mới nào bùng** trong 5 kênh của lane. Mọi hit đều đã chững sau ngày 2–3. Đây là nhịp bình thường của Shorts nhỏ, nên **lợi thế thuộc về kênh đăng đều mỗi ngày**.
- Tiêu đề trên trang tìm kiếm tuần này nghiêng về **câu hỏi trực tiếp cho người xem** ("Which One Is REAL?", "Who Do You Save?", "Which Block Saves Him?", "One of These 1,000,000 Players Should Be Dead"). Điều này củng cố S10 (hỏi người xem). Trang không hiện view nên chỉ là INFERRED.

**Đối thủ mới (B):** không có (trang tìm kiếm không hiện view của Shorts).
**Trend:** S1 hot · S9 hot · S10 hot (chững) · S7 declining · **S11 → expired**.

**Ý tưởng gốc:**
1. **"Who Can Build the Best Snow Fort in 10 Seconds?"**: S1, giữ.
2. **"5 Look the Same… Only ONE Is the Real [nhân vật gốc]. Can YOU Tell?"**: S10, hỏi người xem, dàn nhân vật gốc của Lab.
3. **"Who Do You Save First? The Last One Surprises Everyone"**: S10 + cảm xúc S9, chỉ dùng nhân vật gốc.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 28/12 (OBSERVED):**
| Video | 29/12 | Tăng /20 giờ | × trung vị |
|---|---|---|---|
| [TeardownTown — 1 to 5000 [vũ khí phim] VS Giant Steve](https://www.youtube.com/shorts/kadA_pr1Csc) | **1.833.654 / 40 giờ** | **+989K (tăng tốc)** | 9,6× |
| [TeardownTown — 1 to 5000 Saws VS Giant Steve](https://www.youtube.com/shorts/0By2MJ__td8) | 1.718.751 / 65 giờ | +399K | 9,0× |
| TeardownTown — Which Helmet Will Survive a Giant [vũ khí phim]? | 590.083 / 4,7 ngày | — | 3,1× |
| Voxelizer — Which Planet Will Destroy ALL Zombies? | 576.797 / 28 giờ | mới | 2,3× |
| ArtikAnimates — Can Any Wheel Climb Stairs …? | 2.093.377 | +13K (dừng) | 36,5× |
| 3D Animation Blender — Neutron Star vs Every Size Steve! | 228.947 | +4K | 30,4× |
| Craft Lab3D — Minecraft's Most Dangerous Factory | 434.714 | +7K | 3,1× |

**Vì sao thắng / bản lề (INFERRED):**
- **S8 tăng tốc ở TeardownTown, nhưng khung đang đông.** Trang tìm kiếm tuần này có ≥5 kênh khác làm "1 to 5000 [Fireballs/Suns/Planets/TNT] VS Giant". TeardownTown thắng nhờ **vật mới, sắc và dễ nhận ra** (cưa, kiếm ánh sáng). Ta chỉ vào khung này nếu có vật chưa ai dùng và mascot gốc làm "người khổng lồ".
- Có 2 biến thể mới trên trang tìm kiếm (chưa có view): "**What's Inside Him?**" (phá để lộ bên trong) và "**the giant keeps GROWING**" (mục tiêu tự lớn lên). Cả hai thêm một câu hỏi thứ hai cho người xem. Mới ở mức quan sát, chưa thành trend.
- ArtikAnimates và các bản soft body (S1, S6, S10) không có bản mới, các hit cũ đã dừng tăng.

**Đối thủ mới (B):** không có.
**Trend:** S8 hot · S1, S6, S10 hot · S2, S5, S11 watching · S9 declining.

**Ý tưởng gốc:**
1. **"Building [Mascot] at Every Viscosity (0% to 100%)"**: S10, giữ ưu tiên số 1 (chưa đông như S8).
2. **"1 to 5000 Snowballs VS Giant [Mascot]… What's Inside Him?"**: S8, vật mới + câu hỏi thứ hai.
3. **"[Mascot] Keeps Growing… How Many Anvils Can Stop Him?"**: S8 với mục tiêu tự lớn lên.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 28/12 (OBSERVED):**
| Video | 29/12 | Tăng /20 giờ | × trung vị |
|---|---|---|---|
| [Mildly Elsewhere — On Top of the Elevator…](https://www.youtube.com/shorts/PZN3E-LqOn8) | **15.325.905 / 53 giờ** | +1,89M (giảm tốc) | 35,4× |
| [Mildly Elsewhere — Fell Off a Ship…, and Nobody Saw Him Go](https://www.youtube.com/shorts/H6u375Xpmpk) | **3.423.221 / 32 giờ** | **+2,81M (tăng tốc)** | 7,9× |
| Mildly Elsewhere — Tug of War… Tractor Goes in the Ravine | 1.254.086 / 38 giờ | +580K | 2,9× |
| Mildly Elsewhere — Giant Tuna… Dragged Him Fifty Feet Down | 1.233.844 / 40 giờ | +561K | 2,9× |
| [Mildly Elsewhere — Burning Weeds Off a Cliff, and He Just Lit His Own Rope](https://www.youtube.com/shorts/IQYcnfz4ky8) | 1.152.976 / 29 giờ | mới | 2,7× |
| Mildly Elsewhere — Hot Tub Sliding Down a Ski Slope | 313.961 / 27 giờ | mới | 0,7× |
| [The Building Box — Sheet of Plastic … Never Ending Wave Pool](https://www.youtube.com/shorts/usGLUrzZXjo) | **1.572.607 / 29 giờ** | +1,16M | 14,3× |
| [Its Built Different — Why Road Reflectors Clean Themselves](https://www.youtube.com/shorts/VYvq3dnVf5g) | 1.221.876 / 62 giờ | +323K | 13,7× |
| Its Built Different — Great Pyramid's Secret Door | 2.644.807 | +289K | 29,7× |
| SOME TIP — Water Cement Ratio | 1.412.601 | +42K (chững) | 38,8× |
| SOME TIP — Concrete Vibration | 1.431.575 | +32K (chững) | 39,3× |
| The Cross Section — Power Plant on Hydrogen Bombs? | 356.244 | +48K | 53× |
| The Cross Section — What If an Aircraft Carrier Was a Mile Long? | 61.342 / 18 giờ | mới | 9,1× |
| [Kungi — How a Steam Train works](https://www.youtube.com/watch?v=Q8xsSCoYxaU) (3:14, kênh 25 ngày) | 215.284 | +28K | ~270× sub |

**Vì sao thắng / bản lề (INFERRED):**
- **S16 không phải hit ăn may.** Mildly Elsewhere có 5 bản ≥1M liên tiếp. Bản thắng nhất có **mối nguy chết người và cô độc** ("Nobody Saw Him Go", "Somebody Just Pressed the Top Floor"). Các bản có mối nguy hài hước ("Hot Tub Sliding Down a Ski Slope", "Nobody Driving the Boat") chỉ đạt 0,7–1,0×. **Bản lề: mối nguy phải cụ thể, đến từ cơ chế thật, và người xem tin là có thể chết.**
- **S5 sống lại khi có "nước + quy mô cả ngôi nhà"**: hồ sóng bao quanh nhà, cầu trượt xuyên bể cá mập. Đích đến là trải nghiệm ai cũng muốn có.
- **S15 chững:** chưa có bản thứ 3. Theo dõi 2 vòng nữa.
- **Kungi:** kênh 25 ngày, ~3 phút, tiêu đề phẳng "How a [phương tiện] Works" đạt 200K+ với 787 sub. Đây là bằng chứng cho **kênh dài "3D history & engineering"** của ta: không cần hook giật gân nếu vật thể đủ to và quen (tàu hơi nước, máy xúc, tàu lớn nhất).
- Fault Lines Official có 1 Short chó/mèo đạt 123K (1.924× trung vị), nhưng đó không phải explainer. Đây là lane drift, không tính.

**Đối thủ mới (B):** không đạt chuẩn. Kungi được thêm với role `new`, "chưa đạt chuẩn B".
**Trend:** S16 hot · **S5 → hot** · S13 hot · S15 hot (chững) · S11, S6, S3 hot · S14, S17, S12 watching · S1 declining.

**Ý tưởng gốc:**
1. **"He's Inside the Car Wash, and the Brushes Just Started"**: S16, mặt cắt cơ chế máy rửa xe, nhân vật gốc. Ưu tiên số 1.
2. **"He's Cleaning the Dam Gate, and Nobody Knows It's About to Open"**: S16, mối nguy chết người + cô độc, cơ chế cửa xả đập thật; dẫn sang kênh dài.
3. **"How a Tarp in Your Backyard Becomes a River That Flows Through Every Room"**: S5, nước + quy mô cả ngôi nhà, công trình gốc bằng Blender.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** nếu muốn vòng sau chạy bằng API. Đây là vòng dự phòng thứ 24. Thiếu API thì không có view của Shorts từ trang tìm kiếm và không tìm được kênh 0–30 ngày theo luật B một cách đầy đủ.
- Vòng sau: mở About của **Quangg Replay** (MC-L1), theo dõi Kungi (nâng lên `leader`), và xem S15 có bản thứ 3 hay không.
