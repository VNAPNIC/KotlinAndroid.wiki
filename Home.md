# Basic
## Nội dung
- [Val và var](https://github.com/VNAPNIC/KotlinAndroid/wiki#1-val-v%C3%A0-var)
- [Kiểu dữ liệu](https://github.com/VNAPNIC/KotlinAndroid/wiki#2-ki%C3%AA%CC%89u-d%C6%B0%CC%83-li%C3%AA%CC%A3u)
- [Null safety](https://#)
- [Toán tử so sánh](https://#)
- [Check kiểu và casting](https://#)
- [Cấu trúc điều khiển](https://#)
- [Visibility modifier](https://#)
- [Khởi tạo một lớp](https://#)
- [Biểu thức This](https://#)
- [Package](https://#)

## 1. Val và var
_Trong Java chúng ta khai báo biến như vầy:_`
```java
    String s;
    s = "hello";

    final String u = "hi"; //khai báo một constant
```
Với Kotlin, chúng ta có từ khóa `var` để khai báo biến và `val `để khai báo một constant, cú pháp sẽ là:

```kotlin
    var s: String
    s = "hello"

    val v: String = "hi" //khai báo một constant, bắt buộc phải khởi tạo khi khai báo

    var u = "hey" //Có thể không xác định kiểu cho biến mà để tự compiler xác định
```
Note:
- Kotlin không yêu cầu dấu `; ` sau mỗi statement nữa
- Cơ chế giúp Kotlin tự xác định kiểu của biến gọi là Type inference, ngoài tự suy ra kiểu biến, cơ chế này còn sử dụng trong **single-expression function** (sẽ nói sau), làm cho boilerplate code giảm đi rất nhiều
## 2. kiểu dữ liệu
Everything trong kotlin đều là đối tượng, không còn dữ liệu kiêu nguyên thủy (primitive type) nữa.
Điều này giúp cho mọi biến đều sử dụng được generic, gọi được các function, property hoặc có thể gán được bằng ` null`

Tiếp theo, chúng ta sẽ nói về các kiểu dữ liệu trong kotlin:
- numbers
- characters
- booleans
- strings
- arrays
### a. Numbers
**Size**
Độ dài bit của từng kiểu được thể hiện trong bảng sau:
| **Type**   |      **Bit width**      
|----------|:-------------:
| Double |  64
| Float |   32 
| Long | 64
| Int | 32
| Short | 16
| Byte | r8

> **Note**: `Character không được coi là kiểu số trong Kotlin

**Constant literal**
Tương tự như trọng Java, Kotlin cũng có các constant literal để xác định kiểu dữ liệu cho các số:
```Kotlin
    val int = 123
    val long = 123456L
    val double = 123.45
    val float = 123.45F
    val hexa = 0xAB
    val binary = 0b0001
```
**Dấu gạch ngang `_`**
Từ Kotlin 1.1, khi sử dụng một số có nhiều chữ số, ta có thể sử dụng dấu gạch ngang để code dễ đọc hơn
```Kotlin
    val million = 1_000_000
    val billion = 1_000_000_000L
```
**Representation (Biểu diễn number)**
Trong Java, number được lưu trữ như một cách vật lý kiểu dữ liệu nguyên thủy của JVM trừ khi chúng ta cần biến đó có thể gán được bằng null (VD: `int?`) hoặc có thể sử dụng với generic.
Trong trường hợp đó, numbner sẽ được boxing - tức là tự wrap kiểu nguyên thủy đó để nó trở thành kiểu `object` .
> **Note**: khi boxing, định danh của number **Không nhất thiết được giữ lại**
```Kotlin
    val a: Int = 10000
    print(a === a) // Prints 'true'
    val boxedA: Int? = a
    val anotherBoxedA: Int? = a
    print(boxedA === anotherBoxedA) // !!!Prints 'false'!!!
```
Với toán tử `===` , boxedA và anotherBoxedA bằng nhau khi và chỉ khi 2 biến này trỏ đến cùng 1 đối tượng. Trong trường hợp này, khi gán giá trị `10000` cho biến `a`.`10000` sẽ được boxing thành kiểu `Int`. Bởi vậy, theo những suy luận bình thường, biến `boxedA` và `anotherBoxedA` sẽ trỏ đến 2 vùng nhớ khác nhau. Bởi vậy, `boxedA ===== anotherBoxedA` trả về `false`

Thử lại với `a = 127`

