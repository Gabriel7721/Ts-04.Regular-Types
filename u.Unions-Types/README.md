## Union Types

Hệ thống type của TypeScript cho phép ta xây dựng các type mới bằng cách kết hợp các type đã có thông qua nhiều toán tử khác nhau. Sau khi đã nắm được cách viết các type cơ bản, bước tiếp theo là **kết hợp chúng theo những cách có ý nghĩa hơn**. Một trong những cơ chế quan trọng nhất cho mục đích này là **union type**.

---

## Defining a Union Type

**Union type** là một type được tạo thành từ **hai hoặc nhiều type khác**, biểu diễn một giá trị **có thể thuộc về bất kỳ type nào trong số đó**. Mỗi type thành phần được gọi là một **member** của union.

Ví dụ, một function có thể làm việc với cả `string` hoặc `number`:

```ts
function printId(id: number | string) {
  console.log("Your ID is: " + id);
}

// OK
printId(101);

// OK
printId("202");

// Error
printId({ myID: 22342 });
```

Lỗi biên dịch:

```
Argument of type '{ myID: number; }' is not assignable to parameter of type 'string | number'.
```

Dấu phân cách giữa các member của union là ký hiệu `|`.

TypeScript cho phép đặt dấu `|` ở đầu dòng, vì vậy có thể viết union type theo dạng nhiều dòng để dễ đọc hơn:

```ts
function printTextOrNumberOrBool(
  textOrNumberOrBool:
    | string
    | number
    | boolean
) {
  console.log(textOrNumberOrBool);
}
```

---

## Working with Union Types

Việc **truyền giá trị** cho một union type là đơn giản: chỉ cần truyền một giá trị khớp với **bất kỳ member nào** của union.

Tuy nhiên, vấn đề quan trọng là: **làm thế nào để thao tác với một giá trị có union type**?

Nguyên tắc cốt lõi là:

> TypeScript chỉ cho phép thực hiện những thao tác **hợp lệ với tất cả các member của union**.

Ví dụ, với union `string | number`, ta **không thể** gọi method chỉ tồn tại trên `string`:

```ts
function printId(id: number | string) {
  console.log(id.toUpperCase());
}
```

Lỗi:

```
Property 'toUpperCase' does not exist on type 'string | number'.
Property 'toUpperCase' does not exist on type 'number'.
```

---

## Narrowing Union Types

Giải pháp là **narrowing** union bằng logic trong code, tương tự cách ta vẫn làm trong JavaScript thuần.
**Narrowing** xảy ra khi TypeScript có thể suy luận ra type cụ thể hơn của một giá trị dựa trên cấu trúc chương trình.

Ví dụ, chỉ `string` mới có kết quả `typeof === "string"`:

```ts
function printId(id: number | string) {
  if (typeof id === "string") {
    // Trong nhánh này, id có type 'string'
    console.log(id.toUpperCase());
  } else {
    // Trong nhánh này, id có type 'number'
    console.log(id);
  }
}
```

---

## Narrowing với Array.isArray

Một ví dụ khác là sử dụng `Array.isArray`:

```ts
function welcomePeople(x: string[] | string) {
  if (Array.isArray(x)) {
    // Ở đây: x có type 'string[]'
    console.log("Hello, " + x.join(" and "));
  } else {
    // Ở đây: x có type 'string'
    console.log("Welcome lone traveler " + x);
  }
}
```

Lưu ý rằng trong nhánh `else`, không cần kiểm tra thêm điều kiện nào khác. Nếu `x` không phải là `string[]`, thì theo định nghĩa union, nó **bắt buộc** phải là `string`.

---

## Shared Properties trong Union Types

Đôi khi, các member của một union **có chung một số property hoặc method**.
Ví dụ, cả `string` và `Array` đều có method `slice`.

Trong trường hợp này, ta có thể sử dụng property chung đó **mà không cần narrowing**:

```ts
// Return type is inferred as number[] | string
function getFirstThree(x: number[] | string) {
  return x.slice(0, 3);
}
```

TypeScript cho phép điều này vì `slice` tồn tại trên **tất cả các member của union**.

---

## Union và Giao của Property

Việc một union type chỉ cho phép sử dụng **phần giao nhau của các property** có thể gây nhầm lẫn lúc đầu, nhưng đây là hành vi **có chủ đích**, bắt nguồn từ lý thuyết type.

Union `number | string` được tạo ra bằng cách lấy **tập hợp các giá trị** của từng type. Tuy nhiên, khi nói về **những gì ta biết chắc chắn về mọi giá trị trong union**, thì chỉ những đặc điểm **chung cho tất cả các member** mới được đảm bảo.

Có thể hình dung như sau:

* Một phòng gồm những người cao, đội mũ
* Một phòng khác gồm những người nói tiếng Tây Ban Nha, đội mũ

Khi gộp hai phòng lại, điều duy nhất ta chắc chắn về **mọi người trong phòng mới** là: **tất cả đều đội mũ**.

Tương tự, với union type, TypeScript chỉ cho phép truy cập những property mà **mọi member đều có**, đảm bảo an toàn type ở thời điểm biên dịch.
