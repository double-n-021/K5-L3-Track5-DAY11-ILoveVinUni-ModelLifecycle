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
| **Giai đoạn 3** · Chu trình 3: Ngưỡng giám sát | `feat/phase3-mem-c-cycle3-thresholds` | Chờ kiểm duyệt (PR #1) | `ngay-11/nguong.csv` (`3` chỉ số ban đầu + dòng thứ `4` ở Lab 11) | `AnK17-UIT` (Mem C) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | `py scripts/kiem_nguong.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 4** · Lab 11 Phần A (Bước 1–3) | `feat/phase4-part-a-registry-monitoring` | Chờ giai đoạn trước | Huấn luyện `v2`, `ket-qua/so-mo-hinh.json`, `theo_doi.py` & `ap_nguong.py`, `ngay-11/nhat-ky-giam-sat.csv` | `double-n-021` (Mem A), `AnK17-UIT` (Mem C) | `rollingthunder02` (Mem B) | `thbao4545` (Mem D) | Khớp `ket-qua/`; `T4` & `T6` mức `DUNG` |
| **Giai đoạn 5** · Lab 11 Phần A (Bước 4–6) & Ca thật | `feat/phase5-part-a-t6-audit-cases` | Chờ giai đoạn trước | Truy vết `tai_hien.py` (`T6`, `84` ca `0.58`), giám sát `TRONG_VONG`, Mục 6 ca thật (`ngay-11/bao-cao-vong-doi.md`, `lab-11.md`) | `rollingthunder02` (Mem B), `double-n-021` (Mem A) | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `py scripts/kiem_vong_doi.py` & `py -m labkit` đạt |
| **Giai đoạn 6** · Lab 11 Phần B (Kiểm định) | `feat/phase6-part-b-hypothesis-testing` | Chờ giai đoạn trước | Commit riêng Mục 0 trước khi chạy `kiem_dinh.py`; Mục 1–8 `ngay-11/lab-11-phan-b/tra-loi.md` + `ket-qua/phan-b-*.md` | `rollingthunder02` (Mem B), `AnK17-UIT` (Mem C) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | Commit Mục 0 trước kết quả; `py -m labkit --phan-b` đạt |
| **Giai đoạn 7** · Lab 11 Phần C (Thưởng, tùy chọn) | `feat/phase7-part-c-advanced-bonus` | Chờ giai đoạn trước | Chạy `nang_cao.py tat-ca`, hoàn thiện `ngay-11/lab-11-phan-c/tra-loi.md` + `ket-qua/phan-c-*.md` | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `double-n-021`, `rollingthunder02` | Số 3 chữ số khớp `ket-qua/`; chữ ký `HỢP LỆ` |
| **Giai đoạn 8** · Capstone Checkpoint 3 & Nộp bài | `feat/phase8-capstone-checkpoint3` | Chờ giai đoạn trước | `capstone/khung-ai/ma-tran-kiem-soat.csv`, mục `Vòng đời mô hình` ở `capstone/van-hanh/charter-v0.md`, kiểm định cuối | `thbao4545` (Mem D) | `double-n-021`, `rollingthunder02`, `AnK17-UIT` | Cả 4 thành viên | `py -m labkit --capstone` đạt; nộp link fork trên LMS |

## INDIVIDUAL

Mỗi thành viên tự điền mục dưới đây ngay sau khi hoàn thành giai đoạn được phân công.

### @double-n-021 (Mem A)

- Việc đã làm: Khởi tạo phân công tuần tự tại `TEAM.md` và hoàn thiện 5 cổng phê duyệt `G1–G5` trong `ngay-11/cong-phe-duyet.csv` trên nhánh `feat/phase1-mem-a-cycle1-approval-gates` (Chu trình 1).
- Điều học được: Phê duyệt chỉ có ý nghĩa khi tách rạch ròi người xây (`NHOM_PT`), người kiểm định độc lập (`KD` ở `G3`), người phê duyệt triển khai gắn ngưỡng giám sát (`UB_AI` + `EV-GS` ở `G4`) và có rà soát định kỳ (`G5`).

### @rollingthunder02 (Mem B)

- Việc đã làm: Hoàn thiện `ngay-11/tai-hien.csv` (`V1–V8`) trên nhánh `feat/phase2-mem-b-cycle2-reconstruct` để xác định bộ bằng chứng cần thiết tái hiện quyết định lịch sử trong tình huống khiếu nại sau 8 tháng và kiểm định đạt `0` lỗi với `scripts/kiem_tai_hien.py`.
- Điều học được: Chỉ có mô hình hoặc hồ sơ hiện tại là không thể tái hiện quyết định quá khứ; bắt buộc phải lưu đồng thời phiên bản/mã băm mô hình, đầu vào lúc chấm, code tính đặc trưng, ngưỡng có hiệu lực và bản ghi người ra quyết định cuối.

### @AnK17-UIT (Mem C)

- Việc đã làm: Rà soát và hoàn thiện bộ 4 ngưỡng giám sát (`PSI_DAU_VAO`, `TY_LE_KHOP`, `DI_GIOI_TINH`, `LECH_TY_LE_DUYET`) cùng người có quyền dừng (`CHU_HT`, `RR_AI`, `UB_AI`) và SLA hành động `24 giờ` trong `ngay-11/nguong.csv` trên nhánh `feat/phase3-mem-c-cycle3-thresholds` (kiểm định `scripts/kiem_nguong.py --du` đạt `0` lỗi).
- Điều học được: Một ngưỡng giám sát chỉ có hiệu lực vận hành khi gắn chặt ba yếu tố: giá trị đo đúng chiều, chức danh nghiệp vụ/tuyến 2 có thẩm quyền dừng mô hình, và hành động điều tra nguyên nhân gốc rõ ràng trong thời hạn cụ thể.

### @thbao4545 (BeBoBiBa · Mem D)

- Việc đã làm: (Chờ cập nhật khi hoàn thành Giai đoạn 7–8)
- Điều học được: (Chờ cập nhật khi hoàn thành Giai đoạn 7–8)
