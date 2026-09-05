Welcome to the QueryWeaver wiki!
QueryWeaver – Tool mã nguồn mở chuyển câu hỏi tự nhiên thành SQL bằng Graph AI

Một dự án thú vị từ FalkorDB là QueryWeaver – công cụ Text-to-SQL mã nguồn mở cho phép hỏi database bằng ngôn ngữ tự nhiên, sau đó tự động sinh SQL và trả về kết quả. Thay vì chỉ đưa schema vào prompt như nhiều hệ thống LLM khác, QueryWeaver tạo semantic layer dạng graph để hiểu quan hệ giữa các bảng, giúp sinh SQL chính xác hơn với các schema phức tạp.

Tính năng nổi bật
• Chuyển natural language → SQL query cho database như PostgreSQL hoặc MySQL.
• Sử dụng graph-powered schema understanding để hiểu quan hệ giữa bảng, khóa ngoại và business logic.
• Trả về SQL + kết quả query, có thể tích hợp vào dashboard hoặc workflow phân tích dữ liệu.
• Có REST API và hỗ trợ Model Context Protocol (MCP) để kết nối với agent hoặc IDE.
• Hỗ trợ chạy local qua Docker, dễ self-host và tích hợp vào hệ thống nội bộ.
• Tương thích OpenAI hoặc Azure OpenAI cho LLM backend.

Ý kiến cộng đồng
• Dev đánh giá cách dùng graph semantic layer giúp LLM hiểu schema tốt hơn so với chỉ đưa bảng và cột vào prompt.
• Một số thử nghiệm cho thấy hệ thống xử lý database nhiều bảng và quan hệ phức tạp khá tốt.
• Workflow MCP cho phép query database trực tiếp từ IDE hoặc agent khá tiện cho dev.
• Được xem là hướng tiếp cận mới cho AI data analyst / AI BI tools trong hệ sinh thái LLM.

Ứng dụng thực tế
• Cho phép non-technical users hỏi database bằng tiếng Anh thay vì viết SQL.
• Xây dựng AI data analyst hoặc AI BI assistant cho doanh nghiệp.
• Tích hợp vào AI agents cần truy vấn database.
• Tạo backend cho chat-with-database apps.
• Phù hợp cho hệ thống RAG + database analytics.

QueryWeaver cũng phản ánh một xu hướng mới trong AI data stack: thay vì để LLM đọc schema trực tiếp, nhiều hệ thống đang xây dựng semantic layer dạng graph để giúp LLM hiểu cấu trúc dữ liệu tốt hơn, từ đó sinh SQL chính xác hơn trong các database lớn.