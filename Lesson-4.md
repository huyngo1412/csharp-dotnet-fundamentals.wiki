
# CÁC CÂU LỆNH ĐIỀU KIỆN (CẤU TRÚC RẼ NHÁNH) TRONG C# 

Trong C#, cấu trúc rẽ nhánh dùng để kiểm soát luồng thực thi của chương trình dựa trên điều kiện.

---

# A. CÂU LỆNH IF

## Cú pháp

```csharp
if (điều kiện)
{
    // Thực hiện khi điều kiện đúng
}
```

## Example

```csharp
if (6 > 5)
{
    Console.WriteLine("Điều kiện đúng");
}
```

## Output

```
Điều kiện đúng
```

---

# B. CÂU LỆNH IF - ELSE

## Cú pháp

```csharp
if (điều kiện)
{
    // Thực hiện khi đúng
}
else
{
    // Thực hiện khi sai
}
```

## Example

```csharp
int a = 4;

if (a > 5)
{
    Console.WriteLine("true");
}
else
{
    Console.WriteLine("false");
}
```

## Output

```
false
```

---

# C. IF - ELSE IF - ELSE (IF LADDER)

Dùng khi có nhiều điều kiện cần kiểm tra.
Chương trình sẽ kiểm tra từ trên xuống, khi gặp điều kiện đúng đầu tiên sẽ dừng lại.

## Example

```csharp
int score = 85;

if (score >= 90)
{
    Console.WriteLine("Xuất sắc");
}
else if (score >= 75)
{
    Console.WriteLine("Giỏi");
}
else if (score >= 50)
{
    Console.WriteLine("Trung bình");
}
else
{
    Console.WriteLine("Yếu");
}
```

## Output

```
Giỏi
```

---

# D. SWITCH - CASE

Dùng khi so sánh một biến với nhiều giá trị cụ thể.

## Example

```csharp
int day = 3;

switch (day)
{
    case 1:
        Console.WriteLine("Thứ Hai");
        break;
    case 2:
        Console.WriteLine("Thứ Ba");
        break;
    case 3:
        Console.WriteLine("Thứ Tư");
        break;
    case 4:
        Console.WriteLine("Thứ Năm");
        break;
    case 5:
        Console.WriteLine("Thứ Sáu");
        break;
    case 6:
        Console.WriteLine("Thứ Bảy");
        break;
    case 7:
        Console.WriteLine("Chủ Nhật");
        break;
    default:
        Console.WriteLine("Giá trị không hợp lệ");
        break;
}
```

## Output

```
Thứ Tư
```

---

# E. SWITCH - CASE (NHẬP TỪ NGƯỜI DÙNG)

## Example

```csharp
Console.Write("Nhập số thứ trong tuần (1 - 7): ");

if (int.TryParse(Console.ReadLine(), out int day))
{
    switch (day)
    {
        case 1:
            Console.WriteLine("Thứ Hai");
            break;
        case 2:
            Console.WriteLine("Thứ Ba");
            break;
        case 3:
            Console.WriteLine("Thứ Tư");
            break;
        case 4:
            Console.WriteLine("Thứ Năm");
            break;
        case 5:
            Console.WriteLine("Thứ Sáu");
            break;
        case 6:
            Console.WriteLine("Thứ Bảy");
            break;
        case 7:
            Console.WriteLine("Chủ Nhật");
            break;
        default:
            Console.WriteLine("Giá trị không hợp lệ");
            break;
    }
}
else
{
    Console.WriteLine("Bạn phải nhập số hợp lệ!");
}
```

## Output (Ví dụ người dùng nhập 5)

```
Nhập số thứ trong tuần (1 - 7): 5
Thứ Sáu
```

---

# F. KẾT LUẬN

## Dùng IF khi:
- So sánh khoảng giá trị (> < >= <=)
- Có điều kiện logic phức tạp (&&, ||)
- Kiểm tra nhiều biến

## Dùng SWITCH khi:
- So sánh một biến với nhiều giá trị cụ thể
- Làm menu, enum, lựa chọn cố định
- Muốn code rõ ràng, dễ đọc

---

# TỔNG KẾT

- if linh hoạt hơn
- switch gọn gàng hơn khi có nhiều giá trị cố định
- Không nên sử dụng quá nhiều điều kiện lồng vào nhau rất khó để đọc