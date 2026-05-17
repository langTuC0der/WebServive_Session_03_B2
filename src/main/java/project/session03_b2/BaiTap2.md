1. Liệt kê các thành phần trong HTTP Request 
- method: Post
- URL: /api/sanpham 
- Phiên bản HTTP: HTTP/1.1
- Header:
    + Host: example.com (Tên miền của server mà client gửi yêu cầu đến)
    + Content-Type: application/json (Thông báo cho server biết dữ liệu gửi trong phần Body được định dạng dưới dạng JSON.)
    + Authorization: Bearer abc123 (Chuỗi mã xác thực (Token) để chứng minh quyền truy cập của client vào API này.)
    + Content-Length: 48 (Kích thước của phần dữ liệu trong Body (tính bằng byte).)
- Body: Dữ liệu thực tế chứa thông tin sản phẩm muốn tạo.
    {
        "ten": "Laptop",
        "gia": 15000000,
        "tonkho": 10
    }
2. Liệt kê các thành phần trong HTTP Response
- Status Line: HTTP/1.1 201 Created (Phiên bản HTTP, mã trạng thái và mô tả trạng thái)
 Mã trạng thái **201 Created** cho biết yêu cầu đã được thực hiện thành công và một tài nguyên mới đã được tạo ra trên server.
- Header:
    + date: Wed, 26 Jun 2024 10:00:00 GMT (Thời gian trả về phản hồi)
    + Content-Type: application/json (Thông báo cho client biết dữ liệu trả về trong phần Body được định dạng dưới dạng JSON.)
    + Location: Đường dẫn (URL) trỏ đến tài nguyên mới vừa được tạo ra trên server (/api/sanpham/101).
- Body: Dữ liệu thực tế chứa thông tin về sản phẩm vừa được tạo.
    {
        "id": 101,
        "ten": "Laptop",
        "gia": 15000000,
        "tonkho": 10
    }
3. Phản hồi khi sản phẩm không tồn tại (GET /api/sanpham/999)
- Mã trạng thái được trả về: 404 Not Found
- Giải thích: Mã 404 thuộc nhóm 4xx (Lỗi phía Client - Client Error). Nó được dùng để phản hồi khi server không thể tìm thấy tài nguyên được yêu cầu dựa trên đường dẫn (URL) mà client gửi lên (trong trường hợp này là ID sản phẩm 999 không tồn tại trong cơ sở dữ liệu).
4. Khi server gặp lỗi xử lý không xác định, mã trạng thái nào thuộc nhóm 5xx sẽ được dùng?
- Mã trạng thái được trả về: 500 Internal Server Error
- Giải thích: Mã 500 thuộc nhóm 5xx (Lỗi phía Server - Server Error).
  Nó được server sử dụng khi gặp phải một lỗi nội bộ hoặc một sự cố bất ngờ trong mã nguồn xử lý mà không thể đưa ra một mã lỗi cụ thể nào khác phù hợp hơn để trả về cho client.