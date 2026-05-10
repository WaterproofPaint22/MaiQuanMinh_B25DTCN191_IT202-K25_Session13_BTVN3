1. Phân tích & Giải pháp
Cấu trúc bảng Price_Changes_Log: Cần các cột log_id (Khóa chính), medicine_id (Mã thuốc), old_price (Giá cũ), new_price (Giá mới), status_change (Trạng thái Tăng/Giảm), price_diff (Mức chênh lệch), và created_at (Thời gian ghi nhận).

Thời điểm kích hoạt: Bắt buộc phải là BEFORE UPDATE trên bảng Medicines. Lý do: Hệ thống cần can thiệp trước khi ghi dữ liệu để có thể chủ động chặn đứng (hủy giao dịch) nếu phát hiện giá mới <= 0.

Luồng logic xử lý:

Đầu tiên, dùng IF NEW.price <= 0 để bẫy lỗi và chặn giao dịch bằng lệnh SIGNAL.

Kế tiếp, dùng IF NEW.price != OLD.price để lọc bỏ các thao tác chỉ cập nhật tồn kho hoặc tên thuốc (tránh sinh log rác).

Bên trong luồng giá có thay đổi, rẽ nhánh IF NEW.price > OLD.price để lưu log 'TĂNG GIÁ' và ngược lại lưu 'GIẢM GIÁ'.