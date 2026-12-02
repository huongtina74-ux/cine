# Nghiên cứu đối thủ hằng ngày — 5 ngách đã chốt — 02/12/2026

Rules: `config/research/lane_research_rules.md` (OWNER 14/11). Nhãn: **OBSERVED** (trang công khai YouTube, 02/12/2026 ~11:49–11:54 UTC) · **INFERRED** (suy luận) · **ESTIMATED** (ước lượng).
Dữ liệu: `research_notes/lanes_daily/2026-12-02/`:
- `watch_resnapshot_24h.csv`: 27 video chụp lại. **Cách lần chụp 01/12 đúng ~24 giờ → tăng trưởng 24 giờ thật** (lần đầu kể từ 26/11). Số hôm qua lấy từ tab kênh (làm tròn) được ghi "tab" và là ESTIMATED.
- `channel_tab_highlights.csv`: 35 tab kênh.
- `search_hits_long.csv`: 4 tìm kiếm long-form.

## 0. Nguồn dữ liệu hôm nay

- **API YouTube: KHÔNG chạy được (vòng thứ 8 liên tiếp).** Blender/MCP trên PC tắt (`localhost:9876` từ chối). Không đọc `.env`, không gọi API, không xác minh được `publishedAt` của kênh mới.
- **Algrow: KHÔNG dùng được.** `/api/viral-videos` vẫn `401 auth_required`.
- **Dự phòng:** trang công khai trong trình duyệt tích hợp, ~2,5 giây/lượt, **76/80 lượt tải**:
  - 31 trang watch (27 video theo dõi + 4 ID lạ từ tìm kiếm, hoá ra là quảng cáo Topwar / "Video ad upload channel" → bỏ);
  - 36 tab kênh (1 lượt gỡ lỗi parser: YouTube nay để số view của tab Videos trong `accessibilityLabel`);
  - 8 tìm kiếm: 4 long-form dùng được; 4 thử bộ lọc Shorts (`sp=…EAk`) **không trả kết quả** → **B/C của 3 ngách Shorts vẫn mù**.
- **Bỏ qua:** 18 kênh nguội 5+ vòng hoặc không đúng ngách (3 kênh 2D, Zombie Days Diaries, Marrow, Stickvival, BlakeCraft, KnightMC, eskrr, Novorions, Robots Taught Me, Bureau, Fault Lines, Rewynd3D, TALEYE, The Cross Section, Keelprint, Farm Blueprint).

## Tín hiệu mạnh nhất vòng này

