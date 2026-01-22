## Functions

Functions là phương tiện chính để truyền dữ liệu trong JavaScript. TypeScript cho phép chúng ta chỉ định type cho cả **input** và **output** của function, qua đó đưa kiểm tra type vào ngay từ thời điểm biên dịch.

---

## Parameter Type Annotations

Khi khai báo một function, ta có thể thêm **type annotation** sau mỗi parameter để chỉ rõ function đó chấp nhận parameter thuộc type nào. Type annotation của parameter được đặt **sau tên parameter**:

```ts
// Parameter type annotation
function greet(name: string) {
  console.log("Hello, " + name.toUpperCase() + "!!");
}
```

Khi một parameter đã có type annotation, các argument truyền vào function sẽ được kiểm tra:

```ts
// Would be a runtime error if executed!
greet(42);
```

Lỗi biên dịch:

```
Argument of type 'number' is not assignable to parameter of type 'string'.
```

Ngay cả khi không khai báo type annotation cho parameter, TypeScript vẫn kiểm tra **số lượng argument** được truyền vào function có khớp với khai báo hay không.

---

## Return Type Annotations

Ta cũng có thể thêm **return type annotation** cho function. Return type annotation được đặt **sau danh sách parameter**:

```ts
function getFavoriteNumber(): number {
  return 26;
}
```

Tương tự như variable type annotation, trong hầu hết trường hợp ta **không cần** khai báo return type, vì TypeScript có thể suy luận return type dựa trên các câu lệnh return. Trong ví dụ trên, việc khai báo `: number` không làm thay đổi hành vi nào.

Tuy nhiên, một số codebase vẫn yêu cầu khai báo return type một cách tường minh nhằm:

- Phục vụ documentation
- Ngăn chặn thay đổi ngoài ý muốn
- Tuân thủ phong cách hoặc quy ước cá nhân của đội ngũ

---

## Functions Which Return Promises

Khi function trả về một promise, return type annotation nên sử dụng type `Promise<T>`:

```ts
async function getFavoriteNumber(): Promise<number> {
  return 26;
}
```

Ở đây, `number` là type của giá trị được resolve bên trong promise, không phải type của chính promise.

---

## Anonymous Functions

Anonymous function có một điểm khác biệt quan trọng so với function declaration. Khi một function xuất hiện trong **ngữ cảnh mà TypeScript có thể xác định cách function đó sẽ được gọi**, các parameter của function sẽ **tự động được gán type**.

Ví dụ:

```ts
const names = ["Alice", "Bob", "Eve"];

// Contextual typing for function - parameter s inferred to have type string
names.forEach(function (s) {
  console.log(s.toUpperCase());
});

// Contextual typing also applies to arrow functions
names.forEach((s) => {
  console.log(s.toUpperCase());
});
```

Mặc dù parameter `s` không có type annotation, TypeScript đã sử dụng:

- Type của method `forEach`
- Type đã được suy luận của array `names`

để xác định rằng `s` có type `string`.

Quá trình này được gọi là **contextual typing**, tức là **ngữ cảnh xuất hiện của function quyết định type của nó**.

---

## Contextual Typing

Contextual typing là một cơ chế quan trọng trong TypeScript. Tương tự như inference, ta không cần nắm chi tiết cách thuật toán hoạt động, nhưng việc hiểu rằng **context có ảnh hưởng trực tiếp đến type** sẽ giúp ta:

- Nhận ra khi nào type annotation là không cần thiết
- Viết code ngắn gọn hơn mà vẫn đảm bảo an toàn type

Ở các phần sau, ta sẽ tiếp tục gặp nhiều ví dụ cho thấy ngữ cảnh của một giá trị có thể tác động đến type của nó như thế nào.
