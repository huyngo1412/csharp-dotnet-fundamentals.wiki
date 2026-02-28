# TOÁN TỬ TRONG C#
Trong C#, toán tử là các ký hiệu đặc biệt thực hiện các phép toán trên biến hoặc giá trị. Đây là một phần cơ bản của ngôn ngữ, đóng vai trò quan trọng trong việc thực hiện các phép toán khác nhau. Toán tử nhận một hoặc nhiều toán hạng và thực hiện phép toán để tạo ra kết quả.

C# có một tập hợp các toán tử có thể được phân loại thành nhiều nhóm khác nhau dựa trên chức năng của chúng. Được phân loại như sau:
* Toán tử số học (Arithmetic Operators)
* Toán tử quan hệ (Relational Operators)
* Toán tử logic (Logical Operators)
* Toán tử gán (Assignment Operators)
* Toán tử tăng và giảm (Increment and Decrement Operators)
* Toán tử thao tác bit (Bitwise Operators)
* Toán tử ba ngôi (Ternary Operator)
* Toán tử kết hợp null (Null Coalescing Operator)
# A. TOÁN TỬ SỐ HỌC (ARITHMETIC OPERATORS)
Toán tử số học được sử dụng để thực hiện các phép toán toán học cơ bản trên các giá trị số.
* Cộng ( + )
* Trừ ( - )
* Nhân ( * )
* Chia ( / )
* Chia lấy dư ( % )
### Example

```csharp
int a = 8, b = 4;
Console.WriteLine($"Phép cộng: {a} + {b} = {a + b}");
Console.WriteLine($"Phép trừ: {a} - {b} = {a - b}");
Console.WriteLine($"Phép nhân: {a} * {b} = {a * b}");
Console.WriteLine($"Phép chia: {a} / {b} = {a / b}");
Console.WriteLine($"Phép chia lấy dư: {a} % {b} = {a % b}");
```
### Output
```
Phép cộng: 8 + 4 = 12
Phép trừ: 8 - 4 = 4
Phép nhân: 8 * 4 = 32
Phép chia: 8 / 4 = 2
Phép chia lấy dư: 8 % 4 = 0
```

# B. TOÁN TỬ GÁN (ASSIGNMENT OPERATORS)

Toán tử gán dùng để gán giá trị cho biến.

Ngoài toán tử gán cơ bản `=`, C# còn cung cấp các **toán tử gán kết hợp** (compound assignment operators).  
Các toán tử này thực hiện phép toán trước, sau đó gán lại kết quả cho chính biến đó.

---

## Các toán tử gán kết hợp

| Toán tử | Ý nghĩa | Tương đương |
|----------|----------|--------------|
| `+=` | Cộng rồi gán | `a = a + b` |
| `-=` | Trừ rồi gán | `a = a - b` |
| `*=` | Nhân rồi gán | `a = a * b` |
| `/=` | Chia rồi gán | `a = a / b` |
| `%=` | Chia dư rồi gán | `a = a % b` |

---

### Example

```csharp
int c = 10, d = 20, e = 30, f = 40, g = 50;
Console.WriteLine($"Toán tử cộng gán (c += 5): {c += 5}");
Console.WriteLine($"Toán tử trừ gán (d -= 3): {d -= 3}");
Console.WriteLine($"Toán tử nhân gán (e *= 2): {e *= 2}");
Console.WriteLine($"Toán tử chia gán (f /= 4): {f /= 4}");
Console.WriteLine($"Toán tử chia lấy dư gán (g %= 3): {g %= 3}");
```

### Output
```
Toán tử cộng gán (c += 5): 15
Toán tử trừ gán (d -= 3): 17
Toán tử nhân gán (e *= 2): 60
Toán tử chia gán (f /= 4): 10
Toán tử chia lấy dư gán (g %= 3): 2
```

# C. TOÁN TỬ TĂNG VÀ GIẢM (INCREMENT AND DECREMENT OPERATORS)

Toán tử tăng (`++`) và giảm (`--`) dùng để tăng hoặc giảm giá trị của biến lên 1 đơn vị.

---

## 1. Toán tử tăng (++)

