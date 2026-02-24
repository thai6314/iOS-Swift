# ARC (Automatic Reference Counting) trong Swift

## ARC là gì?

ARC (Automatic Reference Counting) là cơ chế mà Swift sử dụng để tự động quản lý bộ nhớ trong ứng dụng. Thay vì lập trình viên phải tự cấp phát và giải phóng bộ nhớ như trong C/C++, Swift sử dụng cơ chế đếm tham chiếu để theo dõi số lượng tham chiếu mạnh (strong reference) đang trỏ đến một instance của class.

ARC chỉ áp dụng cho kiểu tham chiếu (reference type) như `class`. Nó không áp dụng cho `struct` và `enum` vì đây là các kiểu tham trị (value type) và được quản lý bộ nhớ theo cơ chế khác.

Nhiệm vụ của ARC là đảm bảo rằng:

* Instance không bị giải phóng khi vẫn còn được sử dụng.
* Instance sẽ được giải phóng ngay khi không còn tham chiếu mạnh nào trỏ tới nó.

---

## Cơ chế hoạt động của ARC

Khi một instance của class được tạo ra, ARC sẽ:

1. Cấp phát bộ nhớ cho instance đó.
2. Bắt đầu theo dõi số lượng tham chiếu mạnh trỏ đến instance.

Mỗi khi bạn gán một instance cho một biến, hằng số hoặc thuộc tính, một tham chiếu mạnh được tạo ra và reference count tăng lên.

Khi một tham chiếu bị huỷ (ví dụ gán bằng nil), reference count giảm xuống.

Khi reference count giảm về 0, ARC sẽ:

* Gọi `deinit`
* Giải phóng bộ nhớ của instance đó

Ví dụ:

```swift
class Person {
    let name: String
    
    init(name: String) {
        self.name = name
        print("\(name) initialized")
    }
    
    deinit {
        print("\(name) deinitialized")
    }
}

var p1: Person? = Person(name: "John")
var p2 = p1

p1 = nil   // vẫn còn p2 giữ tham chiếu
p2 = nil   // count = 0 → deinit được gọi
```

---

## Strong Reference Cycle (Vòng lặp tham chiếu mạnh)

Sự cố xảy ra khi reference count không bao giờ giảm về 0. Điều này thường do Strong Reference Cycle (retain cycle).

Retain cycle xảy ra khi hai hoặc nhiều object giữ tham chiếu mạnh lẫn nhau.

### 1. Retain cycle giữa hai class

```swift
class Person {
    var apartment: Apartment?
}

class Apartment {
    var tenant: Person?
}
```

Nếu:

```swift
person.apartment = apartment
apartment.tenant = person
```

Ta có:

```
Person → Apartment
Apartment → Person
```

Cả hai giữ nhau mạnh, nên không bao giờ được giải phóng.

---

### 2. Retain cycle giữa class và closure

Closure là một kiểu tham chiếu. Nếu closure được lưu trữ trong một class và bên trong closure lại sử dụng `self`, retain cycle sẽ xảy ra.

```swift
class Example {
    var closure: (() -> Void)?
    
    func setup() {
        closure = {
            print(self)
        }
    }
}
```

Lúc này:

```
Example → closure
closure → self (Example)
```

Tạo thành vòng lặp tham chiếu mạnh.

---

## Cách khắc phục Retain Cycle

### 1. Sử dụng weak

Weak reference không giữ mạnh object.

* Phải khai báo là `var`
* Luôn là optional
* Tự động được gán nil khi object bị huỷ

Ví dụ:

```swift
class Apartment {
    weak var tenant: Person?
}
```

Weak thường dùng cho delegate.

```swift
protocol SomeDelegate: AnyObject

class Child {
    weak var delegate: SomeDelegate?
}
```

---

### 2. Sử dụng unowned

Unowned cũng không giữ mạnh object nhưng không phải optional (thường).

Nếu truy cập vào unowned sau khi object bị huỷ, chương trình sẽ crash runtime.

```swift
class CreditCard {
    unowned let customer: Customer
}
```

Dùng khi bạn chắc chắn object được tham chiếu luôn tồn tại lâu hơn hoặc bằng vòng đời của object hiện tại.

---

### 3. Sử dụng Capture List trong closure

```swift
closure = { [weak self] in
    self?.doSomething()
}
```

Hoặc:

```swift
closure = { [unowned self] in
    doSomething()
}
```

Capture list giúp phá vỡ retain cycle giữa class và closure.

---

## Strong vs Weak vs Unowned

| Loại    | Giữ mạnh object | Có thể nil     | Khi nào dùng                      |
| ------- | --------------- | -------------- | --------------------------------- |
| strong  | Có              | Không          | Mặc định                          |
| weak    | Không           | Có             | Khi object có thể bị huỷ trước    |
| unowned | Không           | Không (thường) | Khi chắc chắn object luôn tồn tại |

---

## Các trường hợp dễ gây retain cycle trong iOS

1. Delegate không khai báo weak
2. Repeating Timer giữ self
3. Combine sink giữ self
4. NotificationCenter không remove observer
5. Singleton giữ reference đến ViewController
6. Closure async capture self mạnh

Ví dụ Timer gây retain cycle:

```swift
Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { _ in
    self.count += 1
}
```

Sửa:

```swift
Timer.scheduledTimer(withTimeInterval: 1, repeats: true) { [weak self] _ in
    self?.count += 1
}
```

---

## Debug ARC và Memory Leak

Cách đơn giản nhất để kiểm tra retain cycle:

```swift
deinit {
    print("Deinit called")
}
```

Nếu `deinit` không được gọi khi object đáng lẽ phải bị huỷ, rất có thể bạn đang gặp retain cycle.

Ngoài ra có thể sử dụng:

* Xcode Memory Graph Debugger
* Instruments – Leaks

Memory Graph sẽ hiển thị đường dẫn strong reference đang giữ object.

---

## Kết luận

ARC là cơ chế tự động quản lý bộ nhớ trong Swift dựa trên việc đếm số lượng strong reference đến một instance.

Retain cycle xảy ra khi có vòng lặp strong reference khiến reference count không bao giờ về 0.

Giải pháp là sử dụng weak, unowned hoặc closure capture list để phá vỡ vòng lặp đó.

Hiểu rõ cách hoạt động của ARC và ownership graph sẽ giúp bạn tránh memory leak, tối ưu hiệu năng và xây dựng ứng dụng iOS ổn định hơn.
