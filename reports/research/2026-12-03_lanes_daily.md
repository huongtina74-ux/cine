# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 03/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 03/12/2026 ~11:49–11:54 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-03/`:
- `watch_resnapshot_24h.csv`: 39 video (27 chụp lại + 12 mới). **Cách lần chụp 02/12 đúng ~24 giờ → tăng trưởng 24 giờ thật, vòng thứ 2 liên tiếp** → lần đầu so được **tốc độ hôm nay với hôm qua** (tăng tốc / phẳng / giảm tốc).
- `channel_tab_highlights.csv`: 33 tab kênh.
- `search_hits.csv`: 7 tìm kiếm (lọc "tuần này") + 1 trang hashtag.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 9 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API → **không xác minh được ngày tạo kênh** → phần B không thể đạt chuẩn.
- **Algrow: KHÔNG dùng được.** `/api/viral-videos` vẫn `401 auth_required`.
- **Dự phòng:** trang công khai trong trình duyệt tích hợp, ~3 giây/lượt, **đúng 80/80 lượt tải**: 39 watch, 33 tab kênh (+1 thử), 7 tìm kiếm, 1 hashtag.
- **Tiến bộ:** tìm kiếm thường + lọc "tuần này" **có trả Shorts** (hôm qua bộ lọc Shorts trả 0). Shorts trong kết quả không có tên kênh/tuổi, nhưng đủ để phát hiện. Trang `/hashtag/minecraftshorts` vô dụng (5 video cũ).

## Tín hiệu mạnh nhất vòng này

