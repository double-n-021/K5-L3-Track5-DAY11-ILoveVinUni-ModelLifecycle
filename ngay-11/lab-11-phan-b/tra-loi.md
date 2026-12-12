# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối 4 đặc trưng đầu vào tháng t cùng phân phối với tập kiểm định (n = 800, không trôi dữ liệu) | Phân phối ít nhất một đặc trưng ở tháng t lệch khỏi tập kiểm định (PSI lớn nhất > ngưỡng không) | 0.01 | Một phía (phải, PSI ≥ 0 và chỉ giá trị lớn mới là trôi) |
| Đặc trưng × tháng | Phân phối đặc trưng c ở tháng t trùng với tập kiểm định (không trôi tại ô c, t) | Phân phối đặc trưng c ở tháng t khác tập kiểm định (có trôi tại ô c, t) | 0.05 (hiệu chỉnh Bonferroni α/24 và BH q=0.05) | Một phía (phải trên thống kê χ² ≥ 0) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ mô hình đề xuất duyệt ổn định quanh mức nền ban đầu (không dịch chuyển quy trình) | Tỷ lệ đề xuất duyệt dịch chuyển tăng hoặc giảm so với mức nền từ một điểm thời gian | Thiết kế CUSUM k=0.5, h=5 (ARL0 ≈ 465 mỗi phía) | Hai phía (theo dõi cả dịch chuyển tăng S+ và giảm S−) |
| DI giới tính tháng t | Tỷ số tỷ lệ duyệt nữ/nam đạt ngưỡng tối thiểu (DI ≥ 0.80) | Tỷ số tỷ lệ duyệt nữ/nam giảm xuống dưới ngưỡng (DI < 0.80) | 0.05 (đánh giá qua KTC 95% bootstrap phân tầng) | Một phía (trái) cho suy giảm DI < 0.80; báo cáo KTC 95% hai phía |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3 (PSI 0.174, p = 0.0005), T4 (PSI 1.286, p = 0.0005), T5 (PSI 0.182, p = 0.0005), và T6 (PSI 0.173, p = 0.0005); trong khi T1 (p = 0.1059) và T2 (p = 0.3018) không bác bỏ H0.
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Rất **lỏng** về mặt thống kê, vì ở n = 800 phân vị 99 của PSI lớn nhất dưới H0 chỉ là 0.019 (chỉ có 1% báo động giả ở ngưỡng 0.019), nên ngưỡng 0.10 cao gấp hơn 5 lần phân vị 99 (còn ngưỡng 0.25 cao gấp ~13 lần); nghĩa là bất kỳ PSI nào >= 0.10 ở n = 800 đều chắc chắn có ý nghĩa thống kê, nhưng có thể bỏ sót trôi vừa trong vùng 0.02–0.09 nếu coi 0.10 là ranh giới thống kê.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn ở cả 4 đặc trưng (0.017 vs 0.017; 0.014 vs 0.014; 0.017 vs 0.017; 0.012 vs 0.012). Hệ số là 1/N vì quy trình bootstrap giữ cố định toàn bộ tập gốc M = 977 và chỉ rút mẫu lại tháng vận hành cỡ N = 800 (một mẫu biến thiên thay vì hai mẫu độc lập cùng biến thiên).
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau; p = 0.0005 bị chặn dưới bởi số lần lặp bootstrap (1/(2000+1)) nên không phản ánh độ lớn thực tế: ở T4, PSI `diem_bai_test` lên tới 1.286 (gây thay đổi khái niệm lớn, đẩy lệch tỷ lệ duyệt 0.3192), còn ở T6, PSI đầu vào chỉ là 0.173 trên `nam_kinh_nghiem` (nhẹ hơn nhiều về đầu vào — vấn đề thật của T6 nằm ở ngưỡng 0.58 trái phép chứ không phải mức độ trôi đầu vào).

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5 (trên tổng 24 phép kiểm).
- Ô bị loại sau hiệu chỉnh: Ô (T5, Loại xe) với χ² = 7.0, bậc tự do = 2, p = 3.06e-02 (0.0306), bị loại bởi cả Bonferroni (ngưỡng p <= 0.00208) lẫn Benjamini–Hochberg (FDR 0.05).
- Vì sao ô đó nhiều khả năng là báo động sai: Thứ nhất, khi chạy 24 phép kiểm định độc lập ở α = 0.05, kỳ vọng số báo động sai là 1.2 và xác suất có ít nhất một báo động sai lên tới ~0.71, nên p = 0.0306 dễ xuất hiện do ngẫu nhiên và không vượt qua ngưỡng hiệu chỉnh đa kiểm định; thứ hai, độ lớn thực tế PSI của Loại xe ở T5 chỉ là 0.0158 (~0.02), quá nhỏ để coi là trôi vận hành thật.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (lần báo tăng đầu tiên tại Q02421, khớp thời điểm đổi đề B theo TD-03).
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (lần báo giảm đầu tiên tại Q04116, khớp thời điểm áp ngưỡng 0.58 trái phép).
- Báo động không nối được với thay đổi nào trong nhật ký: Lần báo giảm ở tháng T2 (mã quyết định Q01503, điểm bắt đầu ước lượng Q01494) không nối được với bất kỳ dòng nào trong `du-lieu/nhat-ky-thay-doi.csv` hay thay đổi cột `nguong`.
- Giải thích bằng ARL0: Với k = 0.5, h = 5.0, độ dài chạy trung bình dưới trạng thái ổn định (ARL0) là khoảng 465 quan sát cho mỗi phía; do đó trên giai đoạn ổn định T1–T2 (1.600 quyết định) hay toàn chuỗi 4.800 quyết định (tương đương ~10 lần ARL0 ở mỗi phía), việc xuất hiện báo động giả ngẫu nhiên như Q01503 ở T2 là bình thường về mặt thống kê, nên mọi báo động CUSUM phải được đối chiếu với nhật ký thay đổi và cấu hình trước khi kết luận sự cố thật.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 ([0.91, 1.00], nằm hoàn toàn trên 0.80) và T6 ([0.50, 0.75], nằm hoàn toàn dưới 0.80); bốn tháng còn lại T1 ([0.75, 0.99]), T2 ([0.78, 0.99]), T3 ([0.79, 1.00]) và T5 ([0.71, 0.96]) đều chứa 0.80.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362 ứng viên nữ (≈ 4 tháng gộp ở mức ~100 nữ/tháng, với α = 0.05 một phía, lực 0.80, p_nam = 0.59, H0: DI = 0.91; đây là cận dưới vì bỏ qua nhiễu của p_nam).
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Không chỉ dựa vào điểm ước lượng DI từng tháng khi cỡ mẫu nữ nhỏ (~100 nữ/tháng, vì KTC chứa 0.80 chỉ nói "chưa đủ bằng chứng" chứ không chứng minh mô hình đạt công bằng); kết hợp báo cáo theo tháng (luôn ghi kèm số ứng viên nữ n và KTC 95% bootstrap phân tầng) với cửa sổ trượt gộp nhiều tháng (tối thiểu 4 tháng hoặc đạt n nữ >= 362 để đủ lực 80% phát hiện DI = 0.80), đồng thời phân tầng theo nhóm con kinh nghiệm để bắt sớm tín hiệu rủi ro như ở T5 (nữ tăng lên 283, DI = 0.83, KTC [0.71, 0.96]).

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: Đoạn 1 gộp toàn bộ 4.800 quyết định của 6 tháng làm pha loãng và che giấu trôi mạnh ở từng tháng riêng lẻ (PSI = 1.286 ở T4 và 0.173–0.182 ở T3, T5, T6). Đoạn 3 chạy 40 kiểm định mỗi tháng (tổng 240 phép) ở p < 0.05 mà không hiệu chỉnh đa kiểm định (kỳ vọng ~2 báo động giả/tháng dưới H0) và không xem độ lớn đã vội đòi huấn luyện lại ở T2. Đoạn 5 kết luận "cải thiện công bằng thêm 8 điểm" dù KTC 95% của T1 ([0.75, 0.99]) và T3 ([0.79, 1.00]) chồng lấn hoàn toàn và thực tế không hề có bản cập nhật nào trong nhật ký thay đổi. Đoạn 6 tự đặt ngưỡng PSI = 0.25 sau khi đã xem dữ liệu 6 tháng để chỉ còn đúng 1 tháng vượt là lỗi HARKing, che lấp 3 tháng T3, T5, T6 đều có p = 0.0005. Đoạn 8 suy diễn sai rằng đầu vào không vượt ngưỡng ở T6 thì độ chính xác vẫn như lúc kiểm định, bỏ qua cả PSI năm kinh nghiệm = 0.173 lẫn thay đổi ngưỡng trái phép 0.58 (lật 84 hồ sơ, kéo DI xuống 0.62) và nguy cơ trôi khái niệm. Đoạn 10 nhầm p = 0.03 ở T5 (Loại xe) là bằng chứng mạnh để dừng mô hình, trong khi p = 0.0306 bị loại sau hiệu chỉnh Bonferroni/BH và độ lớn PSI chỉ là 0.0158.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843, FP = 6.128, FN = 1.709, TN = 29.775 (tổng 38.455 lượt nhập viện, trong đó 2.552 dương tính và 35.903 âm tính).
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: Độ nhạy = 0.330 (843/2.552), PPV = 0.121 (843/6.971), độ đặc hiệu = 0.829 (29.775/35.903), số cảnh báo cần xem cho một ca thật ≈ 8.27 (6.971/843).
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nếu định nghĩa mốc khởi phát gắn với thời điểm bác sĩ ra y lệnh can thiệp (ví dụ cấy máu, truyền dịch, kháng sinh) hoặc mã ICD-9 sau đó, các dấu hiệu lâm sàng và xét nghiệm mà bác sĩ đã nhìn thấy để hành động trước đó sẽ bị rò rỉ vào tập đặc trưng đầu vào (label leakage), làm mô hình học theo phản ứng của bác sĩ nên AUC lúc phát triển cao giả tạo so với khi dự đoán sớm trước can thiệp.
- Một lý do AUC theo khung giờ bị lệch: Bệnh nhân nằm viện càng lâu thì số khung giờ đóng góp càng nhiều (một ca nằm lâu tạo ra hàng trăm giờ âm tính lặp lại), làm tăng mẫu số âm tính không độc lập và đẩy độ đặc hiệu/AUC theo giờ lên cao giả tạo so với đánh giá ở cấp độ từng lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: Hiện ra ở cả **kiểm định tỷ lệ cảnh báo / tỷ lệ dương tính theo thời gian (CUSUM)** khi số cảnh báo tăng vọt +43% dù số bệnh nhân giảm −35%, lẫn **kiểm định trôi dữ liệu đầu vào (PSI / χ²)** do cơ cấu quần thể bệnh nhân nhập viện thay đổi mạnh.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: Hiệu tỷ lệ = +0.1116 (từ 0.0938 lên 0.2055), KTC 95% = [0.1004, 0.1229], không chứa 0.
- Tuần CUSUM báo động: Ngày +14 (2 tuần sau ca COVID đầu tiên, với nền 6 tuần đầu μ0 = 0.0899, sd = 0.0043, S+ vọt từ 4.73 ở ngày +7 lên 18.52 > h = 5 ở ngày +14), khớp bối cảnh Michigan tạm dừng cảnh báo vào tháng 4/2020.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Làm p-value thật **lớn hơn** con số tính theo công thức độc lập, vì các quan sát lặp lại trên cùng một bệnh nhân nằm nhiều ngày có tương quan dương nên cỡ mẫu hiệu dụng nhỏ hơn số bệnh-nhân-ngày và sai số chuẩn thật lớn hơn.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Trước hết là trôi dữ liệu đầu vào và cú sốc quần thể bệnh nhân (ca nhẹ hoãn nhập viện, bệnh nhân COVID có triệu chứng hô hấp/viêm trùng với dấu hiệu sepsis) kèm nguy cơ trôi khái niệm; khi chưa có nhãn sepsis thật chưa thể kết luận chắc chắn mô hình "hỏng" hoàn toàn, nhưng đã đủ bằng chứng thống kê rằng tỷ lệ cảnh báo tăng hơn gấp đôi gây quá tải/mệt mỏi cảnh báo cần điều tra và tạm ngưng kích hoạt tự động.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Là phép **sàng lọc (screening rule)** chứ không phải phép kiểm định giả thuyết thống kê, như chính §1607.4(D) đã nêu và kết quả Mục 4 chứng minh ở cỡ mẫu nhỏ ~100 nữ/tháng thì KTC 95% của DI rất rộng (vd [0.75, 0.99] hay [0.71, 0.96]) dễ chứa 0.80.
- Rủi ro còn lại nếu bỏ báo cáo DI: Doanh nghiệp vẫn đối mặt rủi ro kiện tụng theo Title VII (án lệ disparate impact không phụ thuộc hướng dẫn cũ), vi phạm nghĩa vụ kiểm toán công bằng bắt buộc của NYC Local Law 144, và vi phạm yêu cầu giám sát hậu thị trường/chống phân biệt đối xử với hệ thống Phụ lục III của EU AI Act cũng như Luật 134/2025/QH15.
- Câu gửi Ủy ban: Dù quy tắc 4/5 không còn trong văn bản hướng dẫn liên bang Mỹ, CaseCo vẫn duy trì giám sát DI với ngưỡng sàng lọc nội bộ 0.80 đi kèm khoảng tin cậy 95% bootstrap (và cửa sổ gộp đạt cỡ mẫu đủ lực kiểm định >= 80%) để phòng ngừa rủi ro pháp lý theo Title VII, EU AI Act và Luật 134/2025/QH15.
