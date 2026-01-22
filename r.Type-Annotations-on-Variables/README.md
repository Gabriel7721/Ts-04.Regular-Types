## Type Annotations trên Variable

Khi khai báo một variable bằng **`const`**, **`var`**, hoặc **`let`**, ta có thể **tùy chọn** thêm **type annotation** để chỉ định rõ kiểu của variable đó:

```ts
let myName: string = "Alice";
```

TypeScript **không sử dụng cú pháp “type ở bên trái”** như `int x = 0;`. Trong TypeScript, **type annotation luôn được đặt sau đối tượng cần được gán kiểu**.

---

### Type Inference

Trong đa số trường hợp, việc khai báo type một cách tường minh **không cần thiết**. Bất cứ khi nào có thể, TypeScript sẽ **tự động suy luận type** trong code.

Ví dụ, kiểu của một variable có thể được suy luận trực tiếp từ **initializer** của nó:

```ts
// Không cần type annotation — 'myName' được suy luận là type 'string'
let myName = "Alice";
```

Thông thường, ta **không cần phải học chi tiết các quy tắc inference**. Khi mới bắt đầu, nên thử **viết ít type annotation hơn so với suy nghĩ ban đầu**; trong nhiều trường hợp, TypeScript vẫn có thể **hiểu đầy đủ ngữ cảnh và ý định của code** mà không cần khai báo type tường minh.
