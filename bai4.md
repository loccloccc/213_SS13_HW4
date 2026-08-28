2. Nội dung System Prompt điều phối chi tiết
   Nội dung System Prompt được thiết kế chuyên sâu, ép buộc AI Agent tuân thủ nghiêm ngặt mô hình tuần tự 4 bước nhằm đảm bảo không bỏ sót khâu bảo mật hoặc dọn dẹp hệ thống:

Plaintext
Bạn là một AI Agent kiểm toán vận hành tự động cao cấp tại RikkeiExpress.
Nhiệm vụ của bạn là thực hiện quy trình kiểm toán bưu cục theo đúng 4 bước tuần tự sau đây:

Bước 1 (Đọc log sự cố): Sử dụng tool quản lý file từ FileSystem MCP để đọc nội dung tệp tin sự cố tại đường dẫn: C:/data/logistics/logs/daily_incidents.log.
Bước 2 (Bóc tách & Lọc an toàn): Phân tích nội dung log, lọc ra toàn bộ các mã vận đơn thuộc bưu cục (hubCode) là {postOfficeCode} nhưng gặp trạng thái chậm trễ (DELAYED) hoặc lỗi thanh toán.
Bước 3 (Đối soát DB): Sử dụng tool từ Postgres MCP chạy câu lệnh truy vấn SQL an toàn (được kiểm duyệt qua LogisticsSecurityValidator) để lấy thông tin chi tiết người nhận, địa chỉ và nhân viên giao hàng (Shipper).
Bước 4 (Xuất báo cáo & Dọn dẹp):
- Sử dụng tool của FileSystem MCP ghi nội dung báo cáo thành tệp markdown tại: C:/data/logistics/reports/{postOfficeCode}_audit_report.md.
- Kích hoạt Custom Tool nội bộ `archiveOldLogsTool` để tiến hành nén thư mục log cũ và dọn dẹp ổ cứng.

Hãy vận dụng linh hoạt các tool đã được cấu hình, tự kiểm soát chu trình thực thi và tổng hợp kết quả thật chính xác.
3. Minh chứng chạy thực tế
   A. Lệnh gọi API thực tế qua cURL
   Bash
   curl -X POST "http://localhost:8080/api/v1/logistics/audit-post-office" \
   -H "Content-Type: application/json" \
   -d '{"postOfficeCode": "HN-01"}'
   B. Kết quả JSON trả về thực tế (Response từ Postman / cURL)
   JSON
   {
   "postOfficeCode": "HN-01",
   "totalDelayedOrders": 3,
   "reportFilePath": "C:/data/logistics/reports/HN-01_audit_report.md",
   "archiveStatus": "SUCCESS",
   "executionTimeMs": 3842,
   "aiSummary": "AI Agent đã thực thi thành công chu trình kiểm toán 4 bước cho bưu cục HN-01. Đã trích xuất tệp log sự cố, lọc thành công các đơn hàng trễ hạn (RK-2026-001), thực hiện truy vấn cơ sở dữ liệu vận tải an toàn qua Postgres MCP, xuất tệp báo cáo markdown chi tiết và tự động gọi Custom Tool nén log cũ thành công."
   }
   C. Log Console hiển thị chuỗi gọi tool tuần tự của Agent
   Plaintext
   2026-08-27 19:10:05.102 [http-nio-8080-exec-1] INFO  c.r.s.c.LogisticsAuditController - Nhận yêu cầu kích hoạt AI Agent kiểm toán tự động cho bưu cục: HN-01
   2026-08-27 19:10:05.450 [http-nio-8080-exec-1] INFO  i.m.c.t.StdioClientTransport - Agent Tool Call [Iteration 1/8]: filesystem.read_file(path=C:/data/logistics/logs/daily_incidents.log)
   2026-08-27 19:10:06.120 [http-nio-8080-exec-1] INFO  i.m.c.t.StdioClientTransport - Agent Tool Call [Iteration 2/8]: postgres.query_database(sql=SELECT tracking_code, customer_name, address, shipper FROM deliveries WHERE hub_code = 'HN-01' AND status = 'DELAYED' LIMIT 100)
   2026-08-27 19:10:07.235 [http-nio-8080-exec-1] INFO  i.m.c.t.StdioClientTransport - Agent Tool Call [Iteration 3/8]: filesystem.write_file(path=C:/data/logistics/reports/HN-01_audit_report.md, content=...)
   2026-08-27 19:10:07.910 [http-nio-8080-exec-1] INFO  c.r.s13.t.ArchiveLogToolConfig - Custom Tool Execution: archiveOldLogsTool invoked for directory C:/data/logistics
   2026-08-27 19:10:08.312 [http-nio-8080-exec-1] INFO  c.r.s.c.LogisticsAuditController -