# I. Kiểu dữ liệu

## primitive 
- int, long, double, float, short, byte, char, boolean
 + Luôn phải gán giá trị mới được sử dụng
 + 'a': 1 nháy là char - 1 kí tự
 
## non-primitive
- String, Class, Array
 + Có thể null
 + "string": 2 nháy là string - lưu chuỗi

## var
 + var x = 5; // local variable type inference (suy luận kiểu biến cục bộ).
 + Tự chỉ định kiểu theo giá trị gán vào. Nên bắt buộc gán giá trị.
 + Chỉ khai báo các biến cùng kiểu trong cùng var;


# II. Casting data

## Widening Casting
+ Tự động casting khi gán biến ( convert từ size bé sang lớn ): byte -> short -> char -> int -> long -> float -> double 

```
int myInt = 9;
double myDouble = myInt; // Automatic casting: int to double

System.out.println(myInt);    // Outputs 9
System.out.println(myDouble); // Outputs 9.0
```

## Narrowing Casting
+ Ép kiểu chủ động. Ép từ kiểu lớn sang kiểu nhỏ
+ VD ép từ myDouble -> int

```
double myDouble = 9.78d;
int myInt = (int) myDouble; // Manual casting: double to int

System.out.println(myDouble); // Outputs 9.78
System.out.println(myInt);    // Outputs 9
```

