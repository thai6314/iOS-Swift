````markdown
# ARC trong Swift (Automatic Reference Counting)

## ARC là gì?

- **ARC (Automatic Reference Counting)** là cơ chế mà Swift sử dụng để theo dõi và quản lý việc sử dụng bộ nhớ của ứng dụng.  
- Nhiệm vụ của ARC là tự động giải phóng bộ nhớ được sử dụng bởi các instance (thực thể) của một class khi chúng không còn được cần đến nữa, giúp bạn không phải tự quản lý bộ nhớ thủ công.  
- Cơ chế đếm tham chiếu này chỉ áp dụng cho các instance của class, không áp dụng cho structures (cấu trúc) hay enumerations (liệt kê) vì chúng là kiểu tham trị chứ không phải kiểu tham chiếu.

---

## Cơ chế hoạt động của ARC

- Mỗi khi bạn tạo một instance mới của một class, ARC sẽ cấp phát một phần bộ nhớ để lưu trữ thông tin về kiểu của instance đó và các thuộc tính liên quan.  
- Để đảm bảo các instance không bị xoá mất khi vẫn còn đang được sử dụng (gây ra lỗi crash ứng dụng), ARC sẽ theo dõi số lượng các thuộc tính, hằng số và biến đang tham chiếu đến từng class instance.  
- Khi bạn gán một class instance cho một thuộc tính, hằng số hoặc biến, nó sẽ tạo ra một tham chiếu mạnh (strong reference).  
- ARC sẽ giữ cho instance tồn tại trong bộ nhớ và không giải phóng nó chừng nào vẫn còn tồn tại ít nhất một tham chiếu mạnh trỏ đến nó (tức là count > 0).  
- Khi không còn tham chiếu mạnh nào (count = 0), ARC sẽ tự động giải phóng bộ nhớ của instance đó để dùng cho các mục đích khác.

### Ví dụ minh hoạ cơ bản

```swift
class Person {
    let name: String
    
    init(name: String) {
        self.name = name
        print("\(name) is initialized")
    }
    
    deinit {
        print("\(name) is deinitialized")
    }
}

var person1: Person? = Person(name: "Thai")
var person2 = person1  // strong reference thứ 2

person1 = nil          // count vẫn > 0 vì person2 còn giữ
person2 = nil          // count = 0 → deinit được gọi
````

---

## Nguyên nhân dẫn đến sự cố khi count > 0 và cách khắc phục

* **Nguyên nhân (Strong Reference Cycle - Vòng lặp tham chiếu mạnh):**
  Sự cố xảy ra khi bộ đếm tham chiếu không bao giờ giảm xuống 0, khiến các instance không bao giờ được giải phóng và gây ra rò rỉ bộ nhớ (memory leak). Điều này xảy ra trong các trường hợp:

### 1. Giữa 2 class instance

Hai instance giữ tham chiếu mạnh lẫn nhau, khiến mỗi instance đều giữ cho instance kia tiếp tục "sống".

#### Ví dụ gây memory leak

```swift
class Person {
    let name: String
    var apartment: Apartment?
    
    init(name: String) {
        self.name = name
    }
    
    deinit {
        print("Person deinit")
    }
}

class Apartment {
    let unit: String
    var tenant: Person?
    
    init(unit: String) {
        self.unit = unit
    }
    
    deinit {
        print("Apartment deinit")
    }
}

var john: Person? = Person(name: "John")
var unit4A: Apartment? = Apartment(unit: "4A")

john?.apartment = unit4A
unit4A?.tenant = john

john = nil
unit4A = nil

// Không có deinit được gọi → memory leak
```

#### Cách khắc phục bằng `weak`

```swift
class Apartment {
    let unit: String
    weak var tenant: Person?   // chuyển sang weak
    
    init(unit: String) {
        self.unit = unit
    }
    
    deinit {
        print("Apartment deinit")
    }
}
```

Khi đó, vòng lặp bị phá vỡ và ARC có thể giải phóng bộ nhớ.

---

### 2. Giữa class instance và closure

Khi bạn gán một closure cho một thuộc tính của class instance, và bên trong closure đó lại truy cập vào instance (ví dụ gọi `self.someProperty` hoặc `self.someMethod()`).

Do closure cũng là một kiểu tham chiếu, nó sẽ "bắt giữ" (capture) `self`, tạo ra vòng lặp tham chiếu mạnh với class instance.

#### Ví dụ gây retain cycle

```swift
class ViewModel {
    var onComplete: (() -> Void)?
    
    func doSomething() {
        onComplete = {
            print(self) // self bị capture mạnh
        }
    }
    
    deinit {
        print("ViewModel deinit")
    }
}
```

#### Cách khắc phục bằng capture list

```swift
class ViewModel {
    var onComplete: (() -> Void)?
    
    func doSomething() {
        onComplete = { [weak self] in
            guard let self = self else { return }
            print(self)
        }
    }
}
```

Hoặc:

```swift
onComplete = { [unowned self] in
    print(self)
}
```

---

## Weak, Unowned, Strong là gì? Phân biệt và cách sử dụng

### 1. Strong (Tham chiếu mạnh)

* Là gì: Là kiểu tham chiếu mặc định. Nó giữ chặt instance và không cho phép instance bị giải phóng chừng nào tham chiếu này còn tồn tại.

```swift
var person: Person? = Person(name: "A") // strong mặc định
```

---

### 2. Weak (Tham chiếu yếu)

* Là gì: Là tham chiếu không giữ chặt instance, do đó không ngăn cản ARC giải phóng instance mà nó đang trỏ tới.
* Đặc điểm:

  * ARC sẽ tự động gán giá trị của nó thành `nil` khi instance bị huỷ.
  * Phải khai báo là `var`.
  * Luôn là optional.

```swift
class Apartment {
    weak var tenant: Person?
}
```

#### Khi nào dùng weak?

Dùng khi instance mà nó tham chiếu tới có vòng đời ngắn hơn (có khả năng bị giải phóng trước).

Ví dụ: Một căn hộ có thể không có người thuê → `tenant` nên là `weak`.

---

### 3. Unowned (Tham chiếu không sở hữu)

* Là gì: Giống như weak, nó không giữ chặt instance.
* Đặc điểm:

  * Không tự động gán thành nil.
  * Thường không phải optional.
  * Nếu truy cập sau khi instance đã bị giải phóng → runtime error.

```swift
class Customer {
    let name: String
    init(name: String) {
        self.name = name
    }
}

class CreditCard {
    let number: UInt64
    unowned let customer: Customer
    
    init(number: UInt64, customer: Customer) {
        self.number = number
        self.customer = customer
    }
}
```

#### Khi nào dùng unowned?

Dùng khi:

* Instance được tham chiếu có vòng đời bằng hoặc dài hơn.
* Bạn chắc chắn rằng tham chiếu này luôn hợp lệ.

Ví dụ: Thẻ tín dụng luôn phải thuộc về một khách hàng → dùng `unowned`.

---

# Tổng kết

* ARC tự động quản lý bộ nhớ cho **class instance** bằng cách đếm số lượng strong reference.
* Memory leak xảy ra khi có **Strong Reference Cycle**.
* Cách phá vòng lặp:

  * Dùng `weak`
  * Dùng `unowned`
  * Dùng capture list trong closure
* Hiểu rõ sự khác nhau giữa `strong`, `weak`, `unowned` là nền tảng quan trọng khi làm việc với iOS và Swift.

---

```
```
