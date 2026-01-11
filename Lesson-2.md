# A. Kiểu dữ liệu giá trị (Value Types)

Trong C#, **Value Type** là kiểu dữ liệu mà **giá trị của biến được lưu trực tiếp trong bộ nhớ**.  
Các kiểu dữ liệu này kế thừa từ `System.ValueType` và thường được dùng để biểu diễn **những dữ liệu đơn giản** như số, ký tự hoặc giá trị logic, bao gồm cả **có dấu và không dấu**.

---

## 1. Kiểu dữ liệu số nguyên (Integral Types)

Có **8 kiểu số nguyên trong C#**, hỗ trợ các giá trị **8-bit, 16-bit, 32-bit và 64-bit** ở dạng **có dấu và không dấu**:

- **Có dấu**: `sbyte`, `short`, `int`, `long`
- **Không dấu**: `byte`, `ushort`, `uint`, `ulong`

**Literal cho kiểu không dấu** thường thêm hậu tố:
- `u` / `U` cho `uint`
- `ul` / `UL` cho `ulong`

### Phạm vi lưu trữ
Phạm vi lưu trữ của kiểu số nguyên phụ thuộc vào số bit:

- **Có dấu**: −2<sup>n−1</sup> → 2<sup>n−1</sup> − 1  
- **Không dấu**: 0 → 2<sup>n</sup> − 1  

*(với n là số bit)*

---

### Bảng phạm vi các kiểu số nguyên

| Type   | Kích thước | Dạng | Phạm vi lưu trữ | Hậu tố |
|--------|-----------|------|----------------|-----|
| `sbyte` | 8-bit  | Có dấu | −128 → 127 |  |
| `short` | 16-bit | Có dấu | −32768 → 32767 |  |
| `int`   | 32-bit | Có dấu | −2<sup>31</sup> → 2<sup>31</sup> − 1 |  |
| `long`  | 64-bit | Có dấu | −2<sup>63</sup> → 2<sup>63</sup> − 1 | L |
| `byte`  | 8-bit  | Không dấu | 0 → 255 |  |
| `ushort`| 16-bit | Không dấu | 0 → 65535 |  |
| `uint`  | 32-bit | Không dấu | 0 → 2<sup>32</sup> − 1 |  |
| `ulong` | 64-bit | Không dấu | 0 → 2<sup>64</sup> − 1 | ul/UL |

---

### Example

```csharp
// Có dấu
sbyte sb = -127;
short sh = 32767;
int i = -2147483647;
long l = 23L;

// Không dấu
byte b = 255;
ushort us = 65535;
uint ui = 4294967295u;
ulong ul = 23UL;

Console.WriteLine($"sbyte : {sb}");
Console.WriteLine($"short : {sh}");
Console.WriteLine($"int   : {i}");
Console.WriteLine($"long  : {l}");
Console.WriteLine($"byte  : {b}");
Console.WriteLine($"ushort: {us}");
Console.WriteLine($"uint  : {ui}");
Console.WriteLine($"ulong : {ul}");
```

### Output

```
sbyte : -127
short : 32767
int   : -2147483647
long  : 23
byte  : 255
ushort: 65535
uint  : 4294967295
ulong : 23
```
---
## 2. Kiểu dữ liệu số thực (Floating-point)
Có 2 kiểu số thực có thể chứa giá trị là số thập phân: float (32-bits) và double (64-bits)

| Type   | Kích thước  | Phạm vi lưu trữ xấp xỉ |Hậu tố|
|--------|-----------|--------------|--------------|
| `float` | 32-bit  | ±1,5x<sup>10<sup>-45</sup></sup> → ±3,4x<sup>10<sup>38</sup></sup> | f/F |
| `double` | 64-bit  | ±5,0x<sup>10<sup>-324</sup></sup> → ±1,7x<sup>10<sup>308</sup></sup> |  |


* float (32-bit): Hậu tố f/F

* double: Là kiểu dữ liệu mặc định cho số thực

**Lưu ý:** Số thực không phải lúc nào cũng được lưu trữ chính xác trong máy tính.
Nguyên nhân là do cách biểu diễn nhị phân của số thực.