| Cách viết | Ý nghĩa |
|-----------|----------|
| `++a` | Tăng trước (tiền tố - prefix) |
| `a++` | Tăng sau (hậu tố - postfix) |

### Phân biệt:

- `++a` → Tăng giá trị trước, sau đó mới trả về kết quả
- `a++` → Trả về giá trị hiện tại trước, sau đó mới tăng

---

## 2. Toán tử giảm (--)

| Cách viết | Ý nghĩa |
|-----------|----------|
| `--a` | Giảm trước (tiền tố - prefix) |
| `a--` | Giảm sau (hậu tố - postfix) |

### Phân biệt:

- `--a` → Giảm giá trị trước, sau đó trả về kết quả
- `a--` → Trả về giá trị hiện tại trước, sau đó mới giảm

---

## Example

```csharp
int h = 5;
// Pre-increment
Console.WriteLine($"++h return: {++h}");

// Post-increment
Console.WriteLine($"h++ return: {h++}");

Console.WriteLine($"Giá trị cuối cùng của h: {h}");

int i = 1;

// Pre-decrement
Console.WriteLine($"--i return: {--i}");

// Post-decrement
Console.WriteLine($"i-- return: {i--}");

Console.WriteLine($"Giá trị cuối cùng của i: {i}");
```

### Output
```
++h return: 6
h++ return: 6
Giá trị cuối cùng của h: 7
--i return: 0
i-- return: 0
Giá trị cuối cùng của i: -1
```

# D. TOÁN TỬ SO SÁNH (COMPARISON OPERATORS)

Toán tử so sánh dùng để so sánh hai giá trị.  
Kết quả của phép so sánh luôn là một giá trị kiểu `bool`:

- `true`
- `false`

---

## Các toán tử so sánh

| Toán tử | Ý nghĩa |
|----------|----------|
| `==` | Bằng |
| `!=` | Khác |
| `>`  | Lớn hơn |
| `<`  | Nhỏ hơn |
| `>=` | Lớn hơn hoặc bằng |
| `<=` | Nhỏ hơn hoặc bằng |

---

## Example

```csharp
int j = 10, k = 20;

Console.WriteLine("\n------------- Toán tử so sánh -------------");
Console.WriteLine($"j: {j}, k: {k}");
Console.WriteLine($"j == k: {j == k}");
Console.WriteLine($"j != k: {j != k}");
Console.WriteLine($"j > k: {j > k}");
Console.WriteLine($"j < k: {j < k}");
Console.WriteLine($"j >= k: {j >= k}");
Console.WriteLine($"j <= k: {j <= k}");
```

## Output
```
j: 10, k: 20
j == k: False
j != k: True
j > k: False
j < k: True
j >= k: False
j <= k: True
```

# E. TOÁN TỬ LOGIC (LOGICAL OPERATORS)

Toán tử logic được sử dụng để kết hợp hoặc đảo ngược các biểu thức điều kiện.  
Kết quả trả về luôn là kiểu `bool` (`true` hoặc `false`).

---

## Các toán tử logic

| Toán tử | Tên | Ý nghĩa |
|----------|------|----------|
| `&&` | AND logic | Đúng khi **cả hai** biểu thức đều đúng |
| `||` | OR logic | Đúng khi **ít nhất một** biểu thức đúng |
| `!`  | NOT logic | Đảo ngược giá trị boolean |

---

## Giải thích chi tiết

### 1. AND (`&&`)

- Chỉ trả về `true` khi **cả hai điều kiện đều true**
- Nếu một điều kiện `false` → kết quả là `false`

### 2. OR (`||`)

- Trả về `true` khi **ít nhất một điều kiện true**
- Chỉ trả về `false` khi cả hai điều kiện đều `false`

### 3. NOT (`!`)

- Đảo ngược giá trị:
  - `true` → `false`
  - `false` → `true`

---

## Example

```csharp
bool yes = true, no = false;

Console.WriteLine("yes: true, no: false");
Console.WriteLine(yes && yes);
Console.WriteLine(yes && no);
Console.WriteLine(yes || no);
Console.WriteLine(no || no);
Console.WriteLine(!yes);
Console.WriteLine(!no);
```

## Output
```
yes: true, no: false
True
False
True
False
False
True
```