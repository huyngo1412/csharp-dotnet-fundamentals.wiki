# Lesson 0: Hệ nhị phân và cách máy tính lưu trữ dữ liệu

Trước khi tìm hiểu về các kiểu dữ liệu và biến trong ngôn ngữ C#, chúng ta cần hiểu cách **máy tính lưu trữ và xử lý dữ liệu**. Máy tính không “hiểu” con số hay chữ cái theo cách con người hiểu, mà chỉ xử lý dữ liệu dưới dạng các trạng thái điện. Để làm được điều đó, máy tính sử dụng **hệ nhị phân**.

---

## Máy tính lưu trữ dữ liệu như thế nào?

Máy tính là thiết bị điện tử. Ở mức phần cứng, nó chỉ có thể nhận biết **hai trạng thái vật lý**: có điện và không có điện. Hai trạng thái này được biểu diễn bằng :
-  `1` (có điện)
- `0` (không có điện). 

Vì vậy, mọi dữ liệu trong máy tính, dù là số, chữ, hình ảnh hay âm thanh, đều phải được biểu diễn bằng **0 và 1**.

---

## Hệ nhị phân là gì?

**Hệ nhị phân (Binary System)** là hệ đếm **cơ số 2**, chỉ sử dụng hai chữ số là `0` và `1`. Trong hệ nhị phân, mỗi chữ số được gọi là một **bit**, và mỗi vị trí của bit đại diện cho một **lũy thừa của 2**. Khác với hệ thập phân mà con người sử dụng (cơ số 10), hệ nhị phân phù hợp với cách hoạt động của các mạch điện trong máy tính.

---

## Bit và Byte

**Bit (Binary Digit)** là đơn vị dữ liệu nhỏ nhất, chỉ có thể nhận giá trị `0` hoặc `1`. **Byte** là tập hợp của **8 bit**. Trong thực tế, byte là đơn vị cơ bản mà máy tính thường dùng để lưu trữ dữ liệu.

