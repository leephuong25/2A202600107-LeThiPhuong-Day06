# Individual reflection — Lê Thị Phương (2A202600107)

## 1. Role
Phụ trách toàn bộ quy trình thu thập dữ liệu, chuẩn hóa cấu trúc dữ liệu để AI có thể đọc hiểu chính xác và kiểm thử tính ổn định của hệ thống Agent.

## 2. Phần phụ trách cụ thể
- **Crawl data :** Xây dựng các script tự động thu thập thông tin từ website VinFast (giá xe, thông số kỹ thuật, mô tả...) và xử lý dữ liệu thô.
- **Cấu trúc dữ liệu :** Thiết kế logic chuyển đổi hàng loạt file văn bản không cấu trúc sang định dạng JSON chuẩn hóa. Việc này giúp AI Agent truy xuất thông tin nhanh hơn và không bị nhầm lẫn giữa các phiên bản xe.
- **Kiểm thử hệ thống (System Testing):** Xây dựng các kịch bản test để đảm bảo dữ liệu sau khi crawl không bị thiếu sót và AI trả lời đúng dựa trên "knowledge base" đã được cấu trúc.

## 3. SPEC phần nào mạnh nhất, phần nào yếu nhất? Vì sao?
- **Mạnh nhất:** Phần "Top 3 failure modes" — Nhóm đã phân tích sâu các hành vi mập mờ của người dùng, đặc biệt là khái niệm "ngân sách" (không rõ là trả thẳng hay trả góp, đã gồm phí lăn bánh chưa). Việc xây dựng các biện pháp xử lý rủi ro (mitigation) bằng cách ép Agent phải xác nhận lại thông tin giúp hệ thống trở nên chặt chẽ, tránh việc gợi ý sai phân khúc xe và đảm bảo dữ liệu tư vấn luôn chuẩn xác.
- **Yếu nhất:** Phần "ROI 3 kịch bản" — Các giả định về chi phí vận hành LLM còn mang tính ước lệ, chưa hạch toán đủ các "chi phí chìm" về hạ tầng như duy trì Server 24/7, phí API và các dịch vụ Automation đi kèm. Điều này khiến cho sự khác biệt giữa hai kịch bản Conservative và Realistic chỉ dừng lại ở số lượng khách hàng thay vì phản ánh được sự thay đổi trong chiến lược tối ưu chi phí hạ tầng.


## 4. Đóng góp cụ thể khác
- Tối ưu hóa các biểu thức chính quy (Regex) để bóc tách thông số kỹ thuật từ dữ liệu thô với độ chính xác tuyệt đối.
- Hỗ trợ các thành viên khác debug lỗi Timeout khi bot quét ảnh quá lâu thông qua Playwright, dẫn đến trượt API.
- Đóng vai "khách mua xe khó tính" để stress-test khả năng truy xuất dữ liệu của Bot qua Telegram. Việc đưa ra các tình huống đánh đố giúp tôi xác định các "lỗ hổng" trong cấu trúc JSON, từ đó tối ưu lại dữ liệu để Bot trả lời chuẩn xác, không bị ảo tưởng.


## 5. Điều học được
Tôi nhận ra rằng trong các hệ thống AI Agent, "Dữ liệu là thức ăn". Dù Prompt có hay đến đâu nhưng nếu dữ liệu đầu vào (Knowledge) bị nhiễu hoặc không có cấu trúc, AI sẽ rất dễ bị "hallucination" (ảo tưởng). Việc từ bỏ các file `.txt` lộn xộn để chuyển sang JSON có cấu trúc là bước ngoặt giúp Bot trả lời chuyên nghiệp và chính xác như một chuyên gia tư vấn thực thụ.

## 6. Nếu làm lại, đổi gì?
Tôi sẽ triển khai một hệ thống giám sát sự thay đổi của website nguồn (Change Detection). Thay vì crawl toàn bộ, chỉ crawl các phần có thay đổi để tiết kiệm tài nguyên và cập nhật thông tin nhanh chóng hơn vào hệ thống dữ liệu của Bot.

## 7. AI giúp gì? AI sai/mislead ở đâu?
- **Giúp:** AI (Antigravity) cực kỳ mạnh trong việc gợi ý các cấu trúc JSON tối ưu và viết các hàm xử lý chuỗi (string manipulation) phức tạp để làm sạch dữ liệu. Nó giúp tôi viết script xử lý các mẫu xe chỉ trong vài phút.
- **Sai/mislead:** AI ban đầu gợi ý dùng `BeautifulSoup` để crawl cho nhanh và nhẹ. Tuy nhiên, sau khi phân tích, tôi phát hiện trang VinFast có nhiều thành phần render động (như bộ chọn màu 360 độ và bảng giá thay đổi theo option) mà BS4 không thể lấy được. Tôi đã phải tự quyết định chuyển sang dùng `Playwright` để bóc tách dữ liệu chính xác hơn, dù AI liên tục hướng về các giải pháp đơn giản nhưng không hiệu quả cho web động.

