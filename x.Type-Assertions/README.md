## Type Assertions

Đôi khi ta có **thông tin về type của một giá trị** mà TypeScript **không thể tự suy luận được**.

Ví dụ, khi sử dụng `document.getElementById`, TypeScript chỉ biết rằng hàm này trả về một `HTMLElement | null`. Tuy nhiên, trong một số ngữ cảnh cụ thể, ta có thể **biết chắc** rằng phần tử với một `id` nhất định **luôn tồn tại** và **luôn có type cụ thể**, chẳng hạn `HTMLCanvasElement`.

Trong trường hợp này, ta có thể sử dụng **type assertion** để chỉ định một type cụ thể hơn.

---

## Cú pháp Type Assertion

Cú pháp phổ biến nhất sử dụng từ khóa `as`:

```ts
const myCanvas = document.getElementById("main_canvas") as HTMLCanvasElement;
```

Type assertion có hình thức giống type annotation, nhưng cần hiểu rõ bản chất:

- Type assertion **bị loại bỏ hoàn toàn ở thời điểm biên dịch**
- **Không ảnh hưởng đến runtime behavior**
- **Không sinh ra bất kỳ kiểm tra runtime nào**

Nói cách khác, đây chỉ là một chỉ dẫn cho TypeScript compiler, không phải một phép ép kiểu thực sự ở runtime.

---

## Cú pháp Angle-bracket

Ngoài cú pháp `as`, TypeScript còn hỗ trợ cú pháp **angle-bracket**, với ý nghĩa hoàn toàn tương đương:

```ts
const myCanvas = <HTMLCanvasElement>document.getElementById("main_canvas");
```

Lưu ý quan trọng:

- Cú pháp angle-bracket **không dùng được trong file `.tsx`**, vì xung đột với cú pháp JSX
- Trong các dự án sử dụng React hoặc JSX, cú pháp `as` là lựa chọn bắt buộc

---

## Không có kiểm tra runtime

Một điểm cực kỳ quan trọng cần ghi nhớ:

> Type assertion **không tạo ra bất kỳ kiểm tra runtime nào**.

Nếu type assertion là sai:

- Không có exception
- Không có `null`
- Không có warning ở runtime

Toàn bộ trách nhiệm đảm bảo tính đúng đắn **thuộc về người viết code**.

---

## Giới hạn của Type Assertions

TypeScript chỉ cho phép type assertion khi có **mức độ chồng lấn hợp lý** giữa hai type. Cụ thể, chỉ được phép:

- Ép sang type **cụ thể hơn**
- Hoặc ép sang type **ít cụ thể hơn**

Ví dụ sau là **không hợp lệ**:

```ts
const x = "hello" as number;
```

Lỗi biên dịch:

```
Conversion of type 'string' to type 'number' may be a mistake because neither type sufficiently overlaps with the other.
If this was intentional, convert the expression to 'unknown' first.
```

Quy tắc này tồn tại để ngăn các phép ép kiểu **bất khả thi về mặt logic**.

---

## Double Assertion (Ép kiểu hai bước)

Trong một số trường hợp phức tạp, quy tắc trên có thể **quá bảo thủ** và chặn những ép kiểu mà về mặt logic ta biết là hợp lệ. Khi đó, có thể sử dụng **double assertion**.

Cách làm là:

1. Ép sang `any` hoặc `unknown`
2. Sau đó ép sang type mong muốn

```ts
const a = expr as any as T;
```

Cách này **vượt qua hệ thống kiểm tra type**, vì vậy cần sử dụng một cách **hết sức thận trọng**. Thông thường, nếu phải dùng double assertion, đó là dấu hiệu cho thấy:

- Thiết kế type cần được xem lại
- Hoặc API đang thiếu thông tin type chính xác

---

## Tổng kết

- Type assertion dùng khi **ta biết nhiều hơn compiler**
- Không tạo kiểm tra runtime
- Chỉ là chỉ dẫn cho TypeScript
- Bị giới hạn bởi mức độ tương thích giữa các type
- Double assertion là lối thoát cuối cùng, không nên lạm dụng

Type assertion là một công cụ mạnh, nhưng cũng là nơi dễ phá vỡ tính an toàn của type system nếu sử dụng thiếu kỷ luật.
