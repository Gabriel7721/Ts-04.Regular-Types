## Enums

**enum** là một tính năng được TypeScript bổ sung vào JavaScript, cho phép mô tả một giá trị **chỉ có thể là một trong một tập các hằng số có tên**. Khác với phần lớn các tính năng khác của TypeScript, enum **không chỉ tồn tại ở cấp độ type**, mà còn được **biên dịch thành code JavaScript và tồn tại ở runtime**.

Chính vì vậy, enum là một tính năng **cần biết đến**, nhưng **không nên sử dụng một cách mặc định** nếu chưa thực sự chắc chắn. Việc đưa thêm cấu trúc runtime có thể ảnh hưởng đến:

- Kích thước bundle
- Hành vi runtime
- Khả năng tương thích với các công cụ hoặc môi trường khác

Để hiểu sâu hơn, có thể tham khảo tài liệu chuyên biệt về enum trong phần Enum reference. Ở giai đoạn này, điều quan trọng là nắm được **bản chất đặc biệt của enum so với các construct thuần type**.
