# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung đã công bố trên website và nằm trong phạm vi dữ liệu được phép sử dụng trên CC1. |
| S2 | MAT | KHONG | Mã nguồn thuật toán là tài sản trí tuệ của CaseCo. CC1 chỉ được phép xử lý dữ liệu công khai. |
| S3 | HAN_CHE | CO_DIEU_KIEN | Không đưa phiếu gốc lên CC2. Chỉ xử lý sau khi loại bỏ thông tin định danh, đánh giá nguy cơ tái định danh, phân loại lại dữ liệu không cao hơn NOI_BO và được DPO phê duyệt. |
| S4 | NOI_BO | DUOC | Biên bản họp không chứa dữ liệu cá nhân hoặc bí mật kinh doanh và thuộc phạm vi CC2 được duyệt. |
| S5 | MAT | DUOC | CC3 được duyệt xử lý dữ liệu Mật trên hạ tầng nội bộ có phân quyền và nhật ký truy cập. |
| S6 | HAN_CHE | KHONG | Hồ sơ có ảnh căn cước và lý lịch tư pháp vượt quá lớp dữ liệu cao nhất được phép xử lý trên CC3. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được nhập dữ liệu thuộc lớp CONG_KHAI vào chatbot công cộng. Cấm nhập hoặc tải lên dữ liệu NOI_BO, MAT và HAN_CHE dưới mọi hình thức, bao gồm văn bản, mã nguồn, hình ảnh và tệp đính kèm.