## Các primitive type

### string, number, boolean

JavaScript có ba primitive được sử dụng cực kỳ phổ biến:

- **string**
- **number**
- **boolean**

Mỗi primitive này đều có **kiểu tương ứng trong TypeScript**. Đúng như mong đợi, các tên kiểu này **trùng với kết quả trả về của toán tử `typeof` trong JavaScript** khi áp dụng lên các giá trị cùng loại.

- **string** đại diện cho các giá trị chuỗi, ví dụ `"Hello, world"`
- **number** đại diện cho các giá trị số, ví dụ `42`
  JavaScript **không có giá trị runtime riêng cho số nguyên**, vì vậy **không tồn tại khái niệm `int` hay `float`** như trong nhiều ngôn ngữ khác. Tất cả các giá trị số đều được biểu diễn bằng **number**
- **boolean** đại diện cho hai giá trị logic `true` và `false`

---

### Lưu ý quan trọng về tên kiểu

Các tên kiểu **String**, **Number**, và **Boolean** (viết hoa chữ cái đầu) **là hợp lệ về mặt cú pháp**, nhưng chúng **tham chiếu đến các built-in type đặc biệt** và **rất hiếm khi xuất hiện trong mã thực tế**.

Trong hầu hết mọi trường hợp, **luôn luôn sử dụng**:

- `string`
- `number`
- `boolean`

để khai báo kiểu dữ liệu.
