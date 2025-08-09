Category: ACM

Description:
>You see the doors to the loading bay of the hangar, but they are locked. However, you are able to extract the password verification program from the control panel... Can you find the password to gain access to the loading bay?
>
>Available in Python or Java 
>Hint: 
>Have a look at this: [https://en.wikipedia.org/wiki/Bitwise_operation#Bitwise_operators](https://en.wikipedia.org/wiki/Bitwise_operation#Bitwise_operators) for some good truth tables for bitops

#### Write-up
---
This challenge requires us to find a 10-character password. The Java program transforms our input and compares it to a secret array. To solve it, we just need to reverse the program's logic.

#### The Challenge

The program takes each character of our password (`ch`) and applies the following transformation:
```java
((((ch << 5) | (ch >> 3)) ^ 111) & 255)
```
This performs two main operations:
1.  `(ch << 5) | (ch >> 3)`: **Rotates** the character's bits to the left by 5 positions.
2.  `... ^ 111`: **XORs** the result with `111`.

The goal is to make the result of this transformation match the values in the `verify_arr`.

#### The Solution: Reversing the Steps

To find the original password, we take each number from the `verify_arr` and apply the inverse operations in reverse order:

1.  **Reverse the XOR:** The inverse of an XOR is the XOR itself. We take a value from the `verify_arr` and XOR it with `111`.
2.  **Reverse the Rotate:** The inverse of rotating left by 5 is to **rotate right by 5**. This is done with the expression `(num >> 5) | (num << 3)`.

Applying this logic to each number in the `verify_arr` gives us the flag.

**The Password:** `ub3rs3cr3t`

---

### Java Solver Program

This program implements the reverse logic to automatically find the password.

```java
public class SolveBit {
  public static void main(String[] args) {
    // The target array from the challenge
    char[] verify_arr = {193, 35, 9, 33, 1, 9, 3, 33, 9, 225};
    StringBuilder password = new StringBuilder();

    for (int value : verify_arr) {
      // 1. Reverse the XOR operation
      int reversed_xor = value ^ 111;

      // 2. Reverse the rotate-left-by-5 (by rotating right by 5)
      int original_char_code = ((reversed_xor >> 5) | (reversed_xor << 3)) & 255;
      
      // Append the recovered character to the password
      password.append((char) original_char_code);
    }

    System.out.println("Solved Password: " + password.toString());
  }
}
```

**Output:**
```
Solved Password: ub3rs3cr3t
```

**Flag:**
```
ub3rs3cr3t
```

