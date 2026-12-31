# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 31/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang/RSS công khai YouTube, 31/12/2026 ~11:55–12:05 UTC = 18:55–19:05 VN) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-31/`:
- `channel_summary.csv`: trung vị theo định dạng của cả **65/65** kênh watchlist.
- `key_videos.csv`: video nổi bật, kèm số vòng 30/12 và mức tăng.
- `search_and_about.csv`: 6 trang tìm kiếm "this week", 4 trang About, 2 RSS kiểm lane.

## 0. Nguồn dữ liệu và giới hạn

- **API YouTube: không chạy được** (vòng thứ 26 liên tiếp). Blender/MCP trên PC đang tắt (`localhost:9876` từ chối kết nối). Không đọc `.env`, không gọi API, không đụng tới key.
- **Algrow: không dùng** dưới bất kỳ hình thức nào (OWNER 24/12).
- **Dự phòng bằng trang công khai** qua built-in browser: **77/80 lượt tải**:
  - 1 trang tìm kiếm + 65 RSS + 5 tìm kiếm + 4 About + 2 RSS kiểm lane.
  - Lần đọc RSS đầu bị lỗi parser (TrustedHTML). 65 feed được đọc lại từ cache của trình duyệt (`only-if-cached`), nên không tốn thêm lượt tải mạng.
  - Không gặp 403/429/CAPTCHA hay cảnh báo nào.
- Vòng 30/12 chạy lúc ~11:55 UTC, nên mọi mức "tăng" dưới đây là **tăng thật trong 24 giờ**.
- Chưa xem video hay thumbnail nào. Mọi phần "vì sao thắng" là INFERRED từ tiêu đề và số liệu.
- Trang tìm kiếm không hiện view của Shorts, nên số view Shorts chỉ có cho kênh trong watchlist (qua RSS).

## Tín hiệu mạnh nhất vòng này

