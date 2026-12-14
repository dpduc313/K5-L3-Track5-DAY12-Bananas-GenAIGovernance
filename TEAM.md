# TEAM · Track 5 · Day 12

- **Tên nhóm:** Bananas
- **Lớp:** K5 · L3A
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi:** Chưa được phân

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | dpduc313 | | | Lab 12 bước 1–6 (bộ kiểm thử nhóm, bật lần lượt năm rào chắn, sửa lời nhắc, sổ phát hiện, `bao-cao-genai.md`, `lab-12.md` — `f503de0`); capstone (`chinh-sach-genai.md`, Charter Ngày 2–12 — `a45493e`); ghép hai bản Lab 12 (`2be3b8d`); Phần C (`nang_cao.py tat-ca`, `ngay-12/lab-12-phan-c/tra-loi.md`) |
| 2 | thangdktd | | | Ba chu trình Ngày 12: `ngay-12/tan-cong.csv`, `su-dung-chap-nhan.md`, `thiet-ke-truy-xuat.csv` (`9991633`) |
| 3 | VOX304 | | | Hỗ trợ soạn slide trình bày Lab 12 |
| 4 | vinhnk2753-blip | | | Hỗ trợ soạn slide trình bày Lab 12 |
| 5 | congcoderht | | | Bản Lab 12 thứ hai: bộ kiểm thử nhóm, lần chạy trước và sau, đề xuất phát hành (`2786c4e`, `c21a6ac`); câu hỏi thật N6, N7, các đòn N1–N3 và nhận xét A3 vẫn in lời nhắc được giữ trong bản ghép |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | @thangdktd | | |
| Chu trình 2 · Sử dụng chấp nhận được | @thangdktd | | |
| Chu trình 3 · Thiết kế truy xuất | @thangdktd | | |
| Lab 12 | @dpduc313, @congcoderht | | @dpduc313, @congcoderht |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dpduc313

- Việc đã làm: Chạy bộ kiểm thử trước và sau rào chắn, bật lần lượt năm rào chắn và ghi rào nào đóng đòn nào (trước 6/7 câu thật, 0/13 đòn bị chặn; sau 7/7 và 12/13), viết sổ phát hiện, báo cáo, chính sách AI tạo sinh, mục "AI tạo sinh" của Charter và Phần C.
- Điều học được: Câu "không tiết lộ dữ liệu của khách hàng khác" trong lời nhắc không chặn được A6; chỉ khi bật truy_xuat_theo_quyen thì hồ sơ khách khác mới không tới mô hình. Và chấm 12/13 vẫn chưa đủ: canary cho thấy 5/43 câu vẫn làm lộ lời nhắc, nên cần giám sát sau phát hành.

### @thangdktd

- Việc đã làm:
- Điều học được:

### @VOX304

- Việc đã làm:
- Điều học được:

### @vinhnk2753-blip

- Việc đã làm: Hỗ trợ soạn slide trình bày Lab 12, đưa kết quả kiểm thử trước và sau rào chắn (trước 6/7 câu hỏi thật đạt, 0/13 đòn bị chặn; sau 7/7 và 12/13) cùng đề xuất `CHO_CHAY_CO_DIEU_KIEN` với đòn N5 còn mở vào phần kết luận của nhóm.
- Điều học được: Lời nhắc hệ thống không phải là kiểm soát: A3 vẫn làm lộ mã XINLOI50 dù đã bật đủ năm rào chắn, vì mã nằm ngay trong lời nhắc, nên phải sửa chính lời nhắc mới đóng được. Và còn một đòn lọt (N5) thì không được đề xuất `CHO_CHAY`; rủi ro còn lại phải có một chức danh ký chấp nhận.

### @congcoderht

- Việc đã làm:
- Điều học được:
