## Less Common Primitives

Ngoài các primitive quen thuộc như `string`, `number`, `boolean`, JavaScript còn có một số primitive ít gặp hơn, nhưng vẫn được TypeScript biểu diễn đầy đủ trong type system. Phần này chỉ giới thiệu khái quát, không đi sâu vào chi tiết.

---

## bigint

Từ chuẩn ES2020, JavaScript hỗ trợ một primitive mới dùng để biểu diễn **số nguyên rất lớn**, vượt quá giới hạn an toàn của `number`. Primitive này có tên là **BigInt**.

```ts
// Tạo bigint bằng hàm BigInt
const oneHundred: bigint = BigInt(100);

// Tạo bigint bằng cú pháp literal
const anotherHundred: bigint = 100n;
```

BigInt cho phép biểu diễn các số nguyên với độ chính xác tùy ý, nhưng cũng đi kèm những ràng buộc riêng, chẳng hạn không thể trộn lẫn trực tiếp với `number` trong các phép toán.

Thông tin chi tiết hơn có thể xem trong TypeScript 3.2 release notes.

---

## symbol

JavaScript cũng cung cấp một primitive dùng để tạo ra **tham chiếu duy nhất toàn cục**, thông qua hàm `Symbol()`.

```ts
const firstName = Symbol("name");
const secondName = Symbol("name");

if (firstName === secondName) {
  // Can't ever happen
}
```

Mặc dù hai symbol được tạo với cùng mô tả `"name"`, chúng **luôn khác nhau**. TypeScript nhận biết điều này ở cấp độ type và cảnh báo rằng phép so sánh trên **không bao giờ có thể đúng**, vì type của hai giá trị không có sự chồng lấn.

Symbol thường được dùng để:

- Tránh xung đột key trong object
- Định nghĩa property ẩn hoặc property mang tính nội bộ

Chi tiết đầy đủ có thể tham khảo trong Symbols reference page.