1. **MC-L1, jackthequilla (kênh cũ, 20,4K sub):** "I Survived 100 Days as [khủng long bên thứ ba]" đạt **929.964 sau ~1 ngày** (≈45× sub, ≈90× trung vị video dài của kênh). Cả 5 video "100 Days as [quái vật]" của kênh đều vượt xa các video cũ ("Idiots…" chỉ 1,7K–12,5K). **Trend mới: S13 "đóng vai chính con quái"** → watching.
2. **MC-S2, TeardownTown:** [1 to 5000 Tridents VS Giant Steve](https://www.youtube.com/shorts/yqezom6FvPA) đạt **1.133.990 sau 21 giờ = 4,9×**. Đây là Short ≥1M thứ 4 của kênh trong 5 ngày. Saws vẫn +465K/24 giờ (lên 2,75M). CuBerry "Which Sun…" vượt **1,07M sau 36 giờ**.
3. **X-S1, S5 tăng tốc ở kênh thứ 2:** Mildly Elsewhere [Jet-Ski Through Every Back Yard…](https://www.youtube.com/shorts/hEZZRJ9aPKg) **vượt 1,0M sau 40 giờ (+337K)**. "Ditch Through His Living Room" 847K (+269K). Bản mới "Water-Ski Behind the Bus" 472K = 5,3×.
4. **X-S1, S17 mạnh lên:** The Cross Section [What If You Carpet-Bombed a Desert With Trees?](https://www.youtube.com/shorts/IT31yQc1d8I) đạt **210K sau 36 giờ = 38× trung vị**. Đây là bản "What If" thứ 4 liên tiếp ≥5× ở cùng kênh.
5. **X-S1, Zack D. Films:** "Why He Cheered For Every Graduate" đạt 9,04M (+1,26M/24 giờ, giảm tốc từ +3,11M hôm qua).

**Trend mới:**
- **MC-L1 S13** "I Survived 100 Days as [QUÁI VẬT]" → **watching**.

**Trend đổi trạng thái:**
- **X-S1 S16** hot → **declining**. Không có bản thắng mới, và Mildly Elsewhere đã chuyển sang khung S5.
- **MC-S2 S6, S9, S10, S11** → **expired** (3 vòng 29–31/12 không thấy lại).
- **MC-S2 S1** hot → **declining**. Sẽ expired nếu 01/01 vẫn không thấy.
- **MC-S2 S12** vẫn **watching**, nhưng đang mạnh lên (Helmet +176K, tăng tốc).

**Đối thủ mới (luật B): không kênh nào đạt chuẩn.**
- Đã thêm **Engines in the Wild** (X-S1) với role `new`, ghi rõ "chưa đạt chuẩn B":
  - lập 26/12/2026, tức mới 5 ngày (About, OBSERVED);
  - 5 video, mỗi ngày 1 video ~3 phút "How a [phương tiện] Works | 3D Animation";
  - 113.478 view với 255 sub (~445×);
  - chưa có video ≥1M.
- Đã thêm **jackthequilla** (MC-L1) với role `leader`. Kênh lập 16/08/2025 nên không phải luật B; thêm vì có video thắng vượt trội.
- Kiểm About **Luke TheNotable**: lập 2008, 4,86M sub → không phải đối thủ mới.
- Không có role `new` nào từ hôm qua cần nâng lên `leader`.

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Thay đổi so với 30/12 (OBSERVED, +24 giờ):**
| Video | 31/12 | Tăng /24 giờ | × trung vị |
|---|---|---|---|
| [jackthequilla — 100 Days as [khủng long bên thứ ba]](https://www.youtube.com/watch?v=bJ039k_nNKU) (46:05) | **929.964 / ~1 ngày** | mới | ~90× |
| [jackthequilla — 100 Days as [kaiju bên thứ ba]](https://www.youtube.com/watch?v=vwUwbaLRUGc) | 1.825.162 / 36 ngày | — | ~180× |
| [Forge Labs — Who Can Survive Alaska … ULTRA REALISTIC](https://www.youtube.com/watch?v=vjpC417t0Xo) | 3.109.761 | +86K | 0,9× |
| Luke TheNotable — 100 Days - [nhân vật bên thứ ba] (tìm kiếm) | 749.824 / 6 ngày | +24K (giảm tốc) | — |
| aCookieGod — Minecraft But Health = Mob Size | 700.204 | +15K | 0,7× |
| disruptive builds — Surviving in an Abandoned HYDROELECTRIC DAM | 471.273 | +16K | 1,6× |
| KiraMC / Siro Official — 100 ngày cùng bạn bè (tiếng Việt, tìm kiếm) | 339.529 / 2 ngày; 314.794 / 6 ngày | — | — |
| Tomatikk — Barrel at the Bottom of the Ocean | 273.721 | +17,5K | 0,9× |
| Desesko — 100 Days UNDERGROUND (tìm kiếm) | 204.017 / 5 ngày | +27K | — |
| LockDownLife — 1 Achievement = 1 Ability Unlocked | 196.024 | +24K | 0,3× |
| disruptive builds — Restoring … DAM | 129.024 | +13K | 0,4× |

**Vì sao thắng / bản lề (INFERRED):**
- **Đảo vai: người chơi *là* con quái (S13).** jackthequilla chỉ đổi khung, từ "đội ngốc đánh boss" sang "100 ngày làm quái vật", và nhảy từ ~10K lên 0,65–1,8M mỗi video. "100 Days" cho cấu trúc tiến hoá theo ngày (S2). Quái vật nổi tiếng là thumbnail có sẵn, nhưng đó là IP của người khác, ta không dùng.
- **Bản lề cho ta:** dùng **thực thể gốc của chính vũ trụ MC-L2** (ví dụ Lantern Keeper). Một video vừa là phim sinh tồn 100 ngày (MC-L1), vừa giới thiệu quái vật cho lane kinh dị (MC-L2).
- Nhóm Việt Nam (KiraMC, Siro) với "100 ngày cùng bạn thân" đạt 300K+ sau 2–6 ngày. Dàn nhân vật quen là động lực chính. Đây là tín hiệu thị trường, ta chưa nên làm tiếng Việt.
- S12 (luật thế giới gắn vào hành động người chơi) không có bản thắng mới. Carvs không có trong tìm kiếm hôm nay.

**Đối thủ mới (B):** không có. jackthequilla được thêm làm `leader` (kênh cũ).
**Trend:** S2, S3, S5 hot · **S13 mới → watching** · S4 watching · S12 hot (không có bằng chứng mới).

**Ý tưởng gốc:**
1. **"I Survived 100 Days as THE LANTERN KEEPER in Minecraft"** (S13 + S2): quái gốc của ta; cứ 10 ngày mở 1 năng lực (đèn tắt thì đi nhanh hơn, nghe được bước chân…); con mồi là dàn nhân vật gốc. **Ưu tiên số 1**, vì nối được L1 và L2.
2. **"I Survived 100 Days But Every Step I Take Freezes the World Behind Me"** (S12 + S3). Giữ.
3. **"I Have 100 Days to Relight All 40 Lighthouses Before the Fog Comes"**: mục tiêu đếm được. Giữ.

---

## MC-L2 — Kinh dị sinh tồn, thực thể gốc

**Thay đổi so với 30/12 (OBSERVED, +24 giờ):**
| Video | 31/12 | Tăng /24 giờ | × trung vị |
|---|---|---|---|
| [Swayle — Sea Eater Mod Is TERRIFYING...](https://www.youtube.com/watch?v=UpzAMxKijhA) | 958.760 | +19K | 1,5× |
| Swayle — I Found Something WORSE Than the Sea Eater... | 463.453 | +22K | 0,7× |
| Swayle — I STILL Can't Believe This Horror Mod Exists... | 77.304 | +4K | 0,1× |
| [Vivilly — Far Lands Horror Mod is TERRIFYING...](https://www.youtube.com/watch?v=hDKJwf3sjBY) (tìm kiếm) | 426.686 | +23K | — |
| [Syllo — EAHOgYogZiw (2 tiêu đề, xem dưới)](https://www.youtube.com/watch?v=EAHOgYogZiw) | 315.566 | +71K | 1,7× |
| [Vivilly — MANNEQUIN Horror Mod UPDATE is DISTURBING...](https://www.youtube.com/watch?v=VDFDTns-RaE) (tìm kiếm) | 241.636 | +25K (giảm từ +66K) | — |
| Dooy — Minecraft, But Everything I Touch Turns To [đồ chơi] | 229.043 | +54K | 7,5× |
| Puff — This New Horror Mod Can't be REAL.. (tìm kiếm) | 17.030 / 15 giờ | mới | — |
| quisshy ai — Which AI Can Create The Scariest Horror Mod? (tìm kiếm) | 18.784 / 18 giờ | mới | — |
| Covey — Short "Full video 👇" | 1.182.563 | +27K | 9,0× (Short) |

**Vì sao thắng / bản lề (INFERRED):**
- **Syllo đang thử A/B tiêu đề.** Cùng ID video, RSS ghi "Something is Knocking at Night...", còn trang tìm kiếm hiện "Something is Taking The Villagers...". Video vẫn +71K/ngày. **Bản lề:** mỗi tập của ta chuẩn bị 2 lời hứa, một về âm thanh ("knocks") và một về mất mát ("taking the villagers"), dùng tính năng thử tiêu đề khi owner đăng.
- Bản "UPDATE" (S4) giảm tốc nhanh: +66K → +25K. Một luật mới chỉ giữ được ~2 ngày, nên phần 2 phải có quái hoặc luật mới thấy ngay trên tiêu đề (bài học Swayle hôm qua).
- Góc "AI tự làm mod kinh dị" mới xuất hiện ở 1 video nhỏ. Chỉ ghi nhận, chưa thành trend.
- S16 (Giáng sinh) vòng này không thấy bản mới. Sẽ expired nếu 01/01 cũng không thấy.

**Đối thủ mới (B):** không có. Mob + (1,47M, +158K) vẫn bị loại vì không thuộc lane (đã kiểm 29/12).
**Trend:** S10, S15 hot · S4 watching (giảm tốc) · S2 declining (Syllo vẫn sống) · S11, S13 watching · S16 declining.

**Ý tưởng gốc:**
1. **"The Lantern Keeper UPDATE Is Even WORSE..."**: phần 2 thêm luật mới thấy ngay. Làm sau tập "100 Days as THE LANTERN KEEPER" của MC-L1 để 2 video kéo view cho nhau.
2. **"Something Knocks Twice Before It Comes In..."**, tiêu đề B: **"Something Is Taking Everyone Who Answers the Door..."**: luật âm thanh rõ, chuẩn bị sẵn 2 tiêu đề để thử.
3. **"Minecraft's Edge-of-the-World Horror Mod is TERRIFYING..."**: S10, giữ.

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi so với 30/12 (OBSERVED, +24 giờ):**
| Video | 31/12 | Tăng /24 giờ | × trung vị |
|---|---|---|---|
| [Mochi & Pals — Who can build the best house in 10 seconds?](https://www.youtube.com/shorts/vqRZyfmPN-Y) | 491.950 | +0,7K (dừng) | 13,6× |
| Yam — Which Steve Fits Through The Gap? | 672.500 | +28K | 8,8× |
| Yam — Which Steve Can Stop the Treadmill? | 198.685 / 5,8 ngày | +39K | 2,6× |
| [Mega Cascade — They Can't See Him... Can YOU?](https://www.youtube.com/shorts/Ufk2nK12b4I) | 302.747 | +2K | 12,1× |
| Mega Cascade — This Dog Can't See RED! (Color Floor) | 57.609 / 16 giờ | mới | 2,3× |
| Gargamel Land — Every Time He Said "Later"… | 359.563 / 5 ngày | — | 4,3× |

**Vì sao thắng / bản lề (INFERRED):**
- Ngày thứ 3 liên tiếp **không có Short mới nào ≥3× trung vị** trong 5 kênh của lane. Mega Cascade lặp lại công thức "con vật không thấy màu" (2,3× sau 16 giờ), cho thấy **luật nhìn/màu sắc** vẫn là móc câu riêng của kênh.
- Trên trang tìm kiếm, câu hỏi thẳng cho người xem tiếp tục xuất hiện: "Which One Would You Jump Into?", "What Can Get Past Your Minecraft Wall?", và bản tiếng Việt "1 triệu người đấu 1 Warden". **Bản lề:** kết thúc Short bằng một lựa chọn cho người xem, kèm đáp án ở giây cuối.

**Đối thủ mới (B):** không có (trang tìm kiếm không hiện view Shorts).
**Trend:** S1 hot · S9 hot · S10 hot · S7 declining (Yam vẫn +39K).

**Ý tưởng gốc:**
1. **"1,000 Lab Bots, 1 Is Secretly Broken. Can YOU Find It?"**: S10, giữ.
2. **"Only One Lab Bot Can See the Invisible Floor. Which One?"**: S10 + luật nhìn, dàn nhân vật gốc.
3. **"Who Can Stay on the Spinning Floor the Longest?"**: S1, giữ.

---

## MC-S2 — Vật lý/satisfying Blender, mascot gốc

**Thay đổi so với 30/12 (OBSERVED, +24 giờ):**
| Video | 31/12 | Tăng /24 giờ | × trung vị |
|---|---|---|---|
| [TeardownTown — 1 to 5000 Tridents VS Giant Steve](https://www.youtube.com/shorts/yqezom6FvPA) | **1.133.990 / 21 giờ** | mới | 4,9× |
| [TeardownTown — 1 to 5000 Saws VS Giant Steve](https://www.youtube.com/shorts/0By2MJ__td8) | 2.745.231 / 4,7 ngày | **+465K** | 11,8× |
| [TeardownTown — 1 to 5000 Dripstones VS Giant Steve!](https://www.youtube.com/shorts/M93rSRrCajM) | 1.304.000 | +249K | 5,6× |
| TeardownTown — 1 to 5000 [vũ khí phim] VS Giant Steve | 2.081.677 | +49K (dừng) | 9,0× |
| [CuBerry — Which Sun Will Destroy All Zombie?](https://www.youtube.com/shorts/CafWKl0luzA) | **1.068.049 / 36 giờ** | +324K | 4,6× |
| [TeardownTown — Which Helmet Will Survive a Giant [vũ khí phim]?](https://www.youtube.com/shorts/n7QzKPBYuss) | 917.142 / 6,7 ngày | **+176K (tăng tốc)** | 4,0× |
| Voxelizer — Which Planet Will Destroy ALL Zombies? | 625.726 | +25K | 3,7× |
| Craft Lab3D — Minecraft's Most Dangerous Factory | 516.949 | +61K | 2,6× |
| ArtikAnimates — Can Any Wheel Climb Stairs …? | 2.119.686 | +11K (dừng) | 37,4× |

**Vì sao thắng / bản lề (INFERRED):**
- **S8 vẫn là máy ra view, nhưng rất đông.**
  - TeardownTown có 4 Short ≥1M trong 5 ngày.
  - Trang tìm kiếm có ≥10 tiêu đề chép khung (Fireworks, Amethysts, Ender Crystals, 1000 TNT…).
  - Vật **sắc/nhọn, rõ hình** (đinh ba, nhũ đá, cưa) tiếp tục thắng vật tròn.
- **S12 (phe phòng thủ) mạnh lên.** Helmet tăng tốc ở ngày 7 (+151K → +176K). Đã có người làm **"Can Giant Steve Survive 150 Falling Anvils?"**, rất gần ý tưởng "Which Shell Will Survive the Giant Anvil?" của ta. **Bản lề:** làm sớm và đổi vật rơi (búa máy, con lăn) để khác biệt.
- Dọn trend: 4 khung soft body/độ nhớt/meme/độ phân giải (S6, S9, S10, S11) **expired**. S1 xuống declining. Lane đang dồn về phá huỷ (S8) và phòng thủ (S12).

**Đối thủ mới (B):** không có.
**Trend:** S8 hot (đông) · S12 watching (mạnh lên) · S2, S5 watching · **S1 → declining** · **S6, S9, S10, S11 → expired**.

**Ý tưởng gốc:**
1. **"Which Shell Will Survive the Giant Hydraulic Press?"**: S12. Mascot gốc với 6 loại vỏ (gỗ, đá, kính, cao su, thép, thạch), Blender cell fracture. Đổi từ đe sang máy ép để khác bản "150 Falling Anvils". **Ưu tiên số 1.**
2. **"1 to 5000 Icicles VS Giant [Mascot]"**: S8 với vật sắc, rõ hình; mascot gốc làm người khổng lồ.
3. **"Upgrading [Mascot]'s Armor VS a Giant Saw Blade"**: S12 dạng thang nâng cấp (gỗ → kim cương gốc). Có thể làm bản tiếp theo của ý tưởng 1.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Thay đổi so với 30/12 (OBSERVED, +24 giờ):**
| Video | 31/12 | Tăng /24 giờ | × trung vị |
|---|---|---|---|
| [Zack D. Films — Why He Cheered For Every Graduate](https://www.youtube.com/shorts/nP2vdlUkT1g) | 9.040.550 / 68 giờ | +1,26M (giảm tốc) | 4,5× |
| Zack D. Films — Why Pigeons Bob Their Heads | 3.507.767 / 46 giờ | — | 1,7× |
| [Mildly Elsewhere — Jet-Ski Through Every Back Yard…, Except Gary's](https://www.youtube.com/shorts/hEZZRJ9aPKg) | **1.006.981 / 40 giờ** | **+337K** | 11,2× |
| Mildly Elsewhere — Dug a Ditch Through His Living Room… | 846.899 | +269K | 9,4× |
| Mildly Elsewhere — He Won't Let You Stand on the Bus, So You Water-Ski Behind It | 471.805 / 41 giờ | — | 5,3× |
| Mildly Elsewhere — Stuck Halfway Down the Zip Line (S16) | 382.225 | +9K (dừng) | 4,3× |
| [The Building Box — Never Ending Wave Pool Around Your House](https://www.youtube.com/shorts/usGLUrzZXjo) | 1.955.937 | +93K (giảm tốc) | 42,6× |
| The Building Box — Active Volcano Becomes A Lava River In Your Backyard | 376.152 | — | 8,2× |
| [Its Built Different — They Demolished the Wrong House](https://www.youtube.com/shorts/oZUbabIfyB4) | 527.332 / 37 giờ | **+359K** | 7,4× |
| Its Built Different — Why Road Reflectors Clean Themselves | 1.576.545 | +97K | 22,2× |
| SOME TIP — Concrete Vibration (No vs Proper vs Over) | 1.605.364 | **+121K (tăng tốc lại)** | 28,1× |
| SOME TIP — Happy New Year 2027 (cảm xúc) | 1.349.040 / 32 giờ | — | 23,6× |
| [The Cross Section — What If You Carpet-Bombed a Desert With Trees?](https://www.youtube.com/shorts/IT31yQc1d8I) | **210.262 / 36 giờ** | +137K | 38,3× |
| Engines in the Wild — How a Truck Works (3D, ~3 phút) | 59.865 / 20 giờ | mới | — |
| Demystifying Science — Do We Know How Anesthesia Works Yet? (3D, 12:28) | 1.275.117 | +138K | — |

**Vì sao thắng / bản lề (INFERRED):**
- **S5 là khung mạnh nhất lane tuần này.** Nước, xe hoặc dòng chảy đi **xuyên qua nơi người ta sống** (sân sau, phòng khách, cả con phố). Mildly Elsewhere bỏ khung S16 và có ngay 3 Short ≥5×. Chi tiết người thật ("Except Gary's") làm câu chuyện gần gũi.
- **S16 hết đà:** không có bản mới thắng, và bản cũ đã dừng → declining.
- **S17 "What If [công trình] + [thứ phi lý]"** có 4 bản liên tiếp ≥5× ở một kênh nhỏ, bản mới nhất 38× trung vị. Vẫn chỉ 1 kênh nên chưa phải hot. Đây là cơ hội rõ nhất để **đi trước trend**.
- **S3 bị nhân bản:** Engines in the Wild lập mới 5 ngày đã đăng 5 video "How a [X] Works | 3D Animation" mỗi ngày. Kungi cũng làm khung này. Cạnh tranh ở bản ~3 phút đang tăng. Kênh dài của ta nên chọn chủ đề "bên trong thứ người xem tò mò" (Demystifying Science: thuốc mê 1,28M), thay vì phương tiện quen thuộc.
- **"They Demolished the Wrong House" (+359K):** chuyện nhầm lẫn có thật, giải thích bằng 3D. Đây là biến thể mới của Its Built Different, cần theo dõi.

**Đối thủ mới (B):** Engines in the Wild được thêm với role `new`, **chưa đạt chuẩn B** (5 ngày tuổi, chưa có video ≥1M). Kungi giữ `leader`.
**Trend:** S5 hot (tăng tốc) · S3, S13, S6 hot · **S16 → declining** · S17 watching (mạnh lên) · S15, S14, S12 watching · S11 hot · S1 declining.

**Ý tưởng gốc:**
1. **"How a Burst Water Main Under Your Street Becomes a River Through Every Kitchen"**: S5, nước chảy xuyên qua nơi ở, mặt cắt 3D, công trình gốc. **Ưu tiên số 1** (thay cho ý tưởng S16 "car wash" vì S16 đã declining).
2. **"What If a Skyscraper Was Held Up by Balloons?"**: S17, công trình + thứ phi lý, có cơ chế vật lý giải thích được.
3. **"Bolt Tightening Explained: Loose vs Right vs Over-Torqued (3D Cross Section)"**: S15 đủ 3 mức. Giữ, vì Concrete Vibration vẫn tăng tốc lại ở ngày 6.

---

## Việc cần owner

- **Bật Blender 5.2 + MCP trên PC** nếu muốn vòng sau chạy bằng API. Đây là vòng dự phòng thứ 26. Thiếu API thì không có view Shorts từ trang tìm kiếm, và không quét được kênh 0–30 ngày theo luật B một cách đầy đủ.
- **Quyết định nội dung (OWNER):** có làm tập MC-L1 "100 Days as [thực thể gốc của ta]" (S13) làm cầu nối sang MC-L2 không? Tôi chỉ đề xuất, chưa đưa vào kế hoạch sản xuất.
- Vòng sau:
  - xem MC-S2 S12 có kênh thứ 2 ≥3× không;
  - xem X-S1 S17 có kênh thứ 2 không;
  - xem MC-L2 S16 và MC-S2 S1 có expired không;
  - kiểm Protagnst (MC-L1), còn nợ từ 30/12.
