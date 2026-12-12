# TEAM · Track 5 · Day 11

- **Tên nhóm**: ILoveVinUni
- **Lớp**: VinUni AI Thực Chiến K5 · Level 3–4 · Track 5 (Data and AI Governance)
- **Repo làm việc của nhóm**: `double-n-021/K5-L3-Track5-DAY11-ILoveVinUni-ModelLifecycle`
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi**: Cập nhật tên nhóm đọc chéo khi ghép cặp trên lớp

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Vai trò | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|---|
| 1 | Mem A | `double-n-021` | | | Chu trình 1 (Cổng phê duyệt), đăng ký mô hình v2 & tổng hợp báo cáo vòng đời |
| 2 | Mem B | `rollingthunder02` | Nguyễn Thế Hoàng | | Chu trình 2 (Tái hiện quyết định), điều tra sự cố T4/T6 & Phần B (Mục 0–2) |
| 3 | Mem C | `AnK17-UIT` | | | Chu trình 3 (Ngưỡng giám sát), nhật ký 6 tháng & Phần B (Mục 3–5, Monitoring Theatre) |
| 4 | Mem D | `thbao4545` (`BeBoBiBa`) | | | Capstone (Ma trận kiểm soát + Charter Ngày 11), Phần C (tùy chọn) & kiểm định nộp bài |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | `double-n-021` (Mem A) | `rollingthunder02` (Mem B) | `AnK17-UIT` (Mem C) |
| Chu trình 2 · Tái hiện quyết định | `rollingthunder02` (Mem B) | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) |
| Chu trình 3 · Ngưỡng | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) | `double-n-021` (Mem A) |
| Lab 11 | `thbao4545` (Mem D) | `double-n-021` (Mem A) | `rollingthunder02` (Mem B) |

## Quy trình làm việc theo nhánh (Git Workflow)

Làm tuần tự theo từng giai đoạn; **không** nộp dồn hoặc bỏ qua bước đọc chéo:

1. Kéo `main` mới nhất: `git checkout main; git pull origin main`.
2. Tạo nhánh riêng theo đúng tên quy ước: `git checkout -b <ten-nhanh>`.
3. Chỉ chỉnh sửa tệp thuộc giai đoạn đang làm (không sửa `du-lieu/`, `scripts/`, `labkit/`), chạy script kiểm định của giai đoạn đó.
4. Commit rõ ràng trên nhánh và đẩy lên `origin`: `git push -u origin <ten-nhanh>`.
5. Người đọc chéo kiểm duyệt PR nội bộ vào `main` của fork `double-n-021/K5-L3-Track5-DAY11-ILoveVinUni-ModelLifecycle` trước khi merge (tuyệt đối không mở PR vào `VinUni-AI20k`).

## Bảng phân công chi tiết theo từng giai đoạn (4 thành viên)

