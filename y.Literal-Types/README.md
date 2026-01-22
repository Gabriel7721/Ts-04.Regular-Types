## Literal Types

Bên cạnh các type tổng quát như `string` và `number`, TypeScript cho phép ta tham chiếu đến **giá trị cụ thể** của string và number ngay trong vị trí type. Những type này được gọi là **literal types**.

---

## Literal Types và Cách Khai Báo Biến

Có thể hiểu literal types thông qua cách JavaScript cho phép khai báo biến. Cả `var` và `let` đều cho phép thay đổi giá trị của biến, trong khi `const` thì không. Hành vi này được phản ánh trực tiếp trong cách TypeScript suy luận type cho literal.

```ts
let changingString = "Hello World";
changingString = "Olá Mundo";

// Vì changingString có thể nhận bất kỳ string nào,
// TypeScript suy luận type là string
changingString;

let changingString: string;
```

Ngược lại:

```ts
const constantString = "Hello World";

// Vì constantString chỉ có thể là đúng 1 giá trị,
// TypeScript gán cho nó literal type
constantString;

const constantString: "Hello World";
```

---

## Literal Types Đơn Lẻ

Xét riêng lẻ, literal types không mang nhiều giá trị thực tiễn:

```ts
let x: "hello" = "hello";
// OK
x = "hello";

// ...
x = "howdy";
```

Lỗi:

```
Type '"howdy"' is not assignable to type '"hello"'.
```

Một biến chỉ có thể mang đúng một giá trị là không mấy hữu dụng.

---

## Literal Types Kết Hợp với Union

Sức mạnh thực sự của literal types xuất hiện khi **kết hợp chúng thành union**. Điều này cho phép mô tả các giá trị **bị giới hạn trong một tập xác định**.

Ví dụ, một function chỉ chấp nhận một số giá trị alignment nhất định:

```ts
function printText(s: string, alignment: "left" | "right" | "center") {
  // ...
}

printText("Hello, world", "left");
printText("G'day, mate", "centre");
```

Lỗi:

```
Argument of type '"centre"' is not assignable to parameter of type '"left" | "right" | "center"'.
```

---

## Numeric Literal Types

Numeric literal types hoạt động tương tự:

```ts
function compare(a: string, b: string): -1 | 0 | 1 {
  return a === b ? 0 : a > b ? 1 : -1;
}
```

Ở đây, return type bị giới hạn trong ba giá trị số cụ thể.

---

## Kết Hợp Literal Types với Type Thông Thường

Literal types có thể kết hợp với các type không phải literal:

```ts
interface Options {
  width: number;
}

function configure(x: Options | "auto") {
  // ...
}

configure({ width: 100 });
configure("auto");
configure("automatic");
```

Lỗi:

```
Argument of type '"automatic"' is not assignable to parameter of type 'Options | "auto"'.
```

---

## Boolean Literal Types

Ngoài string và number, còn có **boolean literal types**. Chỉ có hai giá trị khả dĩ:

- `true`
- `false`

Thực chất, type `boolean` chỉ là alias của union:

```
true | false
```

---

## Literal Inference

Khi khởi tạo một object, TypeScript **mặc định giả định rằng các property có thể thay đổi giá trị trong tương lai**.

```ts
const obj = { counter: 0 };

if (someCondition) {
  obj.counter = 1;
}
```

TypeScript không coi việc gán `1` vào property trước đó có giá trị `0` là lỗi. Do đó, `obj.counter` được suy luận là `number`, không phải literal `0`. Lý do là type phải hỗ trợ cả **đọc** và **ghi**.

Điều này cũng áp dụng cho string:

```ts
declare function handleRequest(url: string, method: "GET" | "POST"): void;

const req = { url: "https://example.com", method: "GET" };
handleRequest(req.url, req.method);
```

Lỗi:

```
Argument of type 'string' is not assignable to parameter of type '"GET" | "POST"'.
```

TypeScript suy luận `req.method` là `string`, không phải `"GET"`, vì giữa thời điểm khởi tạo `req` và lúc gọi `handleRequest`, về mặt lý thuyết code có thể gán một giá trị khác như `"GUESS"` cho `req.method`.

---

## Cách Khắc Phục Literal Inference

### Cách 1: Type Assertion tại nơi khởi tạo

```ts
const req = {
  url: "https://example.com",
  method: "GET" as "GET",
};
```

Cách này thể hiện rõ ý định: `req.method` **luôn luôn** là `"GET"`.

### Cách 2: Type Assertion tại nơi sử dụng

```ts
handleRequest(req.url, req.method as "GET");
```

Cách này thể hiện rằng, vì một lý do nào đó, ta **biết chắc** `req.method` có giá trị `"GET"` tại thời điểm gọi.

---

## as const

Có thể dùng `as const` để biến **toàn bộ object** thành literal types:

```ts
const req = {
  url: "https://example.com",
  method: "GET",
} as const;

handleRequest(req.url, req.method);
```

Hậu tố `as const` hoạt động giống `const`, nhưng ở **cấp độ type system**, đảm bảo rằng:

- Property không bị mở rộng sang `string` hoặc `number`
- Mỗi property giữ nguyên literal type của nó

---

## null và undefined

JavaScript có hai giá trị primitive dùng để biểu thị trạng thái thiếu hoặc chưa khởi tạo:

- `null`
- `undefined`

TypeScript cũng có hai type tương ứng. Cách chúng hoạt động phụ thuộc vào tùy chọn **strictNullChecks**.

---

## strictNullChecks: off

Khi `strictNullChecks` bị tắt:

- `null` và `undefined` có thể được gán cho bất kỳ type nào
- Có thể truy cập property hoặc method mà không cần kiểm tra

Cách này tương tự nhiều ngôn ngữ không kiểm tra null, và là nguồn gốc của rất nhiều bug. Khuyến nghị luôn bật `strictNullChecks` nếu có thể.

---

## strictNullChecks: on

Khi `strictNullChecks` được bật, nếu một giá trị có thể là `null` hoặc `undefined`, ta **bắt buộc phải kiểm tra trước khi sử dụng**.

```ts
function doSomething(x: string | null) {
  if (x === null) {
    // do nothing
  } else {
    console.log("Hello, " + x.toUpperCase());
  }
}
```

Đây là một dạng **narrowing**, tương tự như khi xử lý optional property.

---

## Non-null Assertion Operator (`!`)

TypeScript cung cấp một cú pháp đặc biệt để **loại bỏ null và undefined khỏi type mà không cần kiểm tra tường minh**. Toán tử `!` đặt sau expression đóng vai trò như một type assertion:

```ts
function liveDangerously(x?: number | null) {
  // No error
  console.log(x!.toFixed());
}
```

Cần nhấn mạnh:

- `!` **không tạo ra kiểm tra runtime**
- Không thay đổi hành vi thực thi
- Chỉ nên dùng khi **chắc chắn tuyệt đối** rằng giá trị không thể là `null` hoặc `undefined`

---

## Tổng kết

- Literal types cho phép mô tả **giá trị cụ thể** ở cấp độ type
- Kết hợp với union, literal types giúp biểu diễn các tập giá trị hợp lệ
- Literal inference mặc định ưu tiên khả năng thay đổi
- `as const` là công cụ quan trọng để giữ literal types
- `strictNullChecks` là nền tảng cho an toàn type
- Toán tử `!` mạnh nhưng nguy hiểm nếu lạm dụng
