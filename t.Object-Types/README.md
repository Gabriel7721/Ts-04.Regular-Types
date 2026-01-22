## Object Types

Ngoài các primitive type, loại type phổ biến nhất mà ta sẽ gặp là **object type**. Object type dùng để mô tả mọi giá trị JavaScript có **property**, mà thực tế thì gần như tất cả các giá trị trong JavaScript đều thuộc nhóm này.
Để định nghĩa một object type, ta liệt kê các property cùng với type tương ứng của chúng.

Ví dụ, một function nhận vào một object dạng tọa độ điểm:

```ts
// The parameter's type annotation is an object type
function printCoord(pt: { x: number; y: number }) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}

printCoord({ x: 3, y: 7 });
```

Ở đây, parameter được annotation bằng một object type có hai property:

- `x`: type `number`
- `y`: type `number`

Ta có thể dùng dấu `,` hoặc `;` để phân tách các property, và dấu phân tách cuối cùng là **tùy chọn** trong cả hai cách.

Phần type của mỗi property cũng là **tùy chọn**. Nếu không chỉ định type, TypeScript sẽ mặc định coi property đó có type `any`.

---

## Optional Properties

Object type cũng cho phép khai báo một số (hoặc tất cả) property là **optional**. Để làm điều này, ta thêm dấu `?` sau tên property:

```ts
function printName(obj: { first: string; last?: string }) {
  // ...
}

// Both OK
printName({ first: "Bob" });
printName({ first: "Alice", last: "Alisson" });
```

Trong JavaScript, khi truy cập một property không tồn tại, chương trình **không ném lỗi runtime**, mà chỉ trả về giá trị `undefined`. Vì vậy, khi đọc một optional property, ta bắt buộc phải xử lý khả năng giá trị đó là `undefined` trước khi sử dụng.

Ví dụ không an toàn:

```ts
function printName(obj: { first: string; last?: string }) {
  // Error - might crash if 'obj.last' wasn't provided!
  console.log(obj.last.toUpperCase());
}
```

TypeScript báo lỗi:

```
'obj.last' is possibly 'undefined'.
```

Cách xử lý an toàn bằng kiểm tra tường minh:

```ts
function printName(obj: { first: string; last?: string }) {
  if (obj.last !== undefined) {
    // OK
    console.log(obj.last.toUpperCase());
  }
}
```

Hoặc một cách an toàn và ngắn gọn hơn, sử dụng cú pháp hiện đại của JavaScript:

```ts
function printName(obj: { first: string; last?: string }) {
  console.log(obj.last?.toUpperCase());
}
```

Cú pháp optional chaining (`?.`) đảm bảo rằng method chỉ được gọi khi `obj.last` khác `undefined`, từ đó tránh lỗi runtime và phù hợp với hệ thống type của TypeScript.
