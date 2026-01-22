## any

TypeScript cung cấp một **kiểu đặc biệt** là **`any`**, được sử dụng khi ta **không muốn một giá trị cụ thể gây ra lỗi type checking**.

Khi một giá trị có kiểu **`any`**, ta có thể:

- Truy cập **bất kỳ property nào** của nó (các property này cũng sẽ có kiểu `any`)
- Gọi nó **như một Function**
- Gán nó cho một giá trị có **bất kỳ kiểu nào**, hoặc nhận giá trị từ bất kỳ kiểu nào
- Thực hiện hầu như **mọi thao tác hợp lệ về mặt cú pháp**

Ví dụ:

```ts
let obj: any = { x: 0 };

// Không dòng code nào bên dưới gây ra lỗi biên dịch.
// Việc sử dụng `any` vô hiệu hóa toàn bộ type checking,
// và TypeScript giả định rằng ta hiểu môi trường runtime
// tốt hơn bản thân trình biên dịch.
obj.foo();
obj();
obj.bar = 100;
obj = "hello";
const n: number = obj;
```

Kiểu **`any`** hữu ích trong những tình huống mà ta **không muốn (hoặc không thể) viết ra một type phức tạp**, chỉ để thuyết phục TypeScript rằng một dòng code nào đó là hợp lệ.

---

## noImplicitAny

Khi ta **không chỉ định type**, và TypeScript **không thể suy luận type từ context**, trình biên dịch sẽ **mặc định gán kiểu `any`**.

Thông thường, điều này **không được khuyến khích**, vì **`any` bỏ qua toàn bộ cơ chế type checking**. Để tránh tình trạng này, ta nên bật compiler flag **`noImplicitAny`**, nhằm **coi mọi implicit `any` là lỗi biên dịch**.

Việc sử dụng **`noImplicitAny`** giúp:

- Phát hiện sớm các vị trí thiếu type
- Tăng độ an toàn và tính rõ ràng của code
- Ép lập trình viên mô tả chính xác hơn ý định thiết kế của hệ thống type
