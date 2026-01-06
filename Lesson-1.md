# Biến trong C# (Variable)

Trong C#, biến (Variable) là một vùng nhớ trong RAM dùng để lưu trữ dữ liệu trong quá trình chương trình chạy.

Mỗi biến có tên, kiểu dữ liệu và giá trị giá trị này có thể thay đổi trong suốt quá trình thực thi chương trình. Biến cho phép chương trình có thể truy xuất, xử lý và cập nhập dữ liệu một cách linh hoạt.

### Định nghĩa ngắn gọn
Biến là nơi tạm thời lưu trữ dữ liệu mà chương trình cần sử dụng khi chạy.

Mỗi khi gán một giá trị cho biến, giá trị đó được lưu trong bộ nhớ RAM và có thể được đọc hoặc thay đổi nhiều lần trong quá trình thực thi chương trình. Vì dữ liệu có thể thay đổi nên vùng nhớ này được gọi là biến (variable)
## Quy tắc đặt tên biến
* Tên biến có thể chứa các chữ cái [a-z], [A-Z] hoặc các chữ số từ 0-9 và ký tự '_'
* Tên của biến không được bắt đầu bằng chữ số.
* Tên biến không được trùng với các từ khóa nào của C# và không được trùng với tên của biến khác đã được khai báo trước đó.
### Ví dụ khai báo biến hợp lệ trong C#

```csharp
int Age;
float Weight;
```
### Ví dụ khai báo biến không hợp lệ trong C#

```csharp
int 8Age;//Tên biến bắt đầu bằng chữ số
float float = 2;//Tên biến trùng với từ khóa float của CSharp
int height;
int height;//Khai báo biến trùng tên với biến height đã khai báo trước đó 
```
## Định nghĩa hoặc khai báo một biến (Defining or declaring a variable)
Một số quy tắc khi khai báo biến như sau:
* Cần phải chỉ định kiểu dữ liệu cho nó (ví dụ: float)
* Cần phải định nghĩa tên biến.
* Có thể gán giá trị hoặc không (Tuy nhiên, khi truy xuất dữ liệu cần phải gán giữ liệu cho biến nếu không sẽ xảy ra lỗi)
## Khởi tạo biến (Initializing variable)
Khởi tạo là gán một giá trị nào đó cho biến. Về cơ bản, việc sử dụng thực tế các biến nằm trong phần khởi tạo. Trong C#, mỗi kiểu dữ liệu đều có một giá trị mặc định được sử dụng khi không có giá trị nào được thiết lập rõ ràng cho biến. Việc khởi tạo có thể được thực hiện riêng biệt hoặc cùng lúc với khai báo

```csharp
int Age = 25; //Khai báo và khởi tạo biến cùng lúc
int Height; //Khai báo biến Height
Height = 20; //Khởi tạo biến Height với giá trị là 20
```

