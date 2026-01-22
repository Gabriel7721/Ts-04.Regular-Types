## Interfaces

**interface declaration** là một cách khác để đặt tên cho **object type**:

```ts
interface Point {
  x: number;
  y: number;
}

function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}

printCoord({ x: 100, y: 100 });
```

Tương tự như khi sử dụng **type alias**, ví dụ trên hoạt động đúng như thể ta đã dùng một **anonymous object type**. TypeScript **không quan tâm đến tên của type**, mà chỉ quan tâm đến **cấu trúc của giá trị** được truyền vào `printCoord`. Cụ thể, nó chỉ kiểm tra rằng giá trị đó có các property cần thiết với type tương ứng.

Chính việc chỉ quan tâm đến **structure và capability** của type là lý do TypeScript được gọi là một **structurally typed type system**.

---

## Differences Between Type Aliases and Interfaces

**type alias** và **interface** rất giống nhau, và trong nhiều trường hợp ta có thể lựa chọn tự do giữa hai cách này. Gần như mọi tính năng của interface đều có mặt trong type.
**Khác biệt cốt lõi** là:

- **type** không thể được mở lại để thêm property mới
- **interface** thì **luôn có thể mở rộng**

### Extending an interface

```ts
interface Animal {
  name: string;
}

interface Bear extends Animal {
  honey: boolean;
}

const bear = getBear();
bear.name;
bear.honey;
```

### Extending a type bằng intersection

```ts
type Animal = {
  name: string;
};

type Bear = Animal & {
  honey: boolean;
};

const bear = getBear();
bear.name;
bear.honey;
```

---

### Adding new fields to an existing interface

Interface cho phép **declaration merging**, tức là có thể khai báo lại cùng một interface để bổ sung thêm property:

```ts
interface Window {
  title: string;
}

interface Window {
  ts: TypeScriptAPI;
}

const src = 'const a = "Hello World"';
window.ts.transpileModule(src, {});
```

---

### Type không thể thay đổi sau khi đã tạo

Ngược lại, type alias **không cho phép** khai báo trùng tên để mở rộng:

```ts
type Window = {
  title: string;
};

type Window = {
  ts: TypeScriptAPI;
};

// Error: Duplicate identifier 'Window'.
```

---

## Một số khác biệt bổ sung cần lưu ý

- Trước TypeScript phiên bản 4.2, tên type alias có thể xuất hiện trong error message, đôi khi thay cho anonymous type tương đương (điều này có thể không mong muốn).
- Interface **luôn xuất hiện với tên của nó** trong error message.
- Type alias **không tham gia** vào declaration merging, trong khi interface thì có.
- Interface **chỉ dùng để mô tả shape của object**, không thể dùng để đặt tên cho primitive type.
- Khi sử dụng `extends`, interface thường **tối ưu hơn cho compiler** so với type alias sử dụng intersection (`&`).

---

## Hướng dẫn lựa chọn

Trong phần lớn trường hợp, ta có thể chọn theo **thói quen cá nhân**. TypeScript sẽ tự báo lỗi nếu một tình huống cụ thể **bắt buộc** phải dùng interface hoặc type.

Một heuristic đơn giản và thực tế:

> **Ưu tiên dùng interface**, và chỉ chuyển sang **type** khi cần những tính năng mà interface không hỗ trợ.