Ví dụ: 0.1 + 0.2 = 0.3 về mặt toán học, nhưng khi biểu diễn dưới dạng nhị phân, 0.1 và 0.2 là các số thập phân vô hạn. Máy tính phải làm tròn để phù hợp với dung lượng lưu trữ, nên dẫn đến sai số.
### Example
```csharp
Console.WriteLine($"double 0.1 + 0.2 = {0.1 + 0.2}");
```
### Output
```
double 0.1 + 0.2 = 0.30000000000000004
```



---
## 3. Kiểu dữ liệu số thực (Decimal)
Trong C#, Decimal là kiểu dữ liệu số thực có độ chính xác cao, được thiết kế cho các ứng dụng tính toán tiền tệ, hay các ứng dụng yêu cầu độ chính xác cao quan trọng hơn hiệu năng. 

| Type   | Kích thước  | Phạm vi lưu trữ xấp xỉ |Hậu tố|
|--------|-----------|--------------|--------------|
| `Decimal` | 128-bit  | ±1,0x<sup>10<sup>-28</sup></sup> → ±7,9228x<sup>10<sup>28</sup></sup> | m/M |

### Example

```csharp
Decimal dec = 0.3m;
Console.WriteLine($"Decimal: {dec}");

// Minh họa sai số của double
Console.WriteLine($"double 0.1 + 0.2 = {0.1 + 0.2}");     // thường ra 0.30000000000000004

// Minh họa decimal (phải dùng literal decimal ngay từ đầu)
Console.WriteLine($"decimal 0.1m + 0.2m = {0.1m + 0.2m}"); // ra 0.3
```
### Output
```
Decimal: 0.3
double 0.1 + 0.2 = 0.30000000000000004
decimal 0.1m + 0.2m = 0.3
```
---

## 4. Kiểu dữ liệu ký tự (Char)
Trong C#, char là kiểu dữ liệu dùng để lưu trữ một ký tự duy nhất. 

* Biểu diễn ký tự theo chuẩn Unicode (UTF-16)
* Kích thước: 16-bit (2byte)
* Một char không phải chuỗi, nó chỉ có thể chứa duy nhất 1 ký tự 
* Ký tự khi khởi tạo phải đặt trong dấu nháy đơn ' '

### Example
```csharp
char c = 'a';
Console.WriteLine($"char: {c}");
```
### Output
```
char: a
```

## 5. Kiểu dữ liệu logic (bool)
Trong C#, bool là kiểu dữ liệu dùng để biễu diễn giá trị logic (Đúng/sai)

Kiểu dữ liệu bool thường được dùng trong điều kiện, so sánh

Chỉ có 2 giá trị:
* true (đúng)
* false (sai)

### Example
```csharp
bool bo = true;
Console.WriteLine($"bo: {bo}");
Console.WriteLine($"bo: {bo}"); //Kết quả của phép so sánh là một giá trị bool
```
---

# B. Kiểu dữ liệu tham chiếu (Reference Types)
Kiểu dữ liệu tham chiếu (Reference Data Types) là kiểu dữ liệu mà biến lưu trữ tham chiếu (reference) đến một đối tượng trong bộ nhớ, thay vì lưu trực tiếp giá trị của đối tượng đó.

Biến tham chiếu không có vị trí lưu trữ cố định: có thể tồn tại trong stack frame logic, heap (field), hoặc register tùy ngữ cảnh và tối ưu JIT

Đặc trưng 
* Nhiều biến có thể cùng tham chiếu đến một đối tượng
* Việc thay đổi trạng thái đối tượng thông qua một tham chiếu sẽ ảnh hưởng trực tiếp đến tất cả các tham chiếu còn lại
* Phép gán giữa hai biến tham chiếu thực chất chỉ sao chép địa chỉ, không sao chép dữ liệu như kiếu giá trị (Value type).

---

## 6. Kiểu dữ liệu chuỗi (string) 
Trong C#, string là reference type có tính bất biến (immutable).

Bất biến ở đây có nghĩa là đối tượng không thể bị thay đổi sau khi khởi tạo.

Mọi thao tác thay đổi chuỗi thực chất là:

* Cấp phát một đối tượng string mới.
* Cập nhập lại tham chiếu của biến.

### Example
```csharp
string str1 = "abc"; // Biến str1 đang tham chiếu đến vùng nhớ chứa giá trị "abc"
str1 = str1 + "d"; // Tạo chuỗi mới và trỏ sang vùng nhớ chứa "abcd"
```

