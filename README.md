# 🌿 Beanora | Phân tích hiệu quả kinh doanh và hành vi khách hàng

> Phân tích **1,95 triệu dòng giao dịch (2022 – 2024)** của một cửa hàng bột thiên nhiên bán trực tuyến bằng **5 bảng điều khiển Tableau**, để trả lời bốn câu hỏi của người điều hành: *tiền đến từ đâu, lãi thật nằm ở đâu, khách hàng nào đáng giữ, và khi nào nên tăng tốc hay phòng thủ.*

### [▶ Xem bảng điều khiển trên Tableau Public](https://public.tableau.com:9443/views/25-26_I-DV-111-BaoCaoTongKet/HNGHA?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

![Tổng quan kinh doanh](images/dashboard1_overview.png)

## 📖 Mục lục

1. [📌 Tóm tắt điều hành](#tom-tat)
2. [📖 Bối cảnh và dữ liệu](#boi-canh)
3. [🧭 Cách tiếp cận và định nghĩa chỉ số](#cach-tiep-can)
4. [🕵️ Năm phát hiện cốt lõi](#phat-hien)
5. [📊 Hệ thống 5 bảng điều khiển](#bang-dieu-khien)
6. [📈 Khuyến nghị ưu tiên](#khuyen-nghi)
7. [⚠️ Hạn chế](#han-che)
8. [🤗 Kỹ năng thể hiện](#ky-nang)

<a id="tom-tat"></a>
## 📌 1. Tóm tắt điều hành

Beanora ghi nhận **434,5 tỷ đồng doanh thu** và **79,8 tỷ đồng lợi nhuận gộp**, tương ứng tỷ suất lợi nhuận gộp **18,4%**. Lợi nhuận gộp chưa trừ phí sàn, quảng cáo, chi phí giao hàng đến khách, hoàn trả và chi phí vận hành, nên chưa phải lợi nhuận thực tế của doanh nghiệp. Dữ liệu cho thấy vấn đề không nằm ở thiếu doanh thu mà ở **cơ cấu**: các mặt hàng bán chạy nhất đều lãi mỏng, doanh thu phụ thuộc vào một phân khúc khách hàng, và nhu cầu chịu mùa vụ rất mạnh. Cải thiện cơ cấu sản phẩm và giữ chân khách có thể đáng giá hơn việc chỉ theo đuổi tăng trưởng doanh thu.

| # | Phát hiện | Bằng chứng chính | Quyết định đề xuất |
|---|---|---|---|
| 1 | **Bán chạy không đồng nghĩa với sinh lời** | Chín mặt hàng doanh số lớn nhất chỉ lãi 13–18%; chỉ bột bơ vừa bán tốt vừa lãi 54%. Cứ 100 đồng doanh thu, tinh bột cho 45 đồng lợi nhuận gộp, ngũ cốc chỉ 16 đồng | Dùng hàng bán chạy làm "mồi", gắn mặt hàng lãi cao vào cùng đơn thay vì giảm giá |
| 2 | **Doanh thu dồn vào ít mặt hàng** | Hai mặt hàng chiếm 21,5%; 11 mặt hàng đầu chiếm 58,8%; 30 mặt hàng cuối chỉ 20% | Phân vai danh mục theo ba tầng, rà soát nhóm đuôi dài trước khi loại bỏ |
| 3 | **Một số cặp mặt hàng có mức đồng mua rất cao, gợi mở cơ hội xây dựng bộ sản phẩm** | Cặp bột ngũ cốc dinh dưỡng + bột hạt sen mix có trong 41,5% số đơn; cacao có mặt ở hầu hết các cặp mạnh | Thiết kế bộ sản phẩm và gợi ý mua kèm từ 10–15 cặp mạnh nhất, rồi thử nghiệm |
| 4 | **Ba phân khúc là ba cuộc chơi khác nhau** | Nhóm gia đình: 36% số khách nhưng 71,11% doanh thu, gấp 4 lần doanh thu mỗi khách của nhóm sức khỏe – sắc đẹp; 72,5% khách nhóm sức khỏe – sắc đẹp chỉ mua một lần (nhóm gia đình: 40,3%) | Giữ chặt nhóm gia đình, kéo nhóm sắc đẹp quay lại, nâng giá trị đơn của nhóm nấu ăn chuyên nghiệp |
| 5 | **Nhu cầu lệch pha theo mùa giữa các phân khúc** | Tổng lợi nhuận gộp của các tháng 1 gấp 2,7 lần các tháng 4 (cộng ba năm); hai phân khúc lớn đạt đỉnh ở những tháng khác nhau | Lập lịch tồn kho, ngân sách và thông điệp theo quý và theo nhóm khách |

<a id="boi-canh"></a>
## 📖 2. Bối cảnh và dữ liệu

Beanora bán hoàn toàn trực tuyến trên các sàn thương mại điện tử, gồm **10 nhóm hàng và 52 mặt hàng** bột thiên nhiên (ngũ cốc – yến mạch, đậu và hạt, củ quả, trái cây, tinh bột, nguyên liệu làm đẹp, lá, hoa, vỏ và rễ, gia vị), đóng gói chuẩn 250 g.

| Phân khúc | Chân dung giả định | Đặc điểm mua (theo mô tả) |
|---|---|---|
| **A – Sức khỏe và sắc đẹp** | 18–28 tuổi, chủ yếu nữ, độc thân hoặc mới kết hôn | Mua theo xu hướng, chịu chi cho nguyên liệu làm đẹp |
| **B – Gia đình và tiện lợi** | 29–45 tuổi, nữ đã kết hôn có con nhỏ, nội trợ, hộ kinh doanh nhỏ | Mua thiết yếu, số lượng lớn, tích trữ |
| **C – Nấu ăn và sáng tạo** | 46–55 tuổi, đầu bếp, chủ quán cà phê, tiệm bánh | Mua nguyên liệu theo dự án, theo lô, theo dịp lễ |

> **Phân biệt ba lớp thông tin.** (1) *Phân khúc xác định trong dữ liệu:* mã A, B, C và mô tả phân khúc. (2) *Hành vi mua quan sát từ dữ liệu:* giá trị đơn, tần suất, sản phẩm, thời điểm mua. (3) *Chân dung khách hàng:* độ tuổi, giới tính, tình trạng gia đình và nghề nghiệp ở bảng trên là **giả định được xây dựng để mô phỏng đặc điểm từng phân khúc**, không phải thông tin nhân khẩu học quan sát trực tiếp từ dữ liệu giao dịch (dữ liệu không có các trường này).

| Thuộc tính | Giá trị |
|---|---|
| Giai đoạn | 01/2022 – 12/2024 |
| Quy mô | 1.948.185 dòng, 15 trường; **một dòng là một sản phẩm trong một đơn hàng** |
| Đơn hàng / khách hàng | Khoảng 196,7 nghìn / 93,4 nghìn |
| Sản phẩm bán ra | 2,9 triệu (khoảng 14,8 sản phẩm mỗi đơn) |
| Giá trị đơn trung bình | Khoảng 2,2 triệu đồng; lợi nhuận gộp mỗi đơn 405.794 đồng |
| Khoảng cách giữa hai lần mua | 68,3 ngày |
| Nội dung dữ liệu | Thời gian đặt đơn, mã đơn, mã khách và phân khúc, nhóm hàng và mặt hàng, số lượng, giá nhập, giá bán, thành tiền |

> **Về dữ liệu:** đây là dữ liệu **mô phỏng** cho một nghiên cứu tình huống và **không đính kèm** trong repo. Kết quả cần được hiểu là kết quả phân tích tình huống, không phải số liệu đã kiểm chứng từ hệ thống của một doanh nghiệp thật.

<a id="cach-tiep-can"></a>
## 🧭 3. Cách tiếp cận và định nghĩa chỉ số

Công cụ chính là **Tableau**. Phương pháp gồm: phân tích chỉ số kinh doanh, xếp hạng và so sánh doanh thu với biên lợi nhuận, phân tích Pareto (quy luật 80/20), phân tích giỏ hàng, phân khúc khách hàng, phân tích mua lặp lại và phân tích mùa vụ.

| Chỉ số | Cách tính |
|---|---|
| Doanh thu | Tổng thành tiền của các dòng giao dịch |
| Lợi nhuận gộp | Số lượng × (giá bán − giá nhập), cộng trên các dòng |
| Tỷ suất lợi nhuận gộp | Tổng lợi nhuận gộp ÷ tổng doanh thu (không lấy trung bình tỷ suất từng sản phẩm) |
| Giá trị đơn trung bình (AOV) | Tổng doanh thu ÷ số đơn **khác nhau** |
| Số đơn có chứa một mặt hàng | Số đơn khác nhau có mặt hàng đó, đo độ phủ trong giỏ hàng |
| Tỷ lệ đồng mua của một cặp | Số đơn khác nhau chứa cả hai mặt hàng ÷ tổng số đơn khác nhau |
| Tỷ lệ khách chỉ mua một lần | Số khách có đúng một đơn ÷ tổng số khách của cùng phân khúc |

Doanh thu và lợi nhuận được tính ở mức dòng sản phẩm; mọi chỉ số ở mức đơn hàng đều đếm theo mã đơn khác nhau để không đếm một đơn nhiều lần.

**Quy ước đọc số liệu theo tháng.** Doanh thu theo tháng là *trung bình mỗi năm* của tháng đó trong giai đoạn 2022–2024. Lợi nhuận gộp theo tháng là *tổng cộng* của tháng đó trong cả ba năm (cộng đủ 12 tháng bằng 79,8 tỷ đồng). Hai loại số liệu này không cùng cơ sở, nên chỉ so sánh tỷ lệ trong cùng một loại. (Đối chiếu: doanh thu trung bình tháng 1 nhân ba, khoảng 55,7 tỷ, so với 10,6 tỷ lợi nhuận gộp cho biên khoảng 19%, khớp với biên chung.)

**Quy ước về mức bằng chứng.** *Phát hiện* là điều đo được từ dữ liệu; *suy luận* là cách diễn giải; *đề xuất thử nghiệm* là ý tưởng cần kiểm chứng trước khi áp dụng.

<a id="phat-hien"></a>
## 🕵️ 4. Năm phát hiện cốt lõi

### 4.1 Bán chạy không đồng nghĩa với sinh lời

| Nhóm hàng | Doanh thu | Tỷ suất lợi nhuận gộp | Lợi nhuận gộp |
|---|---:|---:|---:|
| Ngũ cốc – yến mạch | 105,1 tỷ | 16% | 16,9 tỷ |
| Bột từ đậu và hạt | 83,2 tỷ | 17% | 14,0 tỷ |
| Bột từ củ quả | 54,7 tỷ | 16% | 8,9 tỷ |
| Bột nguyên liệu làm đẹp | 48,0 tỷ | 14% | 6,7 tỷ |
| **Bột trái cây** | 39,1 tỷ | **28%** | 11,0 tỷ |
| **Tinh bột** | 20,7 tỷ | **45%** | 9,3 tỷ |
| Lá, hoa, vỏ và rễ, gia vị | 83,7 tỷ | 14–17% | còn lại |

- Ở cấp nhóm hàng, **không nhóm nào** vừa vượt doanh số trung vị (43,5 tỷ) vừa vượt biên trung vị (20%): bốn nhóm doanh số lớn đều lãi mỏng, hai nhóm lãi cao (trái cây, tinh bột) lại nhỏ.
- Ở cấp mặt hàng, **chín mặt hàng doanh số lớn nhất** (bột ngũ cốc dinh dưỡng, cacao, hạt sen mix, yến mạch sống, cà chua, bí đỏ, củ dền, collagen, nhân sâm) đều lãi 13–18%. Chỉ **bột bơ** vừa bán tốt (13,0 tỷ) vừa lãi khoảng 54%; hai loại tinh bột nghệ đạt trên 55%.
- **Nguyên nhân gốc nằm ở cách định giá:** giá bán niêm yết của hầu hết mặt hàng xấp xỉ **giá vốn cộng 15%** (giá vốn đã gồm 3.600 đồng vận chuyển và đóng gói mỗi gói), nên biên chỉ khoảng 13–15% dù mặt hàng rẻ hay đắt, kể cả collagen hay nhân sâm. Chỉ ba mã là **bột bơ, tinh bột nghệ đỏ và nghệ vàng** được bán gấp khoảng **2,15 lần giá vốn**.
- Một đồng doanh thu tinh bột mang lại lợi nhuận gần **gấp 3 lần** một đồng doanh thu ngũ cốc (45% so với 16%).

**Kịch bản minh họa:** nếu tỷ trọng doanh thu của trái cây và tinh bột tăng từ 13,8% lên 20% (giữ nguyên biên từng nhóm), tỷ suất lợi nhuận gộp chung tăng từ 18,4% lên khoảng **19,5%**, tương đương thêm khoảng **4,9 tỷ đồng** lợi nhuận trên cùng quy mô doanh thu mà không cần tăng giá. Đây chỉ là phép tính minh họa độ lớn, không phải dự báo.

```mermaid
flowchart LR
  A["Hàng bán chạy, lãi mỏng<br/>ngũ cốc, cacao, đậu"] -->|"hút khách vào giỏ"| B["Gắn thêm hàng lãi cao<br/>tinh bột nghệ, bột bơ"]
  B --> C["Biên lợi nhuận mỗi đơn tăng<br/>không cần giảm hay tăng giá"]
```

**Suy luận và đề xuất thử nghiệm:** bảo vệ hàng chủ lực nhưng đưa mặt hàng biên cao vào cùng đơn bằng bộ sản phẩm và vị trí bán kèm. Mọi quyết định về giá và khuyến mãi cần tính thêm phí sàn, quảng cáo, vận chuyển, những khoản chưa nằm trong lợi nhuận gộp.

### 4.2 Doanh thu dồn vào ít mặt hàng, danh mục cần được phân vai

- **Bột ngũ cốc dinh dưỡng** (khoảng 48,0 tỷ) và **bột cacao** (khoảng 45,8 tỷ) chiếm **21,5%** tổng doanh thu. Bột ngũ cốc dinh dưỡng có mặt trong khoảng 94 nghìn đơn, tức **gần một nửa số đơn**.
- **11 mặt hàng đầu** chiếm 58,8% doanh thu; **30 mặt hàng cuối** chỉ chiếm khoảng 20%. Mỗi mã đuôi dài chỉ tạo khoảng 0,1–0,5 tỷ lợi nhuận gộp, thấp hơn mặt hàng đầu bảng khoảng 70 lần.

| Tầng | Nhóm hàng | Vai trò |
|---|---|---|
| **1. Nền tảng** | Ngũ cốc, đậu và hạt, củ quả (55,93% doanh thu) | Giữ thị phần, tạo dòng tiền và lượng khách |
| **2. Giá trị gia tăng** | Nguyên liệu làm đẹp, trái cây, tinh bột | Nâng biên; trái cây và tinh bột là "ngôi sao lợi nhuận" |
| **3. Chuyên biệt** | Lá, hoa, vỏ và rễ, gia vị | Tạo khác biệt thương hiệu, đủ nguyên liệu cho khách làm bánh |

**Suy luận và đề xuất thử nghiệm:** ưu tiên sẵn hàng, chất lượng và hiển thị cho nhóm đầu bảng, vì nếu thị hiếu hoặc giá cạnh tranh thay đổi ở vài mã này, tổng doanh thu sẽ bị ảnh hưởng ngay. Với nhóm đuôi dài, cần xét doanh thu, lợi nhuận, vòng quay tồn kho, rủi ro hết hạn và vai trò chiến lược trước khi giữ, gộp vào bộ sản phẩm hay ngừng bán; doanh thu thấp tự nó chưa đủ làm lý do loại bỏ.

### 4.3 Một số cặp mặt hàng có mức đồng mua rất cao, gợi mở cơ hội xây dựng bộ sản phẩm

> Tỷ lệ đồng mua đo độ phổ biến của một cặp trong toàn bộ đơn hàng. Chỉ số này chưa đủ để kết luận hai mặt hàng có quan hệ kết hợp mạnh; điều đó cần kiểm tra thêm bằng độ tin cậy và độ nâng của luật kết hợp.

- **Bộ ba lõi:** ngũ cốc – đậu hạt (128,7 nghìn đơn), đậu hạt – củ quả (127,5 nghìn), ngũ cốc – củ quả (112,1 nghìn): gợi ý một "bữa dinh dưỡng" được ghép từ tinh bột lành mạnh, đạm thực vật và chất xơ.
- **Cặp mạnh nhất:** bột ngũ cốc dinh dưỡng + bột hạt sen mix cùng xuất hiện trong **81.657 đơn (41,5%)**; sáu cặp đầu đều có tỷ lệ đồng mua trên 35%, đều xoay quanh ngũ cốc, hạt, cacao và đậu đen.
- **Bột cacao có mặt ở hầu hết các cặp mạnh**, nên là hương vị "mở đường" để khách chấp nhận các loại bột công dụng khó uống như khổ qua rừng hay mầm đậu nành.
- **Nhóm đậu hạt là "mỏ neo"** của danh mục: kể cả khi mua gia vị hay dược liệu, khách vẫn thường mua kèm. **Nhóm lá là cầu nối** giữa dinh dưỡng và chăm sóc da (kết hợp nguyên liệu làm đẹp và bột hoa).
- Tỷ lệ đồng mua giảm từ 41,5% xuống 0,1–0,2% ở các cặp gia vị – hoa – nguyên liệu làm đẹp: nhu cầu có thật nhưng phân mảnh, không nên dàn trải nguồn lực.

**Suy luận và đề xuất thử nghiệm:** các cặp mạnh nhất đều gồm mặt hàng lãi mỏng, nên giá trị lớn nhất của dữ liệu giỏ hàng là chỉ ra **chỗ gắn thêm tinh bột nghệ và bột bơ**. Tập trung vào 10–15 cặp mạnh nhất để thiết kế bộ sản phẩm và gợi ý mua kèm, và kiểm chứng bằng độ tin cậy, độ nâng của luật kết hợp cùng thử nghiệm có đối chứng, vì việc hai mặt hàng cùng xuất hiện không chứng minh gợi ý sẽ làm tăng doanh số.

### 4.4 Ba phân khúc là ba cuộc chơi khác nhau

| | **A – Sức khỏe và sắc đẹp** | **B – Gia đình** | **C – Nấu ăn và sáng tạo** |
|---|---|---|---|
| Tỷ trọng số khách | 44,3% (41.383) | 36,0% (33.623) | 19,7% |
| Đóng góp doanh thu | 22,18% (96 tỷ) | **71,11% (309 tỷ)** | 6,71% (29,1 tỷ) |
| Doanh thu mỗi khách | ~2,3 triệu | **~9,2 triệu (gấp 4 lần A)** | ~1,6 triệu |
| Giá trị đơn trung bình | ~1,5 triệu | ~3,0 triệu | ~1,0 triệu |
| Số lần mua trung bình | ~1,6 | **~3,07** | ~1,55 |
| Khách chỉ mua một lần | **72,5%** (30.008/41.383) | **40,3%** (13.546/33.623) | ~70% (suy ra: khoảng 12,9 nghìn trên khoảng 18,4 nghìn khách) |
| Khách mua đúng 5 lần / đúng 10 lần | 880 / 2 | 2.579 / 312 | không có số liệu tương ứng (chỉ 97 khách mua đúng 6 lần) |
| Chịu chi cho | Collagen 17,2 tỷ, ngọc trai 8,5 tỷ, đất sét 6,4 tỷ | Lương thực gia đình, **đồ ăn dặm hơn 40 tỷ**, làm đẹp cho mẹ gần 15 tỷ | Cacao 3,3 tỷ, **bột bơ 2,7 tỷ** (A chỉ 0,9 tỷ) |
| Biên nhóm hàng chủ lực | Nguyên liệu làm đẹp: **14%** | Củ quả: 16% | Trái cây: ~30,5% |

- **Toàn bộ khách:** khoảng **60%** khách (56.428 trên 93,4 nghìn) chỉ mua một lần, tức khoảng 40% đã mua từ hai lần trở lên. Xét doanh thu mỗi khách, mất một khách nhóm B tương đương mất bốn khách nhóm A. Các tỷ lệ này suy ra từ phân phối số lần mua của khách; khách mới vào cuối giai đoạn có thể chưa đủ thời gian mua lại nên tỷ lệ mua một lần có thể bị đẩy cao.
- **Nhóm A không phải khách "rẻ":** họ chi nhiều nhất cho collagen, nhưng nhóm nguyên liệu làm đẹp chỉ có biên gộp 14%. *Suy luận:* quảng cáo riêng cho nhóm này có thể khó có lãi nếu chi phí quảng cáo cao; cần dữ liệu chi phí để kết luận, và nên thử gắn với mặt hàng biên cao.
- **Nhóm B không chỉ mua lương thực:** thị trường đồ ăn dặm (cà chua, bí đỏ, củ dền, khoai tây) khoảng 42,9 tỷ, và các bà mẹ chi gần 15 tỷ cho chính mình (collagen, mầm đậu nành). Một số khách chi hàng chục triệu (*suy luận:* có thể là khách mua để bán lại).
- **Nhóm C:** bột bơ là nguyên liệu đặc trưng; matcha chỉ đạt 0,48 tỷ nên là cơ hội chưa khai thác.
- **Phân bố chi tiêu:** nhóm C tập trung ở 0,5–1 triệu; nhóm A ở 1–1,5 triệu và gần như không vượt 4,5 triệu; nhóm B ở 2–4 triệu và kéo dài tới 44–53 triệu. *Đề xuất thử nghiệm:* chia hạng thành viên theo mức chi, ví dụ Đồng (dưới 1 triệu), Vàng (1–5 triệu), Kim cương (trên 10 triệu), kèm chăm sóc riêng cho khách trên 20 triệu.
- **Kịch bản minh họa về giữ chân:** nếu 10% trong 30.008 khách nhóm A chỉ mua một lần quay lại thêm một đơn trị giá trung bình 1,5 triệu, doanh thu tăng khoảng 4,5 tỷ đồng mà không tốn chi phí thu hút khách mới.

**Suy luận và đề xuất thử nghiệm:** nhóm B cần giữ chân và độ tin cậy dịch vụ; nhóm A cần thử nghiệm hướng dẫn sau mua và ưu đãi lần mua thứ hai; nhóm C cần gói lớn và bộ sản phẩm chuyên dụng. Khoảng cách trung bình 68,3 ngày giữa hai lần mua gợi ý thử nhắc mua lại sớm hơn, ví dụ quanh ngày thứ 45.

### 4.5 Nhu cầu lệch pha theo mùa

| Giai đoạn | Dấu hiệu | Ý nghĩa |
|---|---|---|
| **Tháng 12 – tháng 2** | Trong cả giai đoạn 2022–2024, tổng lợi nhuận gộp của các tháng 1 là 10,6 tỷ, các tháng 12 là 9,7 tỷ và các tháng 2 là 8,2 tỷ; ba nhóm tháng này cộng 28,5 tỷ, khoảng 36% tổng lợi nhuận gộp của cả giai đoạn | Mùa cao điểm, nhóm B dẫn dắt |
| **Tháng 3 – tháng 7** | Tổng lợi nhuận gộp giảm từ 5,7 tỷ (các tháng 3) xuống đáy 3,9 tỷ (các tháng 4); doanh thu trung bình mỗi năm của tháng 4 chỉ 7,33 tỷ, so với 18,56 tỷ của tháng 1 | Vùng trũng, chi phí cố định dễ ăn mòn lợi nhuận |
| **Tháng 8 – tháng 9** | Tổng lợi nhuận gộp các tháng 8 và 9 lần lượt là 7,7 và 8,2 tỷ | Đỉnh phụ (dịp Trung thu, tựu trường) |
| **Tháng 10 – tháng 11** | Tổng lợi nhuận gộp các tháng 10 và 11 còn 6,3 và 5,1 tỷ | Nhóm A mạnh nhưng biên bị nhường cho khuyến mãi |

- **Hai phân khúc lớn đi lệch pha:** nhóm B đạt đỉnh tháng 1, 8 và 12 (đáy tháng 4–5); nhóm A đạt đỉnh tháng 5 và tháng 10 (đáy tháng 1–2 và tháng 8). Tháng 5, số khách mới của nhóm A gấp khoảng 4–5 lần nhóm B. Vì vậy doanh nghiệp luôn có một nhóm khách hoạt động mạnh, nhưng chạy sai thông điệp (quảng cáo gia đình vào tháng 5, quảng cáo giảm cân vào tháng 1) sẽ lãng phí.
- **Nhóm nguyên liệu làm đẹp chạy ngược mùa:** tháng 4 và tháng 5 đạt 1,43 và 1,84 tỷ doanh thu trung bình mỗi năm, cao hơn cả tháng 1, giúp lợi nhuận quý II đỡ sụt sâu. Ngũ cốc thì sụt mạnh: từ 5,56 tỷ (tháng 1) xuống 1,19 tỷ (tháng 4), tính theo doanh thu trung bình mỗi năm.
- **Nhịp ngắn hạn:** doanh thu trung bình mỗi ngày thấp nhất vào thứ Hai (326,6 triệu), cao nhất vào Chủ nhật (467,5 triệu), chênh 43%. Các ngày lễ cuối năm đạt khoảng 630–650 triệu mỗi ngày, cao hơn Valentine (472,6 triệu) và Black Friday (376,5 triệu). Ngày lễ có hai kiểu: *chuẩn bị và tặng quà* (đạt đỉnh **trước** ngày lễ) và *khuyến mãi kéo dài* (duy trì cao **sau** ngày chính).

**Suy luận và đề xuất thử nghiệm:** gắn kế hoạch tồn kho và chiến dịch với nhịp của từng phân khúc. Các giải thích về ngày lễ, thời tiết hay lối sống là giả thuyết cần kiểm chứng thêm; nên thử nghiệm thời điểm nhắc mua lại (ngày 45, ngày 60) thay vì mặc định một lịch chung.

<a id="bang-dieu-khien"></a>
## 📊 5. Hệ thống 5 bảng điều khiển

| # | Bảng điều khiển | Câu hỏi trả lời | Nội dung chính | Kết luận chính |
|---|---|---|---|---|
| 1 | **Tổng quan kinh doanh** | Doanh nghiệp đang hoạt động ra sao? | Chỉ số 3 năm, cơ cấu khách theo phân khúc và tháng, lợi nhuận theo nhóm hàng và mặt hàng, thác nước lợi nhuận theo tháng | Doanh thu vững nhưng biên mỏng, lợi nhuận phụ thuộc vài nhóm hàng và vài tháng |
| 2 | **Tổng quan hàng hóa** | Mặt hàng nào bán chạy, mặt hàng nào sinh lời? | Xếp hạng theo 4 chỉ số (chia màu theo phân khúc), Pareto, ma trận doanh số – biên lợi nhuận, biểu đồ cây, xu hướng nhóm hàng theo tháng | Bán chạy và sinh lời là hai tập mặt hàng khác nhau |
| 3 | **Phân tích giỏ hàng** | Khách mua chung những gì? | Bản đồ nhiệt đồng mua theo nhóm hàng, bảng cặp mặt hàng kèm tỷ lệ đồng mua | Có bộ ba lõi và cặp bán rất mạnh; cacao là hương vị mở đường |
| 4 | **Phân tích khách hàng** | Ai đáng giữ, ai đang rời đi? | Số lần mua, mức chi, giá trị đơn, tần suất, chi tiêu theo nhóm và mặt hàng, tỷ trọng, nhịp khách theo tháng | Nhóm gia đình là trụ cột; nhóm sắc đẹp phần lớn chỉ mua một lần |
| 5 | **Phân tích mùa vụ** | Khi nào tăng tốc, khi nào chuẩn bị cho nhu cầu thấp? | Theo tháng, tuần, ngày, giờ, ngày lễ; so sánh nhóm hàng và phân khúc | Nhu cầu lệch pha giữa các phân khúc |

![Tổng quan hàng hóa](images/dashboard2_product_overview.png)
![Phân tích giỏ hàng](images/dashboard3_market_basket.png)
![Phân tích khách hàng](images/dashboard4_customer.png)
![Phân tích mùa vụ](images/dashboard5_seasonality.png)

<a id="khuyen-nghi"></a>
## 📈 6. Khuyến nghị ưu tiên

Đây là **các đề xuất thử nghiệm** rút ra từ phát hiện ở mục 4, không phải kết quả đã được chứng minh. Mỗi đề xuất ghi rõ phát hiện làm căn cứ và giả định cần kiểm chứng; tác động thực tế cần được đo bằng chỉ số tương ứng và, khi có thể, bằng thử nghiệm có đối chứng.

| Ưu tiên | Đề xuất thử nghiệm | Phát hiện làm căn cứ | Giả định cần kiểm chứng | Độ khó | Chỉ số theo dõi |
|---|---|---|---|---|---|
| 1 | Gắn mặt hàng biên cao (tinh bột nghệ, bột bơ) vào đơn có mặt hàng bán chạy, ví dụ bộ "ngũ cốc + tinh bột nghệ", "ngọc trai + tinh bột nghệ" cho nhóm A, "ăn dặm bốn màu" cho nhóm B | Mặt hàng bán chạy chỉ lãi 13–18%, tinh bột nghệ và bột bơ trên 50%; các cặp ngũ cốc có tỷ lệ đồng mua cao | Khách chấp nhận bộ sản phẩm và biên của bộ sau khuyến mãi vẫn cao hơn | Thấp | Tỷ suất lợi nhuận gộp mỗi đơn, tỷ lệ đơn có mặt hàng biên cao |
| 2 | Thử nghiệm có đối chứng gợi ý mua kèm từ 10–15 cặp có tỷ lệ đồng mua cao; tính thêm độ tin cậy và độ nâng | Cặp đầu bảng xuất hiện trong 41,5% số đơn | Gợi ý làm tăng giá trị đơn, không chỉ phản ánh thói quen sẵn có | Thấp | Giá trị đơn trung bình, số sản phẩm mỗi đơn |
| 3 | Chương trình giữ chân nhóm B: gói giao định kỳ, ưu đãi vận chuyển có điều kiện (ví dụ theo ngưỡng giá trị đơn), hạng thành viên theo mức chi | Nhóm B: 36% số khách, 71,11% doanh thu, tần suất khoảng 3,07 | Chi phí vận chuyển và chiết khấu không làm lợi nhuận sau ưu đãi âm (dữ liệu chưa có chi phí vận chuyển) | Trung bình | Tần suất mua, tỷ lệ khách mua từ hai lần, lợi nhuận gộp sau ưu đãi |
| 4 | Kéo khách nhóm A mua lần hai: hướng dẫn sau mua, bộ dùng thử, nhắc mua lại (thử ở ngày 45 và 60); xem lại hiệu quả quảng cáo riêng cho nguyên liệu làm đẹp | 72,5% khách nhóm A chỉ mua một lần; nhóm nguyên liệu làm đẹp có biên gộp 14% | Hướng dẫn và nhắc mua thật sự tăng mua lại; chi phí quảng cáo thực tế (chưa có trong dữ liệu) làm biên không còn dư địa | Trung bình | Tỷ lệ mua lần hai, khoảng cách giữa hai lần mua |
| 5 | Lập kế hoạch tồn kho và chiến dịch theo mẫu hình tháng và phân khúc: nhập hàng lệch pha, hạn chế tồn kho ở quý II, dự phòng tiền mặt cho giai đoạn nhu cầu thấp | Tổng lợi nhuận các tháng 1 gấp 2,7 lần các tháng 4; hai phân khúc lớn đạt đỉnh lệch nhau | Mẫu hình lặp lại; nguyên nhân (thời tiết, lễ hội) mới chỉ là giả thuyết | Trung bình | Doanh thu theo quý, hàng cận hạn, vòng quay tồn kho |
| 6 | Khảo sát nhu cầu và thử quy mô nhỏ một dòng sản phẩm mùa hè (ví dụ bột rau má dừa, trà bí đao hòa tan, sắn dây mix chanh leo) | Vùng trũng tháng 3–7; nhóm nguyên liệu làm đẹp ngược mùa | Có nhu cầu thực cho sản phẩm mới (dữ liệu chưa cho biết) | Trung bình | Doanh thu tháng 4–7 |
| 7 | Thử gói lớn và giá sỉ cho nhóm C; định vị bột bơ cho thợ làm bánh | Nhóm C chi 2,7 tỷ cho bột bơ (nhóm A: 0,9 tỷ); matcha chỉ 0,48 tỷ | Khách nhóm C có nhu cầu mua lô lớn | Thấp | Giá trị đơn nhóm C, số khách mua theo lô |

**Gợi ý lịch theo quý (dựa trên mẫu hình đã quan sát):** quý 1 hướng tới nhóm B và C (quà Tết, chuẩn bị tồn kho từ cuối năm trước); quý 2 hướng tới nhóm A (chiến dịch mùa hè, tồn kho ở mức thấp); quý 3 hướng tới nhóm B và C (nguyên liệu làm bánh Trung thu, nhập hàng theo kế hoạch); quý 4 hướng tới nhóm A rồi nhóm B (chuỗi khuyến mãi nhiều giai đoạn, nâng dần tồn kho cho Tết).

<a id="han-che"></a>
## ⚠️ 7. Hạn chế

- **Dữ liệu mô phỏng:** phát hiện chỉ đúng trong phạm vi nghiên cứu tình huống; quy trình và cách đặt vấn đề vẫn áp dụng được cho dữ liệu thật.
- **Chỉ có lợi nhuận gộp:** chưa gồm phí sàn, quảng cáo, giảm giá, hoàn trả và chi phí vận hành, nên chưa thể kết luận về lợi nhuận ròng. Các khuyến nghị về biên cần được kiểm chứng lại khi có đủ chi phí.
- **Chân dung phân khúc là giả định:** độ tuổi, giới tính, tình trạng gia đình và nghề nghiệp không có trong dữ liệu giao dịch; chỉ mã phân khúc và hành vi mua là quan sát được.
- **Phân phối số lần mua:** tỷ lệ khách chỉ mua một lần có thể bị đẩy cao do khách mới vào cuối giai đoạn chưa đủ thời gian mua lại; chưa phân tích theo từng nhóm khách cùng thời điểm gia nhập.
- **Cơ sở của số liệu theo tháng không giống nhau** (doanh thu: trung bình mỗi năm; lợi nhuận gộp: tổng ba năm), nên chỉ so sánh tỷ lệ trong cùng một loại.
- **Tương quan, không phải nhân quả:** các cặp mua chung và quy luật mùa vụ cho thấy mẫu hình, không chứng minh tác động của gợi ý hay nguyên nhân của biến động.
- **Kịch bản minh họa** (nâng tỷ trọng hàng lãi cao, giữ chân nhóm A) dùng giả định đơn giản về biên và giá trị đơn, chỉ nhằm cho thấy độ lớn.
- Bảng giá niêm yết dùng để giải thích cấu trúc biên; biên thực tế trong dữ liệu có thể chênh nhẹ do khuyến mãi và cơ cấu đơn.

<a id="ky-nang"></a>
## 🤗 8. Kỹ năng thể hiện

- Xây dựng 5 bảng điều khiển Tableau liên kết, từ tổng quan đến chi tiết.
- Định nghĩa chỉ số chuẩn và tổng hợp đúng mức dòng sản phẩm, mức đơn hàng.
- Phân tích hiệu quả danh mục: tách "bán chạy" khỏi "sinh lời" bằng ma trận doanh số – biên và truy về cấu trúc giá.
- Phân tích giỏ hàng và chuyển thành bộ sản phẩm, gợi ý mua kèm.
- Phân khúc khách hàng, phân tích mua lặp lại, thiết kế hạng thành viên từ phân bố chi tiêu.
- Phân tích mùa vụ theo nhiều chiều và xây lịch kinh doanh.
- Chuyển phát hiện thành khuyến nghị có thứ tự ưu tiên, nêu rõ giả định và hạn chế.

## 📁 Cấu trúc repo

```text
.
├── README.md
├── tableau/    # workbook .twbx hoặc các tệp hỗ trợ (nếu được phép chia sẻ)
└── images/     # ảnh chụp 5 bảng điều khiển
```
