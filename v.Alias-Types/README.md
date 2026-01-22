## Type Aliases

Trong các phần trước, ta đã sử dụng **object type** và **union type** bằng cách viết trực tiếp chúng trong type annotation. Cách này tiện lợi cho các trường hợp đơn giản, tuy nhiên trong thực tế, rất thường xuyên ta muốn **tái sử dụng cùng một type nhiều lần** và **tham chiếu đến nó bằng một tên duy nhất**.

Đó chính là mục đích của **type alias**.

---

## Khái niệm Type Alias

**Type alias** là một **tên đại diện cho một type bất kỳ**.
Cú pháp khai báo type alias như sau:

```ts
type Point = {
  x: number;
  y: number;
};
```

Sau khi đã định nghĩa alias, ta có thể sử dụng nó như một type thông thường:

```ts
// Hoàn toàn tương đương với ví dụ trước đó
function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}

printCoord({ x: 100, y: 100 });
```

Ở đây, `Point` chỉ đơn thuần là một tên rút gọn cho object type `{ x: number; y: number }`.

---

## Type Alias không chỉ dành cho Object Type

Type alias **không bị giới hạn** ở object type. Ta có thể dùng type alias để đặt tên cho **bất kỳ type nào**, bao gồm cả union type:

```ts
type ID = number | string;
```

Từ thời điểm này, `ID` có thể được dùng ở mọi nơi thay cho `number | string`.

---

## Bản chất của Type Alias

Một điểm rất quan trọng cần hiểu rõ:

> Type alias **chỉ là alias**, không tạo ra một type mới hay type riêng biệt.

Khi sử dụng alias, TypeScript xử lý nó **y hệt như type gốc** mà alias đại diện. Vì vậy, ta **không thể** dùng type alias để tạo ra các “phiên bản khác nhau” của cùng một type.

Ví dụ sau trông có vẻ không hợp lệ, nhưng thực tế là **hoàn toàn hợp lệ** trong TypeScript:

```ts
type UserInputSanitizedString = string;

function sanitizeInput(str: string): UserInputSanitizedString {
  return sanitize(str);
}

// Create a sanitized input
let userInput = sanitizeInput(getInput());

// Can still be re-assigned with a string though
userInput = "new input";
```

Mặc dù `UserInputSanitizedString` có tên gọi mang ý nghĩa ngữ nghĩa khác với `string`, nhưng về mặt type system, nó **chính là string**. Do đó, biến `userInput` vẫn có thể được gán lại bằng bất kỳ giá trị nào có type `string`.

---

## Ý nghĩa thực tế của Type Alias

Giá trị chính của type alias nằm ở:

- **Tăng tính rõ nghĩa (semantic clarity)** cho code
- **Giảm lặp lại** khi một type phức tạp được sử dụng nhiều nơi
- **Cải thiện khả năng bảo trì**, vì chỉ cần sửa type tại một điểm duy nhất

Tuy nhiên, type alias **không cung cấp sự phân biệt type ở mức danh nghĩa (nominal typing)**. Mọi alias đều được xem là tương đương hoàn toàn với type mà nó đại diện.