```mermaid
flowchart LR
    subgraph Reference Variable
        str1[str1]
    end

    subgraph ManagedHeap["Managed Heap"]
        abc["abc"]
        abcd["abcd"]
    end

    str1 --> abc
```

###  Sau khi thao tác thay đổi string 

```mermaid
flowchart LR
    subgraph Reference Variable
        str1[str1]
    end

    subgraph ManagedHeap["Managed Heap"]
        abc["abc"]
        abcd["abcd"]
    end

    str1 --> abcd
```
> Lưu ý: Đối tượng `"abc"` chỉ trở thành *eligible for garbage collection* nếu không còn bất kỳ tham chiếu nào khác.

Có hai cách khởi tạo string cho biến nhưng hai cách khởi tạo này sẽ tham chiếu đến hai vùng nhớ riêng biệt

### Example
```csharp
string str1 = "abc"; //Lưu trong string pool
string str2 = new string(new[] { 'a', 'b', 'c' });//tạo object mới (Không nằm trong string pool)
Console.WriteLine($"str1 == str2 (so nội dung): {str1 == str2}"); // true
Console.WriteLine($"ReferenceEquals(str1, str2) (so reference): {object.ReferenceEquals(str1, str2)}"); // false
```

Ở ví dụ trên khi khai báo string a = "..." thì biến a sẽ tham chiếu đến vùng nhớ trong string pool. khi khai báo string bằng từ khóa new biến a lúc này sẽ không được lưu trong string pool mà được lưu ở heap. Tuy nhiên cả hai object được khai báo đều nằm trong managed heap.

Khi sử dụng toán tử == trong C# sẽ khác với java. Trong khi java với toán tử == sẽ so sánh vùng nhớ được tham chiếu, thì trong C# toán tử == khi so sánh 2 chuỗi ở hai vùng nhớ khác nhau thì chỉ so sánh chuỗi kí tự

### Output
```
str1 == str2 (so nội dung): true
ReferenceEquals(str1, str2) (so reference): false
```

---
## 7. Kiểu dữ liệu object
Trong C#, object là kiểu dữ liệu tham chiếu. là kiểu dữ liệu cơ sở của tất cả các kiểu dữ liệu trong C# (cả value type và reference type)

- Boxing: chuyển value type -> object (đóng gói)

- Unboxing: chuyển object -> value type (mở đóng gói)

- Boxing/Unboxing tốn chi phí (tạo object, copy dữ liệu, ép kiểu).

```csharp
object o = 10;        // boxing tự động (int -> object)
int value = 20;
object boxed = value; // boxing
int unboxed = (int)boxed; // unboxing (cần cast)
```

# C.Từ khóa var trong c#
var không phải là một kiểu dữ liệu mà là từ khóa hổ trợ suy luận kiểu dữ liệu tại compile-time. Kiểu dữ liệu sẽ được xác định ngay sau khi gán giá trị cho biến. Lúc đó chương trình sẽ ép kiểu cho biến.

### Example
```csharp
var v = 20;
Console.WriteLine($"Type: {v.GetType()}");
```
### Output
```csharp
Type: System.Int32
```
Việc khai báo biến bằng từ khóa var bắt buộc phải khởi tạo giá trị ngay tại thời điểm khai báo và giá trị khai báo không thể là null


```csharp
var a;// Lỗi không khởi tạo giá trị cho biến
var b = null;//Lỗi không thể khởi tạo giá trị null cho biến
```


# 👉 Tham khảo thêm:
### [Vì sao số thực không thể biểu diễn chính xác?](Why-Floating-Point-Is-Inexact)
### [Biểu diễn số thực chính xác bằng nhị phân (Fixed-point)](Decimal-to-Binary-Fixed-Point-Conversion)
### [Boxing và Unboxing trong C#](Boxing-Unboxing-In-C#)
### [Truyền tham chiếu và tham trị trong C#](Pass-By-Value-Vs-Reference-In-CSharp)
### [Sự khác nhau giữa bộ nhớ heap và stack ](Stack-vs-heap)
### [Thao tác xử lí chuỗi(string) và string pool?](Lesson-8)
### [Cách .NET giải phóng bộ nhớ - Garbage Collector (GC)](Garbage-Collector)