1. **X-S1: [He Wrapped His Cabin in Foil Before a Wildfire](https://www.youtube.com/shorts/8RoN7jxYNJM)**
   - 7.041.298 view (OBSERVED), **+527K/24 giờ, phẳng ở ngày 7** (hôm qua +534K).
   - Đây là video duy nhất trong 5 ngách chưa giảm tốc.
2. **MC-L1: [aCookieGod — I Survived 100 Days in EXPANDING BIOMES](https://www.youtube.com/watch?v=c5Ij6Dl5n84)**
   - **1.017.337 sau 96 giờ** (1h02), tức ~254K/ngày.
   - Video 100 Days dài duy nhất tuần này vượt 1M.
3. **Bài học chung (OBSERVED 24 giờ, INFERRED kết luận): hit Shorts Minecraft chết rất nhanh.**
   | Video | +24 giờ hôm qua | +24 giờ hôm nay | Tuổi |
   |---|---|---|---|
   | Craft Lab JAIL | ~+450K | **+97K** | ngày 4 |
   | Upgrading Wheel | — | **+7,8K** | ngày 3 |
   | Blendverse "make it to the end" | +73K | **+12,5K** | ngày 4 |
   | Mochi "Never dig" | — | **+7,5K** | ngày 2 |
   - Ngoại lệ: những video có **thang so sánh + nhân vật** vẫn sống ở tuần 2 ("Mars vs Every Size Steve" +194K ở ngày 14).

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng 24 giờ (OBSERVED 02/12 → 03/12):**
| Video | 03/12 | +24 giờ | Hôm qua | Xu hướng |
|---|---|---|---|---|
| [PaYuDan — THE LOCUST Anomaly](https://www.youtube.com/watch?v=TE3HKysiFWw) | 2.693.032 | +116K | +125K | phẳng |
| [Forge Labs — Appalachian](https://www.youtube.com/watch?v=3sRUyWxVeWA) | 2.434.585 | +85K | +83K | **phẳng** (đuôi dài nhất) |
| [LockDownLife — Safest Room (again)](https://www.youtube.com/watch?v=nTvnkOSC1P0) | 653.300 | +71K | ~+84K (tab) | giảm nhẹ |
| Dagar — REALISTIC POOL | 4.150.698 | +42,5K | +48K | giảm |
| Nacho — Every MINUTE More Realistic | 4.093.694 | +42K | +41K | phẳng |
| SoyCubo — ULTRA REALISTIC | 2.899.291 | +32K | +34K | phẳng |
| Blazzy — One Block Gets Realistic | 807.200 | +15K | +19K | giảm |

**Watchlist:** McDoubleAA "Every Tree Farm" 109K / 5 ngày; Tomatikk "Wild Savannah" 87K / 7 ngày; Day Zero, SirCloaked không đăng mới.

**Video vượt trội (A):** không có trong watchlist.

**Video bùng nổ (C), ngoài watchlist:**
- [aCookieGod — EXPANDING BIOMES](https://www.youtube.com/watch?v=c5Ij6Dl5n84): 1.017.337 / 4 ngày. Video ≥1M thứ 2 của kênh trong tháng (trước đó "REAL LIFE One Block" 1,2M).
- Luke TheNotable "100 Days - [Better On Bedrock]" 694.383 / 7 ngày (modpack, sub chưa đo).
- Các bản "100 Days as [vai]" tuần này đều <200K: Woocified 194K, MaxCraft "LETHAL APE" 103K, Doublesal "CAVEMAN" 87K / 1 ngày.

**Vì sao thắng / bản lề (INFERRED, chưa xem video):**
- **EXPANDING BIOMES:** thế giới tự lớn lên/biến đổi theo ngày → mỗi mốc 10 ngày có cảnh mới để "trả thưởng". Cùng họ với Nacho "Every MINUTE Gets MORE REALISTIC" (S9), giờ đã có 3 kênh trong MC-L1 → **S9 lên hot**.
- Cụm REALISTIC (S4) không có video mới tuần này, chỉ còn đuôi view → **declining**.
- **Bản lề:** "100 Days, but the World [lớn lên / đổi mùa / chìm dần] Every Day". Biến số tăng đều nhìn thấy được trên màn hình, rất hợp Blender.

**Đối thủ mới (B):** không có kênh xác minh được 0–30 ngày (không có API).
- **Ứng viên vòng sau:** aCookieGod (2 video ≥1M đúng định dạng trong tháng; chưa có channel_id/ngày tạo nên chưa ghi watchlist).

**Trend:**
- **Lên:** S9 watching → **hot**.
- **Hạ:** S2 → watching; S3 → watching; S4 → declining; S7 → watching.
- **Giữ:** S5, S8 hot (đều phẳng); S6 watching. S10 vòng 1 không thấy lại.

**Ý tưởng gốc:**
1. *100 Days, but My Island Grows Every Day*: S9 (leo thang). Ngày 1 chỉ 1 ô đất, ngày 100 là cả lục địa; mỗi 10 ngày có 1 biome gốc mới kèm một mối nguy mới.
2. *I Survived 100 Days While One Block Slowly Became Real* (giữ). Ghép S9 với đuôi S7.
3. *100 Days as the Last Lighthouse Keeper* (giữ): S2 nay đã hạ watching, nên chỉ dùng nếu ghép với S9 ("…and the Fog Gets Closer Every Day").

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**Thay đổi (OBSERVED):**
- [al1 — SCP: VOID](https://www.youtube.com/watch?v=_7NVTLmJvjU): **1.009.832 / 96 giờ** (+107K, giảm từ +146K). Tab kênh nay cũng hiện tiêu đề mới "SCP: VOID" → kênh đã chốt tiêu đề ngắn.
- al1 "UPDATED GOD MOD" 912K (+17K, đứng).
- Syllo "Desert" 132K / 9 ngày. Nefloq "Food Chain" 53K / 6 ngày. Jemario "shiver me timbers" 106K / 3 ngày. ENF1NITY "Something Giant…" 14K / 4 ngày (yếu).

**Video vượt trội (A):** không có.

**Video bùng nổ (C), ngoài watchlist (tìm "minecraft horror", tuần này):**
| Video | View | Tuổi |
|---|---|---|
| [Swayle — Why Is Nobody Talking About This Horror Mod…](https://www.youtube.com/watch?v=mS_Hi_YbwLg) | **667.400** | 82 giờ (35 phút) |
| Swayle — This Thing Shouldn't Exist in Minecraft... | 347.680 | 4 ngày |
| Vivilly — it looked straight at me... | 405.861 | 4 ngày |
| LookOut — Jerry HORROR MOD | 781.919 | 7 ngày (nhân vật bên thứ ba) |

**Vì sao thắng / bản lề (INFERRED):**
- Swayle có 2 video cùng tuần đều mạnh. Lời hứa là **"bí mật bị bỏ quên"** chứ không phải "nó đang săn tôi" → mở **S10 (watching)**.
- Phần lớn các video này là review mod của người khác → ta chỉ lấy khung tò mò.
- **Bản lề:** "Why Does Nobody Talk About [nơi/thực thể gốc]…" kể như một lời đồn trong vũ trụ của ta, mở bằng "hồ sơ" (khớp S9 của al1).

**Đối thủ mới (B):** không có. Ứng viên: Swayle (sub/ngày tạo chưa đo).

**Trend:**
- **Bắt đầu:** S10 (watching).
- **Hạ:** S2 → declining; S5 → watching; S8 → declining.
- **Giữ:** S9 watching (1M nhưng vẫn 1 kênh).
- **Vòng không thấy lại:** S3 (vòng 1), S6 (vòng 1), S7 (vòng 2).

**Ý tưởng gốc:**
1. *Why Does Nobody Talk About the Lighthouse at World's Edge…*: S10 × S9. Ghép vũ trụ chung với ý tưởng MC-L1.
2. *We Were Hired to Find What Escaped the Lighthouse...* (giữ S9).
3. *We Found Footprints That Don't Belong to Any Mob...* (giữ).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Thay đổi (OBSERVED):**
- **Mochi:** "Never dig straight down…" 100.953 / 49 giờ (+7,5K → **dừng**, ≈1× trung vị). Tập "Who can stack the most on their head?" 14K (tab).
- **Cube Clash bỏ khung NOOB vs PRO:** Short mới "Can a $1 MIRROR Beat a $10 BILLION Space Laser?!" 2.309 / 13 giờ.
- **Mega Cascade bỏ khung mob khổng lồ:** "Removed Herobrine?…" 1,8K. "Pig" dừng ở 491K (+1,6K).
- **HamsterWorker:** "STAR WARS BUILD BATTLE" 162K, "CAKE" 105K.
- **Ngoài watchlist (tìm tuần này):** Carrot Shorts "Which Liquid Climbs the Highest in Minecraft?" **93.523 / 27 giờ** (36 giây; sub chưa đo).

**Video vượt trội (A):** không có.

**Vì sao thắng (INFERRED):**
- Ngách đang "tán loạn": 3/4 kênh watchlist đổi format trong tuần, tức là chính họ thấy khung cũ hết sức.
- Câu hỏi dự đoán **"Which [X] … the Highest/Farthest?"** (Carrot) là khung "Who can" **không cần nhân vật**, chỉ cần vật lý → gần với L2 của MC-S2.
- **Bản lề:** giữ dàn nhân vật gốc nhưng cho mỗi người cầm 1 "vật thể" khác nhau: "Whose [chất lỏng/khối] climbs the highest?". Người xem chọn phe trong 1 giây đầu.

**Đối thủ mới (B):** không tìm được. Ứng viên: Carrot Shorts (cần xác minh).

**Trend:**
- **Hạ:** S5 → declining.
- **Giữ:** S1 watching; S3 declining (expired nếu vòng sau không thấy); S6 watching (một lần, đã dừng).

**Ý tưởng gốc:**
1. *Whose potion climbs the highest?*: 4 nhân vật gốc, mỗi người 1 chất lỏng màu, 25–30 giây, kết bằng một chất lỏng bất ngờ.
2. *Who can catch the falling giant [mascot]?* (giữ).
3. *Never ring the bell at midnight…* (giữ; cầu nối sang MC-L2). Lưu ý: S6 chỉ thắng 1 lần, nên làm 1 bản thử chứ không làm series.

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

**Video vượt trội (A):**
| Video | View (OBSERVED) | Tuổi | Luật |
|---|---|---|---|
| [Ender — Minecraft Vs Real Barrier](https://www.youtube.com/shorts/FneNvxE5Bts) | **339.272** | 6,8 ngày | **17× sub** (19,4K), ≈3,4× trung vị 8 Short (~100K) |
| [Craft Lab3D — Steve Goes to JAIL](https://www.youtube.com/shorts/fho64YZLnEo) | 1.651.757 | 100 giờ | đã ghi hôm qua; nay **+97K (sụp)** |
| Squishy3D — Minecraft vs Real Life (wait for the Golden Carrot) | 30K (tab) | ? | 44× sub (681) |

**Tăng trưởng 24 giờ (OBSERVED):**
| Video | 03/12 | +24 giờ | Hôm qua | Xu hướng |
|---|---|---|---|---|
| [Mars vs Every Size Steve](https://www.youtube.com/shorts/dh7igxQOUvk) | 3.873.948 | **+194K** | +227K | giảm nhẹ, vẫn mạnh ở ngày 14 |
| How Many Earths | 1.507.973 | +55K | +57K | phẳng |
| VOXCRASH "Creeper → Cat" | 1.291.212 | +25K | +30K | giảm |
| Ender "Real Ladder" | 189.807 | +15K | ~+98K | giảm mạnh |
| Blendverse "make it to the end" | 1.226.763 | +12,5K | +73K | **chết** |
| Upgrading the Wheel | 280.996 | +7,8K | — | **chết** |

**Thay đổi khác (OBSERVED):**
- Craft Lab3D ra ngay bản tiếp "Steve vs Dangerous Cannons" 212.908 / 28 giờ (≈0,33× trung vị).
- VOXCRASH "Steve → Enderman" 301.663 / 10 ngày, "Steve vs 1,000+ Creepers" 149.064 / 4 ngày.
- Tab 3D Animation Blender ghi "Pluto vs Every Size Steve" 300K (hôm qua báo cáo 7,6K) → cần chụp watch page; Uranus 9,7K, Neptunes 33K.
- Windie (Hair 36K, Shower 44K) và Gargamel (chuyển sang "lựa chọn đạo đức" 2,9K–9,2K) đều yếu.

**Vì sao thắng (INFERRED, chưa xem video):**
- **Real Barrier:** vật phẩm "vô hình/không thể phá" trong game → bản thật là một câu đố hình ảnh ("barrier thật trông thế nào?"). Đây là tò mò thuần, 8 giây → loop.
- **Spike rồi chết** (JAIL, Wheel, Blendverse): view tới từ một đợt đẩy của thuật toán, không có lý do để chia sẻ tiếp.
- **Mars sống lâu** vì có thang 6–8 nấc + nhân vật quen + câu hỏi "cỡ nào thì sống sót" → người xem xem lại để đếm.

**Bản lề:**
- "[Mascot] vs Real [vật phẩm 'không thể' của thế giới gốc]" (8 giây, loop).
- Mọi Short vật lý nên có **thang nấc + câu hỏi kết quả** để có đuôi dài, không chỉ hiệu ứng đẹp.

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts thấy được nhưng không ra kênh mới ≥1M).

**Trend:**
- **Lên:** S2 watching → **hot** (Craft Lab JAIL 1,65M + VOXCRASH Creeper→Cat 1,29M trong 2 tuần).
- **Hạ:** S6 → declining.
- **Kết thúc:** S3 → **expired** (vòng 3 không thấy lại).
- **Giữ:** S5 hot; S4, S7 watching. S1 vòng 2 không thấy lại.

**Ý tưởng gốc:**
1. *[Mascot] vs Real [khối "không thể phá" của thế giới gốc]*: S4, 8 giây, loop.
2. *Tiny to Colossal [mascot] vs the Lava Wave*: S5 với "đối thủ" không phải hành tinh, 6 nấc, 30 giây.
3. *[Mascot] Goes Through the Sorting Machine* (giữ, S2 hot). Phải có thang/đếm (ví dụ "100 [mascot] in, how many come out?") để tránh spike-rồi-chết.

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Tăng trưởng 24 giờ (OBSERVED, Mildly Elsewhere):**
| Video | 03/12 | +24 giờ | Hôm qua | Xu hướng |
|---|---|---|---|---|
| [He Wrapped His Cabin in Foil Before a Wildfire](https://www.youtube.com/shorts/8RoN7jxYNJM) | 7.041.298 | **+527K** | +534K | **phẳng** (S6) |
| [What If You Dug a 60-Foot Pool](https://www.youtube.com/shorts/_t8anb4e8gs) | 11.373.679 | +292K | +428K | giảm |
| [Why This Island Digs Tunnels Just for Crabs](https://www.youtube.com/shorts/SkK1hoNocQY) | 3.882.852 | +295K | ~+290K (tab) | phẳng (S8) |
| [What Force-Feeding Does to a Duck's Liver](https://www.youtube.com/shorts/5cIBz5tByGU) | 2.100.020 | **+148K** | +107K | **tăng tốc** (S10) |
| Grain Silo | 2.525.360 | +15K | +36K | giảm |
| Pickleball Court | 188.071 | +10,6K | +7K | nhích |

**Thay đổi khác (OBSERVED):**
- **Mildly Elsewhere tự chép "What If You Dug" 3 lần, đều thua:** Toilet 42.583 / 14 giờ, Mountain 12K, Castle 13K → **S9 hạ declining**.
- [Exploded Works — How WiFi Actually Works](https://www.youtube.com/watch?v=Lv8aTcYV_MI): 190.952 / 47 giờ (25 phút) = **9,6× sub** → vượt trội theo luật A (view ≥5× sub). "How the Internet Actually Works" 686K / 2 tuần = 35× sub. Sub 18K → 19,8K trong 1 ngày.
- The Building Box chuyển sang chuyện hàng xóm (45K); Tekto, Stumblework <5K; Zack D. Films ổn định 1,3M–4,4M.

**Video vượt trội (A):** Exploded Works WiFi (long-form, ngoài định dạng Shorts nhưng là bằng chứng cho kênh dài).

**Vì sao thắng (INFERRED):**
- **Foil Cabin và Crab Island** đều là **người thật / nơi thật làm việc lạ có lý do**. Không phải giả định "What if" → người xem tin và chia sẻ lâu.
- **Duck Liver tăng tốc ở ngày 6:** tranh cãi đạo đức + cắt lớp sinh học → bình luận nhiều. Ta tránh chủ đề gây tranh cãi về động vật, chỉ lấy "tác động của con người lên vật thể".
- **What If You Dug chết khi lặp:** giả định thuần không có câu chuyện nên mất hứng sau lần đầu.

**Bản lề:** "He/They [hành động lạ có thật] Before/Because [rủi ro thật]" + cắt lớp; "Why This Town [tập quán kỹ thuật lạ]".

**Đối thủ mới (B):** không tìm được.

**Trend:**
- **Hạ:** S5 → declining; S7 → declining; S9 → declining.
- **Kết thúc:** S2 → **expired** (vòng 4 không thấy lại).
- **Giữ:** S6, S8 hot; S3, S10 watching (S10 đang tăng tốc); S4 declining.

**Ý tưởng gốc:**
1. *They Paint Their Roofs White Before Every Heatwave*: S6 × S8. Cắt lớp nhiệt qua mái nhà, cơ chế có thật.
2. *He Flooded His Own Basement Before the Hurricane* (giữ S6).
3. *How WiFi Reaches Your Phone (3D cross-section)*: 60 giây (giữ). Tín hiệu Exploded Works mạnh thêm → ưu tiên làm cầu nối Shorts → kênh dài.

---

## Thay đổi watchlist hôm nay

- **Cập nhật sub:** 33 kênh (OBSERVED 03/12).
- **Ghi chú mới:** Craft Lab3D, Ender, 3D Animation Blender, Exploded Works, Mildly Elsewhere, Cube Clash, Mega Cascade, al1, Mochi.
- **Không thêm kênh:** chưa có channel_id/ngày tạo (không API).
  - Ứng viên vòng sau: aCookieGod (MC-L1), Swayle (MC-L2), Carrot Shorts (MC-S1/S2), Luke TheNotable (MC-L1).
- Không có role `new` từ hôm qua để chuyển sang `leader`.

## Việc cho vòng sau

1. **Mở Blender 5.2 + MCP trên PC.** 9 vòng không có API → phần B mù.
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp (vẫn 401).
3. Mở tab kênh/About của 4 ứng viên để lấy channel_id + ngày tham gia (4 lượt).
4. Chụp lại: Foil Cabin, Duck Liver (tăng tốc), aCookieGod, Swayle, Ender Barrier, Pluto, Exploded Works WiFi.
5. Owner quyết (vẫn chờ):
   - có bỏ 3 kênh 2D + Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi chỉ 1 kênh nhưng ≥3 video thắng (Ender, Mildly Elsewhere).
