# Phân tích: Vì sao không dùng System.out.println() trên Production

- Không có cấp độ log (INFO, WARN, ERROR, DEBUG):
    - System.out.println() chỉ in text đơn thuần nên không thể phân loại mức độ quan trọng của thông tin.
    - Khó lọc và tìm kiếm lỗi khi hệ thống có lượng log lớn.

- Khó quản lý và lưu trữ log:
    - Output thường chỉ xuất hiện trên console.
    - Khi server restart hoặc container bị thay thế, thông tin có thể bị mất nếu không được thu thập bởi hệ thống logging chuyên dụng.

- Không ghi nhận đầy đủ Exception:
    - e.printStackTrace() chỉ in stack trace ra console.
    - Không tích hợp với các hệ thống giám sát/log aggregation (ELK, Splunk, Grafana Loki, CloudWatch,...), gây khó khăn cho việc truy vết và phân tích lỗi trên Production.