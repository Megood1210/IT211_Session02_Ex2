Sự khác biệt cơ bản giữa HTTP POST và HTTP PUT về mục đích và tính chất 'idempotent':
| Tiêu chí              | POST                         | PUT                              |
| --------------------- | ---------------------------- | -------------------------------- |
| Mục đích              | Tạo tài nguyên mới           | Cập nhật tài nguyên đã tồn tại   |
| URL                   | Thường gửi vào collection    | Thường gửi vào tài nguyên cụ thể |
| Ví dụ                 | /api/customers               | /api/customers/1                 |
| Idempotent            | Không                        | Có                               |
| Gửi lặp lại nhiều lần | Có thể tạo nhiều dữ liệu mới | Kết quả vẫn như nhau             |

Việc sử dụng POST cho cả tạo mới và cập nhật trong trường hợp được cung cấp ở trên lại dễ dẫn đến lỗi dữ liệu 
trùng lặp vì API dùng POST cho cả tạo mới và cập nhật, đồng thời khi không tìm thấy ID thì lại tự động thêm 
mới dữ liệu.