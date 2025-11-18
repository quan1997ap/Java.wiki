# 1. Supper
### 1. super.animalSound(); // Call the parent method
Dùng để gọi hàm của class cha mà k cần khởi tạo object của class cha.
https://www.w3schools.com/java/java_super.asp
```
class Dog extends Animal {
  public void animalSound() {
    super.animalSound(); // Call the parent method
    System.out.println("The dog says: bow wow");
  }
}
```

### 2. super(); // Call parent constructor

```
class Dog extends Animal {
  Dog() {
    super(); // Call parent constructor
    System.out.println("Dog is created");
  }
}
```


# 2.Java modifier

### static 
This means you can call it without creating an object of the class.

### Abstract class/ Abstract method


### Java Interface



# 3.Java Enums
enum Level {
  LOW,
  MEDIUM,
  HIGH
}


# 4.Types of Errors in Java
<img width="832" height="164" alt="image" src="https://github.com/user-attachments/assets/ea1c1624-443f-430f-ba47-30d2b7f00141" />

