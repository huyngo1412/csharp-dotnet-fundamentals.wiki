
# CÂU LỆNH ĐIỀU KIỆN TRONG (CẤU TRÚC RẼ NHÁNH) C# (IF - ELSE, SWITCH - CASE)

Trong C#, cấu trúc rẽ nhánh dùng để kiểm soát luồng thực thi của chương trình dựa trên điều kiện.

Các cấu trúc rẽ nhánh gồm:
- if
- if - else
- if - else if - else (if ladder)
- switch - case

---

# I. CÂU LỆNH IF

## Cú pháp

```csharp
if (điều kiện)
{
    // Thực hiện khi điều kiện đúng
}
```

## Ví dụ

```csharp
if (6 > 5)
{
    Console.WriteLine("Điều kiện đúng");
}
```

---

# II. CÂU LỆNH IF - ELSE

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

## Ví dụ

```csharp
int a = 4;

if (a > 5)
{
    Console.WriteLine("Điều kiện đúng");
}
else
{
    Console.WriteLine("Điều kiện sai");
}
```

---

# III. IF - ELSE IF - ELSE (IF LADDER)

Dùng khi có nhiều điều kiện cần kiểm tra.
Chương trình sẽ kiểm tra từ trên xuống, khi gặp điều kiện đúng đầu tiên sẽ dừng lại.

## Cú pháp

```csharp
if (điều kiện 1)
{
}
else if (điều kiện 2)
{
}
else
{
}
```

## Ví dụ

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

---

# IV. SWITCH - CASE

Dùng khi so sánh một biến với nhiều giá trị cụ thể.

## Cú pháp

```csharp
switch (biến)
{
    case giá_trị_1:
        break;
    case giá_trị_2:
        break;
    default:
        break;
}
```

## Ví dụ nhập từ người dùng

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

---

# V. KHI NÀO DÙNG IF, KHI NÀO DÙNG SWITCH?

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
- Chọn đúng cấu trúc giúp code dễ đọc và dễ bảo trì