**MC-S2:** [Craft Lab3D — Minecraft Steve Goes to JAIL](https://www.youtube.com/shorts/fho64YZLnEo)
- **1.555.039 view sau 76 giờ** (17 giây), ≈2,4× trung vị 12 Short của kênh (~647K, ESTIMATED), 7,7× sub → **bùng nổ 5 ngày đầu (luật A)**.
- Vẫn ~+450K/24 giờ (ESTIMATED: tab hôm qua "1,1M"), **không sụp** như Blendverse (+73K).

**Bức tranh chung (OBSERVED 24 giờ):** gần như **mọi hit tuần trước đều giảm tốc**. Hai ngoại lệ:
- "Mars vs Every Size Steve" vẫn **+227K/ngày ở ngày 13**;
- "Foil Cabin" **+534K/ngày**, nay tăng nhanh hơn cả 60-Foot Pool (+428K).

---

## MC-L1 — Minecraft "100 Days" / FULL MOVIE

**Tăng trưởng 24 giờ (OBSERVED 01/12 → 02/12; xu hướng INFERRED):**
| Video | 01/12 | 02/12 | +24 giờ | Trung bình 5 ngày trước |
|---|---|---|---|---|
| [PaYuDan — THE LOCUST Anomaly](https://www.youtube.com/watch?v=TE3HKysiFWw) | 2.451.885 | 2.576.717 | +125K | 175K/ngày → giảm |
| [Forge Labs — Appalachian](https://www.youtube.com/watch?v=3sRUyWxVeWA) | 2.267.303 | 2.349.862 | +83K | 135K → giảm |
| [Dagar — REALISTIC POOL](https://www.youtube.com/watch?v=4mjsOqlzvtU) | 4.060.533 | 4.108.192 | +48K | 153K → giảm mạnh |
| Nacho — Every MINUTE More Realistic | 4.010.284 | 4.051.726 | +41K | 58K |
| SoyCubo — ULTRA REALISTIC | 2.833.968 | 2.867.617 | +34K | — |
| Blazzy — One Block Gets Realistic | 773.180 | 792.376 | +19K | gần dừng |
| [LockDownLife — Safest Room (again)](https://www.youtube.com/watch?v=nTvnkOSC1P0) | ~498K (tab) | 581.972 | ~+84K | 0,84× trung vị |

**Watchlist:**
- McDoubleAA "Every Tree Farm" 101K / 4 ngày (≈0,22× trung vị ~462K).
- Tomatikk "Wild Savannah" 84K / 6 ngày.
- Day Zero, SirCloaked: không đăng mới.

**Video vượt trội (A):** không có. Không video watchlist nào ≤5 ngày đạt ≥2× trung vị.

**Vì sao thắng / bản lề (INFERRED):**
- Cụm REALISTIC (S4) có thêm 1 kênh lớn: elrubius "THE REALISTIC WATER MOD IS FINALLY HERE" 4.870.629 / 2 tuần.
- Toàn cụm đang hạ nhiệt: 6 video dẫn đầu đều giảm 30–70% tốc độ trong 1 ngày.
- **Kết luận:** đỉnh của video 100 Days dài ≈ 7–10 ngày. Muốn bắt trend phải ra phim trong vòng ~2 tuần kể từ khi trend nổi, nếu không thì đổi góc (S7 × S9).

**Đối thủ mới (B):** không có kênh được xác minh 0–30 ngày (không có API).
- Ngoài ngách: cụm "[N] Players Simulate [X]" đã có 3 kênh (Spoke 10,4M / 8 ngày; ParrotX2 31,2M; Sword4000 2,97M) → mở **S10 (watching, ngoài định dạng)**.

**Trend:**
- **Kết thúc:** S1 Zombie Outbreak → **expired** (vòng 3 không thấy lại).
- **Bắt đầu:** S10 (watching).
- **Giữ:** S2/S3/S4/S5/S7/S8 hot (đều giảm tốc); S6, S9 watching.

**Ý tưởng gốc:**
1. *I Survived 100 Days While One Block Slowly Became Real* (S7 × S9, giữ). Ưu tiên vì S4/S7 đang nguội nhanh, góc leo thang còn mới.
2. *100 Days in the Safest Bunker on Earth… Until It Wasn't*: S6. Mỗi 20 ngày một lớp phòng thủ thất thủ.
3. *100 Days as the Last Lighthouse Keeper*: S2 vai trò × S3 cô lập, thế giới gốc. Lighthouse dùng chung vũ trụ với ý tưởng MC-L2.

---

## MC-L2 — Kinh dị sinh tồn với thực thể gốc

**al1 SCP (S9), chụp lại sau 24 giờ:**
- [al1 — Searching For The Missing SCP](https://www.youtube.com/watch?v=_7NVTLmJvjU): 757.299 → **902.980 (+146K/24 giờ)**, giảm từ ~378K/ngày của 48 giờ đầu.
- ≈0,9× trung vị 10 video của kênh (~1,0M) → **không** đạt 2× ở ngày 5 như dự đoán hôm qua (INFERRED sai, ghi nhận).
- Trang watch nay hiện tiêu đề **"SCP: VOID"**, còn tab kênh vẫn hiện tiêu đề cũ. INFERRED: kênh đang thử tiêu đề A/B, tức là chính họ thấy tiêu đề cũ chưa đủ.

**Watchlist (OBSERVED, tab kênh):**
| Video | View | Tuổi | Ghi chú |
|---|---|---|---|
| al1 "UPDATED GOD MOD" | 895.047 | 11 ngày | chững |
| Syllo "Something in the Desert Is Hunting Me..." | 130K | 8 ngày | ≈0,7× trung vị |
| Nefloq "No Longer at the Top of the Food Chain" | 51K | 5 ngày | phần tiếp S5 yếu |
| ENF1NITY "Something Giant Is Stalking My Base" | 13K | 3 ngày | yếu |
| Jemario "shiver me timbers" | 96K | 2 ngày | ≈1× trung vị |
| Jemario "they're calling it the worst horror mod ever" | 81K | 5 ngày | ≈0,85× |

**Ngoài watchlist (tìm kiếm tháng này):** Maizen "Dinosaur Horror Mod" 4,88M; Carry Depie "World is Getting Delete" 3,40M; Junkeyy "BUNKER… SCARY MYTHS" 2,58M; Mr.Alpha "I Found FOOTPRINTS of FAMOUS Minecraft MONSTERS" 2,90M / 4 tuần.
- Mr.Alpha dùng quái vật bên thứ ba → **chỉ học khung "điều tra dấu vết"**.

**Video vượt trội (A):** không có.

**Vì sao thắng / bản lề (INFERRED):**
- Khung "nhiệm vụ / điều tra" (S9 + Footprints) cho người xem lý do theo từng manh mối.
- Bằng chứng dài hạn: zachobuilds "I got hired to watch over a server that doesn't exist…" 4,6M (1 năm). Bản chép nhỏ "I Was Hired to Photograph Monsters" chỉ 2,3K → **khung không tự cứu được; thực thể và hồ sơ phải mạnh**.
- S2 "Something + nơi quen thuộc" đã 2 vòng không có bản mới thắng → hạ **watching**.

**Đối thủ mới (B):** không có.

**Trend:**
- **Hạ:** S2 hot → watching.
- **Giữ:** S3, S5, S7 hot; S6, S8, S9 watching; S4 declining.

**Ý tưởng gốc:**
1. *We Were Hired to Find What Escaped the Lighthouse...* (S9, giữ). Thêm "hồ sơ thực thể" 3 trang ngay phút đầu.
2. *We Found Footprints That Don't Belong to Any Mob...*: khung điều tra dấu vết, thực thể gốc, luật rõ (L4).
3. *The World Keeps Rewriting Itself...* (S8, giữ).

---

## MC-S1 — "Who can…?" dàn nhân vật gốc

**Tín hiệu mạnh nhất:** [Mochi & Pals — Never dig straight down…](https://www.youtube.com/shorts/S9hRQ_YNhFE)
- 1,7K → **93.475 sau 25 giờ** (8 giây), 11× sub. Cao hơn 4 tập "Who can" gần nhất (54K–88K).
- Đây là lần đầu kênh rời khung "Who can" → mở **S6 "Never [X]…" (watching)**.

**Thay đổi (OBSERVED):**
- **Mochi:** "rocket" chỉ +6,5K / 24 giờ. Trung vị 12 Short ~110K (ESTIMATED). Tập "Who can stack the most on their head?" vừa đăng (47 view).
- **Mega Cascade:** "Pig" 489.516 (+~5K, dừng). 6 Short mới cùng khung chỉ 5,8K–36K → S5 thắng 2 lần rồi tắt.
- **Cube Clash:** "HYDRAULIC PRESS" 3,6K. **HamsterWorker:** không đăng mới.

**Video vượt trội (A):** chưa có (Never dig ≈0,85× trung vị ở 25 giờ; cần chụp lại).

**Vì sao thắng (INFERRED):** lời cảnh báo mà người chơi Minecraft nào cũng biết → người xem chờ hậu quả, 8 giây → loop. Không cần thi đấu.
- **Bản lề:** dàn nhân vật gốc + "Never [X]…", một nhân vật phạm luật, hậu quả vật lý ở giây cuối.

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts mù).

**Trend:**
- **Bắt đầu:** S6 (watching).
- **Kết thúc:** S2 Statue Build Battle → **expired** (vòng 3).
- **Hạ:** S1 hot → watching.
- **Giữ:** S3 declining; S5 watching (đang tắt).

**Ý tưởng gốc:**
1. *Never jump into the [hố gốc]…*: S6, 8–10 giây, mascot gốc, kết bằng cú rơi.
2. *Who can catch the falling giant [mascot]?* (giữ; S5 × S1).
3. *Never ring the bell at midnight…*: S6 × không khí kinh dị nhẹ, cầu nối khán giả sang MC-L2.

---

## MC-S2 — Vật lý / satisfying Blender với mascot gốc

**Video vượt trội (A), 2 video bùng nổ 5 ngày đầu:**
| Video | View (OBSERVED) | Tuổi | × trung vị | Trend |
|---|---|---|---|---|
| [Craft Lab3D — Steve Goes to JAIL](https://www.youtube.com/shorts/fho64YZLnEo) | **1.555.039** | 76 giờ | 2,4× | S2 họ "Steve vs [cỗ máy]" |
| [3D Animation Blender — Upgrading the Wheel Until It Crushes 100 Steves!](https://www.youtube.com/shorts/Skyk3oLMzzc) | **273.235** | 44 giờ | 3,6× (~75K) | **S7 mới** |

**Tăng trưởng 24 giờ (OBSERVED):**
| Video | 01/12 | 02/12 | +24 giờ | Xu hướng (INFERRED) |
|---|---|---|---|---|
| [Mars vs Every Size Steve](https://www.youtube.com/shorts/dh7igxQOUvk) | 3.452.321 | 3.679.468 | **+227K** | **ổn định ở ngày 13** |
| Blendverse "Can it make it to the end?" | 1.141.198 | 1.214.217 | +73K | **sụp** (từ ~530K/ngày) |
| How Many Earths | 1.396.448 | 1.452.990 | +57K | giảm |
| VOXCRASH "Creeper → Cat" | 1.236.519 | 1.266.235 | +30K | giảm |
| [Ender — Minecraft Vs Real Ladder](https://www.youtube.com/shorts/3DIUjaoz-pI) | ~77K (tab) | 174.726 / 37 giờ | ~+98K | ≈1,5× trung vị, 9× sub |

**Thay đổi khác:** "Pluto vs Every Size Steve" 7,6K → bản chép thang kích thước của chính kênh thất bại. VOXCRASH "Frog → Froglight" 29K. Gargamel, Windie, Squishy: không có gì đáng kể.

**Vì sao thắng (INFERRED, chưa xem video):**
- **Upgrading Wheel:** mỗi cấp nâng là một nấc đoán trước + mục tiêu đếm được (100 nhân vật) → giữ người xem tới cấp cuối.
- **JAIL:** nhân vật quen bị đưa qua một "quy trình" có nhiều trạm → kiểu factory của S2 nhưng có câu chuyện (bị bắt).
- **Blendverse sụp sau 3 ngày** cho thấy: soft body chung chung, không có nhân vật, thì ra view nhanh nhưng đuôi ngắn. Mars có thang + nhân vật nên đuôi dài.

**Bản lề:** "Upgrading the [vật gốc] Until It [đỡ/cứu/đẩy] 100 [mascot gốc]"; "[Mascot] Goes Through the [cỗ máy gốc]".

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts mù).

**Trend:**
- **Bắt đầu:** S7 (watching).
- **Lên:** S4 declining → watching (Ender Ladder).
- **Giữ:** S5 hot; S2, S6 watching. **S1:** vòng 1 không thấy lại. **S3:** vòng 2 không thấy lại.

**Ý tưởng gốc:**
1. *Upgrading the Trampoline Until It Launches 100 [mascot]*: S7, 30 giây, 6 cấp.
2. *[Mascot] Goes Through the Sorting Machine*: S2 có câu chuyện, 17–20 giây, loop.
3. *Jupiter vs Every Size [mascot]* (giữ S5; cẩn thận: bản chép hành tinh thứ N đang thua → đổi "đối thủ" sang thứ khác hành tinh, ví dụ Lava Wave).

---

## X-S1 — Giải thích 3D "How it works / How to build X"

**Tăng trưởng 24 giờ (OBSERVED, Mildly Elsewhere):**
| Video | 01/12 | 02/12 | +24 giờ | Trend |
|---|---|---|---|---|
| [He Wrapped His Cabin in Foil Before a Wildfire](https://www.youtube.com/shorts/8RoN7jxYNJM) | 5.981.033 | 6.514.638 | **+534K** | S6, mạnh nhất ngách |
| [What If You Dug a 60-Foot Pool in Your Backyard?](https://www.youtube.com/shorts/_t8anb4e8gs) | 10.653.544 | 11.081.288 | +428K | S9, giảm tốc |
| What Force-Feeding Does to a Duck's Liver | 1.844.966 | 1.952.013 | +107K | S10 |
| Grain Silo | 2.474.127 | 2.510.363 | +36K | S5 nguội |
| Pickleball Court | 170.356 | 177.486 | +7K | bản chép S9 yếu |
| [Why This Island Digs Tunnels Just for Crabs](https://www.youtube.com/shorts/SkK1hoNocQY) | ~3,3M (tab) | 3.588.019 | ~+290K | S8 |

**Thay đổi khác (OBSERVED):**
- Mildly Elsewhere: Short mới "This Jellyfish Can't Feel a Thing" 91.897 / 45 giờ (≈0,6× trung vị ~153K). "Christmas Tree Before Fire Season" 65K → 130K.
- Exploded Works (long-form): "How WiFi Actually Works" **77K sau 22 giờ** (25 phút) = 4,3× sub. Sub 16,4K → 18K. Đây là tín hiệu cho kênh dài.
- Zack D. Films: ổn định 1,8M–6,9M mỗi Short.
- Tekto, Stumblework: <2K. The Building Box, Deconstructed: không đăng mới.

**Video vượt trội (A):** không có video mới ≤5 ngày.

**Vì sao thắng (INFERRED):**
- **Foil Cabin vượt Pool ở ngày 6:** hành động kỳ quặc có thật trước thảm hoạ + câu hỏi "có cứu được không?" → chia sẻ lâu hơn "What if" thuần giả định.
- **Jellyfish thua Duck:** cả hai là sinh học, nhưng Duck có **tác động của con người** (tập quán gây tranh cãi), còn Jellyfish chỉ là sự thật thú vị.

**Bản lề:** giữ "He [hành động lạ] Before the [thảm hoạ]" + cắt lớp; "Why This Town [tập quán kỹ thuật lạ]".

**Đối thủ mới (B):** không tìm được (tìm kiếm Shorts mù).

**Trend:**
- **Giữ hot:** S5, S6, S8. **S9, S10, S3:** watching.
- **S4:** declining (Stumblework chết). **S7:** vòng 1 không thấy lại.
- **Rủi ro (INFERRED, giữ):** cả ngách dựa vào 1 kênh. 5 Short mới nhất của Mildly Elsewhere đều <200K → kênh đang nguội sau đỉnh.

**Ý tưởng gốc:**
1. *He Flooded His Own Basement Before the Hurricane*: S6. Cắt lớp áp lực nước lên móng nhà; chỉ dùng cơ chế có thật.
2. *Why This Village Builds Its Houses on Stilts* (S8, giữ). Dẫn sang kênh dài.
3. *How WiFi Reaches Your Phone (3D cross-section)*: 60 giây, thử cầu nối Shorts → long-form theo tín hiệu Exploded Works.

---

## Thay đổi watchlist hôm nay

- **Cập nhật sub:** 15 kênh (OBSERVED 02/12).
- **Ghi chú mới:** Craft Lab3D (JAIL), 3D Animation Blender (Upgrading Wheel), Mochi & Pals (Never dig), Exploded Works (WiFi).
- **Không thêm kênh:** không ứng viên nào xác minh được 0–30 ngày. Không có role `new` từ hôm qua để chuyển sang `leader`.

## Việc cho vòng sau

1. **Mở Blender 5.2 + MCP trên PC** (8 vòng không có API → phần B không thể đạt chuẩn).
2. Owner đăng nhập lại Algrow trong trình duyệt tích hợp (vẫn 401).
3. Chụp lại: Craft Lab JAIL (đo đỉnh), Upgrading Wheel (ngày 3–5), Never dig (ngày 2), Ender Ladder, Exploded Works WiFi, Foil Cabin, Mars.
4. Owner quyết (vẫn chờ):
   - có bỏ 3 kênh 2D + Stickvival khỏi watchlist MC-L1;
   - quy ước "hot" khi chỉ 1 kênh nhưng ≥3 video thắng.
5. Tìm cách nhìn thấy Shorts mới không cần API (ví dụ trang hashtag `/hashtag/minecraftshorts`). Thử ≤3 lượt ở vòng sau.
