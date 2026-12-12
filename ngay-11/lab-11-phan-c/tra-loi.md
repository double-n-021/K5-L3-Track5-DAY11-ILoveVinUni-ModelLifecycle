# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4, lệch +0.214.
- Độ chính xác ước lượng và thật của tháng đó: CBPE ước lượng 0.780. Tỷ lệ khớp quan sát được với quyết định cuối của nhân viên là 0.566. Lab dùng quyết định này làm nhãn thay thế cho kết quả lái xe an toàn.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Quan hệ giữa điểm và nhãn thay thế phải ổn định để dùng đường hiệu chỉnh T1. Ở T4, Phòng Đào tạo đổi sang đề B mà chưa báo cho chủ mô hình (TD-03). Cùng một điểm bài thi giờ phản ánh mức năng lực khác, nên CBPE đánh giá quá cao số đề xuất sẽ khớp với nhân viên.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: CBPE giảm nhẹ từ 0.711 ở T5 xuống 0.698 ở T6, trong khi tỷ lệ khớp quan sát được ở T6 là 0.664. Đổi ngưỡng làm đổi đề xuất của các hồ sơ sát ngưỡng và do đó đổi cách tính kỳ vọng đúng. Điểm CBPE tổng hợp chỉ cho biết mức khớp kỳ vọng. Cần đối chiếu cấu hình đã duyệt để xác định thay đổi trái phép và xem DI riêng để thấy chênh lệch giữa các nhóm.

## 2 · Conformal

- q̂: 0.677 (giá trị gốc trên 4 chữ số trong `ket-qua/phan-c-conformal.md` là 0.6767, tại hạng thứ 721 trên n = 800 hồ sơ T1 với α = 0.100).
- Tháng độ phủ thấp nhất và độ phủ: T4 có độ phủ chung 0.741, với Nam 0.754 và Nữ 0.657.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ đạt 0.848 so với 0.911 của Nam trên tập hiệu chuẩn T1. Độ phủ quan sát của Nữ thấp hơn ở cả sáu tháng.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Bảo đảm độ phủ biên 0.900 dựa vào tính hoán đổi được giữa hồ sơ mới có nhãn và dữ liệu hiệu chuẩn T1. TD-03 làm đổi phân phối điểm và ý nghĩa của điểm, khiến giả định đó mất hiệu lực ở T4. Bảo đảm biên áp dụng cho toàn bộ quần thể. Hiệu chuẩn riêng theo nhóm (Mondrian conformal) có thể cho bảo đảm trong từng nhóm nếu giả định hoán đổi vẫn giữ trong nhóm.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: Số ca có hai nhãn hoặc tập rỗng, đều có thể chuyển cho người xét. T4 có 257 ca hai nhãn, thấp hơn mức 352–382 ở các tháng còn lại. Tập nhỏ hơn cho thấy mô hình tự tin hơn. Độ phủ 0.741 chỉ quan sát được khi có nhãn.

## 3 · Ký số

- Tháng bị từ chối chạy: T6. Ngưỡng 0.580 trong nhật ký khác ngưỡng 0.500 trong cấu hình đã ký. Ở lần chạy chuẩn, chữ ký và hai mã băm tệp đều hợp lệ.
- Số quyết định bị lật: 84 đề xuất của mô hình đổi so với ngưỡng đã duyệt 0.500.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Khi đổi ngưỡng trong bản sao từ 0.500 thành 0.580 và chạy lại, HMAC báo SAI vì nội dung đã ký thay đổi. Cả sáu tháng bị từ chối, kể cả T6 dù ngưỡng lúc này trùng với bản kê đã sửa.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: Bên xác minh có thể kiểm tra chữ ký và đối chiếu danh tính được phép ký bằng chứng thư ngắn hạn, cùng bằng chứng ghi nhận trong nhật ký minh bạch. Phía xác minh không cần nắm bí mật dùng để ký.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn:
  1. **Trước khi nạp mô hình**, đối chiếu chữ ký, mã băm tệp và cấu hình chạy với bản được Ủy ban duyệt. Chặn nạp nếu có mục sai như ngưỡng ở T6. Thay đổi ở nguồn như TD-03 cần kiểm soát dữ liệu riêng.
  2. **Khi xét hồ sơ**, ưu tiên chuyển các tập hai nhãn hoặc tập rỗng cho nhân viên kiểm tra. Theo dõi mức biến động của hai loại tập, rồi đo độ phủ chung và theo nhóm khi nhãn về. Mức bảo đảm phụ thuộc vào tính hoán đổi với tập hiệu chuẩn.
  3. **Khi chờ nhãn**, theo dõi CBPE cùng PSI, DI và lệch tỷ lệ duyệt. Kiểm lại với tỷ lệ khớp khi có quyết định cuối, vì trôi khái niệm có thể làm CBPE quá lạc quan như ở T4. Giữ quy trình dừng theo ngưỡng của Phần A và tiếp tục đánh giá kết quả lái xe khi có dữ liệu.