| Giai đoạn | Nhánh Git (Branch) | Trạng thái | Hạng mục & Tệp đầu ra | Phụ trách chính (`R`) | Hỗ trợ / Chạy lệnh | Đọc chéo & Kiểm duyệt | Tiêu chí hoàn thành |
|---|---|---|---|---|---|---|---|
| **Giai đoạn 1** · Chu trình 1: Cổng phê duyệt | `feat/phase1-mem-a-cycle1-approval-gates` | Đã hoàn thành (PR #6) | `ngay-11/cong-phe-duyet.csv` (`G1–G5`, tách người xây/kiểm định/duyệt) | `double-n-021` (Mem A) | `AnK17-UIT` (Mem C) | `rollingthunder02` (Mem B) | `py scripts/kiem_cong.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 2** · Chu trình 2: Tái hiện quyết định | `feat/phase2-mem-b-cycle2-reconstruct` | Đã hoàn thành (PR #7) | `ngay-11/tai-hien.csv` (`V1–V8` tái hiện hồ sơ lịch sử) | `rollingthunder02` (Mem B) | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `py scripts/kiem_tai_hien.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 3** · Chu trình 3: Ngưỡng giám sát | `feat/phase3-mem-c-cycle3-thresholds` | Đã hoàn thành (PR #1) | `ngay-11/nguong.csv` (`3` chỉ số ban đầu + dòng thứ `4` ở Lab 11) | `AnK17-UIT` (Mem C) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | `py scripts/kiem_nguong.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 4** · Lab 11 Phần A (Bước 1–3) | `feat/phase4-part-a-registry-monitoring` | Đã hoàn thành (PR #4) | Huấn luyện `v2`, `ket-qua/so-mo-hinh.json`, `theo_doi.py` & `ap_nguong.py`, `ngay-11/nhat-ky-giam-sat.csv` | `double-n-021` (Mem A), `AnK17-UIT` (Mem C) | `rollingthunder02` (Mem B) | `thbao4545` (Mem D) | Khớp `ket-qua/`; `T4` & `T6` mức `DUNG` |
| **Giai đoạn 5** · Lab 11 Phần A (Bước 4–6) & Ca thật | `feat/phase5-part-a-t6-audit-cases` | Đã hoàn thành (PR #8) | Truy vết `tai_hien.py` (`T6`, `84` ca `0.58`), giám sát `TRONG_VONG`, Mục 6 ca thật (`ngay-11/bao-cao-vong-doi.md`, `lab-11.md`) | `rollingthunder02` (Mem B), `double-n-021` (Mem A) | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `py scripts/kiem_vong_doi.py` & `py -m labkit` đạt |
| **Giai đoạn 6** · Lab 11 Phần B (Kiểm định) | `feat/phase6-part-b-hypothesis-testing` | Đã hoàn thành (PR #5) | Commit riêng Mục 0 trước khi chạy `kiem_dinh.py`; Mục 1–8 `ngay-11/lab-11-phan-b/tra-loi.md` + `ket-qua/phan-b-*.md` | `rollingthunder02` (Mem B), `AnK17-UIT` (Mem C) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | Commit Mục 0 trước kết quả; `py -m labkit --phan-b` đạt |
| **Giai đoạn 7** · Lab 11 Phần C (Thưởng, tùy chọn) | `feat/phase7-part-c-advanced-bonus` | Đã hoàn thành (PR #2) | Chạy `nang_cao.py tat-ca`, hoàn thiện `ngay-11/lab-11-phan-c/tra-loi.md` + `ket-qua/phan-c-*.md` | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `double-n-021`, `rollingthunder02` | Số 3 chữ số khớp `ket-qua/`; chữ ký `HỢP LỆ` |
| **Giai đoạn 8** · Capstone Checkpoint 3 & Nộp bài | `feat/phase8-capstone-checkpoint3` | Chờ kiểm duyệt (PR #3) | `capstone/khung-ai/ma-tran-kiem-soat.csv`, mục `Vòng đời mô hình` ở `capstone/van-hanh/charter-v0.md`, kiểm định cuối | `thbao4545` (Mem D) | `double-n-021`, `rollingthunder02`, `AnK17-UIT` | Cả 4 thành viên | `py -m labkit --capstone` đạt; nộp link fork trên LMS |

## INDIVIDUAL

Mỗi thành viên tự điền mục dưới đây ngay sau khi hoàn thành giai đoạn được phân công.

### @double-n-021 (Mem A)

- Việc đã làm: Hoàn thiện 5 cổng `G1–G5` (`ngay-11/cong-phe-duyet.csv`) ở Giai đoạn 1; huấn luyện DriverFast `2.0` (`2d8267ed`), đăng ký sổ `ket-qua/so-mo-hinh.json` (giữ nguyên lần nhảy cóc bị `TU_CHOI` rồi duyệt qua `RR_AI` → `UB_AI`) và chạy giám sát 6 tháng (`theo_doi.py`, `ap_nguong.py`) ở Giai đoạn 4.
- Điều học được: Phê duyệt chỉ có ý nghĩa khi tách rạch ròi người xây (`NHOM_PT`), kiểm định độc lập (`KD`) và phê duyệt triển khai (`UB_AI`), đồng thời mọi lần bị từ chối phải giữ nguyên trong sổ đăng ký để làm dấu vết kiểm toán.

### @rollingthunder02 (Mem B)

- Việc đã làm: Hoàn thiện `ngay-11/tai-hien.csv` (`V1–V8`) ở Giai đoạn 2; truy vết sự cố T6 (`tai_hien.py`, `84` ca lật ngưỡng `0.58`, `Q04002`/`Q04010`), thiết kế giám sát `TRONG_VONG` và đối chiếu ca thật (Knight Capital, Apple Card, Fed SR 11-7) trong `ngay-11/bao-cao-vong-doi.md` & `ngay-11/lab-11.md` ở Giai đoạn 5; rà soát Mục 0–2 Phần B ở Giai đoạn 6.
- Điều học được: Chỉ có mô hình hoặc hồ sơ hiện tại là không thể tái hiện quyết định quá khứ; bắt buộc phải lưu đồng thời phiên bản/mã băm mô hình, đầu vào lúc chấm, code tính đặc trưng, ngưỡng có hiệu lực và nhật ký thay đổi bất biến để phân biệt trôi dữ liệu với thay đổi cấu hình trái phép.

### @AnK17-UIT (Mem C)

- Việc đã làm: Rà soát và hoàn thiện ngưỡng giám sát kèm SLA 24 giờ trong `ngay-11/nguong.csv` (Giai đoạn 3), chuẩn hóa nhật ký 6 tháng `ngay-11/nhat-ky-giam-sat.csv` khớp `ap_nguong.py` (Giai đoạn 4), và chạy `kiem_dinh.py tat-ca` + rà soát Mục 3–5 (CUSUM, lực kiểm định DI, kiểm toán Monitoring Theatre) trong `ngay-11/lab-11-phan-b/tra-loi.md` (Giai đoạn 6).
- Điều học được: Phân biệt rõ trôi dữ liệu/trôi khái niệm (`T3–T4` do `TD-02`, `TD-03`) với thay đổi cấu hình không được duyệt (`T6` đổi ngưỡng `0.58`), hiểu vai trò của `ARL0` khi đọc báo động giả CUSUM ở `T2`, và thấy rõ vì sao cỡ mẫu nữ nhỏ (`n ~ 100`/tháng) khiến KTC 95% của DI rất rộng nên cần gộp cửa sổ đủ lực kiểm định (`n >= 362`).

### @thbao4545 (BeBoBiBa · Mem D)

- Việc đã làm: Chạy `nang_cao.py tat-ca`, tái lập chữ ký cấu hình vận hành `ket-qua/chu-ky-van-hanh.json` (`HỢP LỆ`), và hoàn thiện Phần C (CBPE, Split Conformal, Ký số OMS/Sigstore, Đề xuất 3 lớp cho Ủy ban) tại `ngay-11/lab-11-phan-c/tra-loi.md` (Giai đoạn 7); hoàn thiện 8 kiểm soát vòng đời `capstone/khung-ai/ma-tran-kiem-soat.csv` và tích hợp Charter Ngày 2–11 với 5 cam kết mục `Vòng đời mô hình` trong `capstone/van-hanh/charter-v0.md` (Giai đoạn 8).
- Điều học được: Ký số cấu hình chặn sửa ngầm ngưỡng như `T6` (`0.58`) trước khi chạy, nhưng không phát hiện được trôi dữ liệu nguồn như `TD-03` ở `T4`; vì vậy phải kết hợp ký số trước phát hành với tín hiệu bất định không cần nhãn (Conformal) và đối chiếu nhãn thật.
