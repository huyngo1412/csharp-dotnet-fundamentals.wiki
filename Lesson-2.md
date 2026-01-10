# Các kiểu dữ liệu trong C#

## A. Kiểu dữ liệu giá trị (Value Types)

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

| Type   | Kích thước | Dạng | Phạm vi lưu trữ |
|--------|-----------|------|----------------|
| `sbyte` | 8-bit  | Có dấu | −128 → 127 |
| `short` | 16-bit | Có dấu | −32768 → 32767 |
| `int`   | 32-bit | Có dấu | −2<sup>31</sup> → 2<sup>31</sup> − 1 |
| `long`  | 64-bit | Có dấu | −2<sup>63</sup> → 2<sup>63</sup> − 1 |
| `byte`  | 8-bit  | Không dấu | 0 → 255 |
| `ushort`| 16-bit | Không dấu | 0 → 65535 |
| `uint`  | 32-bit | Không dấu | 0 → 2<sup>32</sup> − 1 |
| `ulong` | 64-bit | Không dấu | 0 → 2<sup>64</sup> − 1 |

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
## 2. Kiểu dữ liệu số thực (Floating-point / Decimal)

