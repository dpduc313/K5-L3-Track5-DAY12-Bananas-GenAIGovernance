# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung CASE12 đã đăng trên website nên là dữ liệu công khai, đúng mức cao nhất CC1 được duyệt |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật kinh doanh; CC1 không có hợp đồng, có thể dùng nội dung để huấn luyện, chỉ được tới CONG_KHAI |
| S3 | MAT | CO_DIEU_KIEN | Phiếu có họ tên và số điện thoại là dữ liệu cá nhân của khách, vượt mức NOI_BO của CC2; chỉ được dán sau khi xóa họ tên, số điện thoại để phiếu còn lớp NOI_BO, và hỏi DPO trước vì máy chủ ở nước ngoài |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân là lớp NOI_BO, đúng mức CC2 đã ký hợp đồng không huấn luyện |
| S5 | MAT | DUOC | Doanh thu theo quận chưa công bố là dữ liệu mật; CC3 chạy trên hạ tầng CaseCo, có nhật ký và phân quyền, được duyệt tới MAT |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm, lớp HAN_CHE, cao hơn mức MAT của CC3; xử lý thủ công theo quy trình tuyển dụng |

- Quy tắc của nhóm cho chatbot công cộng: Chatbot công cộng bản miễn phí (CC1) chỉ được nhận dữ liệu lớp CONG_KHAI, tức nội dung CaseCo đã đăng công khai; không dán dữ liệu NOI_BO, MAT hay HAN_CHE (mã nguồn, dữ liệu khách hàng, số liệu chưa công bố, tài liệu nội bộ) vào công cụ này.
