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

## 3. Kiểu dữ liệu ký tự (Char)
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

## 4. Kiểu dữ liệu logic (bool)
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

# B. Kiểu dữ liệu tham chiếu (Reference Types)


# 👉 Tham khảo thêm:
### [Vì sao số thực không thể biểu diễn chính xác?](Why-Floating-Point-Is-Inexact)
### [Biểu diễn số thực chính xác bằng nhị phân (Fixed-point)](Decimal-to-Binary-Fixed-Point-Conversion)
### [Boxing và Unboxing trong C#](Boxing-Unboxing-In-C#)
### [Truyền tham chiếu và tham trị trong C#](Pass-By-Value-Vs-Reference-In-CSharp)
### [Thao tác xử lí chuỗi(string) và string pool?](Lesson-8)



