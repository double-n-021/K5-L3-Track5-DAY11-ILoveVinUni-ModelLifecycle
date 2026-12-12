# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast phiên bản `2.0` đang ở giai đoạn `VAN_HANH` (ngưỡng duyệt `0.50`), mã băm mô hình `2d8267ed` (khớp `ket-qua/so-mo-hinh.json` và `ket-qua/v2-mo-hinh.json`).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 (`PHAT_TRIEN->VAN_HANH`) do `NHOM_PT` tự gửi bị từ chối (`TU_CHOI`) vì ba lỗi kiểm soát: nhảy cóc giai đoạn `KIEM_DINH`, người phát triển không được tự duyệt mô hình của mình (vi phạm phân tách nhiệm vụ), và thiếu bằng chứng `EV-CN`, `EV-GS`.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: Bước 3 `RR_AI` duyệt `PHAT_TRIEN->KIEM_DINH` dựa trên `EV-DS; EV-CB; EV-MC`; sau đó bước 4 **`UB_AI`** (Ủy ban Quản trị AI) duyệt `KIEM_DINH->VAN_HANH` dựa trên bộ bằng chứng `EV-KD; EV-GS; EV-CN`.

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: **`T4`** là tháng đầu tiên chạm ngưỡng dừng, đồng thời ở cả ba chỉ số: `PSI_DAU_VAO = 1.29` (`>= 0.25`), `TY_LE_KHOP = 0.57` (`<= 0.58`) và `LECH_TY_LE_DUYET = 0.32` (`>= 0.12`).
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): Mã **`TD-03`** (`DU_LIEU_NGUON`) — Phòng Đào tạo tự ý đổi bộ đề bài kiểm tra lái xe và luật sang đề B (`bao_cho_chu_mo_hinh = KHONG`), khiến phân bố `diem_bai_test` trôi mạnh (`PSI = 1.29`), tỷ lệ đề xuất duyệt tăng vọt lên `0.87` và nhân viên phải đảo quyết định hàng loạt (`trôi khái niệm` do thang điểm mới).
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: **Nhóm ứng viên nữ mới vào nghề** bị ảnh hưởng rõ rệt (do hợp tác Hội Nữ lái xe `TD-05`): số ứng viên nữ tăng từ `108` (`T4`) lên `283` (`T5`), tỷ lệ ứng viên nữ có `<= 2` năm kinh nghiệm nhảy từ `0.42` lên `0.77` (trong khi nam chỉ là `0.20`), kéo tỷ lệ đề xuất duyệt của nữ xuống `0.47` so với nam `0.56` và làm **`DI_GIOI_TINH` giảm từ `0.99` xuống `0.83`** (`0.8287`, chạm ngưỡng cảnh báo `< 0.85`).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm; PSI lớn nhất ở **`T5` là `0.18`** (`0.1819`) và **`T6` là `0.17`** (`0.1733`), riêng `diem_bai_test` giữ ở `0.0023`.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Toàn bộ `800` quyết định trong `T6` chạy phiên bản `2.0` (`2d8267ed`) nhưng bị áp **ngưỡng `0.58`** trái phép thay cho ngưỡng **`0.50`** đã được `UB_AI` duyệt (`TD-01`), và trong `du-lieu/nhat-ky-thay-doi.csv` **không có dòng thay đổi nào** cho tháng T6 (truy vết điển hình `Q04002` điểm `0.5534` và `Q04010` điểm `0.5500` bị đề xuất `TU_CHOI` thay vì `DUYET`).
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: **`84` hồ sơ** bị đề xuất khác đi so với ngưỡng duyệt `0.50` (`36` nữ và `48` nam; trong đó nhân viên vẫn duyệt `44` hồ sơ). Xét theo tỷ lệ trên tổng ứng viên từng nhóm, nhóm **nữ chịu tác động nặng hơn** (`36/268 ≈ 13.4%` hồ sơ nữ bị lật so với `48/532 ≈ 9.0%` hồ sơ nam), khiến `DI_GIOI_TINH` tụt từ `0.83` xuống `0.62` (`0.6169`, vượt ngưỡng dừng `< 0.80`).
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Mọi thay đổi ngưỡng quyết định của hệ thống cấp 3 phải do `CHU_HT` đề xuất, `RR_AI` và `KD` đánh giá tác động (công bằng, tỷ lệ duyệt), và **`UB_AI` phê duyệt** trước khi áp dụng; đồng thời phải ghi nhận vào **Nhật ký thay đổi (`du-lieu/nhat-ky-thay-doi.csv`)** và cập nhật **Sổ đăng ký mô hình (`ket-qua/so-mo-hinh.json`)** (không giao IT hay nhóm phát triển tự sửa trên cấu hình chạy).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG (Human-in-the-loop) — vì DriverFast đưa ra quyết định tuyển dụng ảnh hưởng trực tiếp đến cơ hội việc làm và thu nhập của ứng viên (thuộc nhóm rủi ro cao theo EU AI Act Phụ lục III 4(a)), đòi hỏi nhân viên tuyển dụng xem đề xuất kèm lý do và tự ra quyết định cuối để chống thiên lệch tự động hóa.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (`VH` — người trong vòng quyết định, Tuyến 1) được quyền đảo đề xuất của mô hình khi có lý do hợp lệ (như kinh nghiệm lái xe an toàn thực tế không nằm trong điểm test, thay đổi thang đề thi nguồn chưa quy đổi, hoặc lỗi/thiếu dữ liệu đầu vào) và phải ghi rõ lý do vào nhật ký quyết định.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: **Chủ hệ thống (`CHU_HT`), Trưởng phòng Rủi ro AI (`RR_AI`) hoặc Ủy ban Quản trị AI (`UB_AI`)** có thẩm quyền dừng hoặc khôi phục mô hình **trong tối đa `24 giờ`** (và xử lý khẩn cấp trong `4 giờ` khi phát hiện thay đổi ngưỡng trái phép hoặc `DI < 0.80`); IT và Nhóm phát triển chỉ thực thi kỹ thuật theo lệnh dừng, không tự quyết định.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tỷ lệ nhân viên đảo đề xuất tăng từ **`0.29` (`29%`) ở Tháng 1** lên **`0.43` (`43%`) ở Tháng 4** (trong khi tỷ lệ khớp giảm từ `0.71` xuống `0.57`). Sự nhảy vọt này phản ánh mô hình đã lệch mạnh khỏi thực tế khi nguồn điểm test đổi sang đề B (`TD-03`), buộc nhân viên phải phản biện và đảo gần một nửa số đề xuất của AI trước khi có nhãn an toàn giao thông thật.
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: **Huấn luyện lại** khi có trôi dữ liệu/khái niệm kéo dài (`PSI >= 0.25` hoặc `TY_LE_KHOP <= 0.58`), đã điều tra rõ nguyên nhân gốc và có dữ liệu nhãn mới sạch, sau đó phiên bản mới phải qua lại đủ cổng `G2 -> G3 -> G4`. **Ngừng dùng** khi mục đích tuyển dụng không còn, dữ liệu huấn luyện mất cơ sở pháp lý, sự cố công bằng (`DI < 0.80`) không khắc phục được trong ngưỡng cho phép hoặc đã có phiên bản thay thế đạt cổng.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): KHOI_PHUC
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) **`CHU_HT`** khôi phục ngay cấu hình ngưỡng được duyệt `0.50` trên môi trường vận hành và tổ chức rà soát lại `84` hồ sơ bị ảnh hưởng ở T6 (đặc biệt `36` hồ sơ nữ bị đề xuất sai) trong vòng **`2 ngày làm việc`**; (2) **`RR_AI`** chủ trì điều tra truy vết nhật ký triển khai để xác định cá nhân/quy trình đã đổi ngưỡng `0.58` trái phép, khóa quyền sửa cấu hình không có chữ ký cổng `UB_AI` trong vòng **`3 ngày làm việc`**; (3) **`KD`** phối hợp `CHU_HT` thực hiện đánh giá lại công bằng (`DI_GIOI_TINH`) cho nhóm ứng viên nữ mới vào nghề sau `TD-05` và trình báo cáo lên `UB_AI` trong vòng **`5 ngày làm việc`**.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: **`THAY_DOI_KHONG_DUYET`** — giống nhất với **tháng `T6`** của DriverFast (triển khai/thay đổi cấu hình không được kiểm soát và không có vết phê duyệt trong sổ thay đổi: Knight Capital bỏ sót 1 trong 8 máy chủ khi cập nhật bộ định tuyến SMARS ngày 1/8/2012 khiến cờ cũ kích hoạt lại mã "Power Peg", gây lỗ hơn 460 triệu USD và bị SEC phạt 12 triệu USD).
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: Hệ thống nội bộ tự động gửi **`97` email cảnh báo** (*"BNET rejects" / "Power Peg disabled"*) bắt đầu từ ~8:01 a.m. ET trước giờ mở cửa 9:30 a.m. ET (theo lệnh SEC số `34-70694`), nhưng không ai dừng hệ thống vì các email này không được định dạng/xếp loại là cảnh báo sự cố khẩn cấp cần hành động và không có quy trình dừng gắn với người chịu trách nhiệm rõ ràng.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): NYDFS phân tích dữ liệu thẩm định của khoảng **`400,000` hồ sơ đăng ký tại bang New York** (`approximately 400,000 New York State applicants`) và kết luận **`KHONG_VI_PHAM`** luật cho vay công bằng (không tìm thấy bằng chứng phân biệt đối xử bất hợp pháp theo giới tính; nhưng chỉ ra lỗ hổng minh bạch giải thích cho khách hàng — cho thấy một khiếu nại lan truyền cá lẻ không tự cấu thành bằng chứng thống kê nếu thiếu phân tích cỡ mẫu lớn có kiểm soát).
- SR 11-7: ba thành phần của thẩm định mô hình: **(1) Đánh giá tính hợp lý về khái niệm** (*Evaluation of Conceptual Soundness*), **(2) Giám sát liên tục** (*Ongoing Monitoring*), và **(3) Phân tích kết quả** (*Outcomes Analysis*, đối chiếu dự đoán với kết quả thực tế qua backtesting).
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: **`TY_LE_KHOP`** (đối chiếu đề xuất của mô hình với quyết định cuối của nhân viên tuyển dụng làm nhãn thay thế) là chỉ số gần nhất với *Outcomes Analysis*; giới hạn cốt lõi là khi nhãn thật (tài xế lái an toàn hay không) đến muộn hàng tháng và chỉ quan sát được ở người được nhận, việc dùng quyết định cuối của nhân viên làm nhãn thay thế dễ bị nhiễu bởi **thiên lệch tự động hóa** (nhân viên nhìn thấy đề xuất của mô hình trước khi tự quyết).
