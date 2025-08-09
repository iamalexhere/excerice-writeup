Category: Cryptography

Description:
>On the back of the broken panel you see a recovery manual. You need to find the emergency repair key in order to put the robot into autoboot mode, but it appears to be ciphered using a Caesar cipher.

#### Write-up
---
The hint is "..ciphered using a Caesar cipher." We can use tools like: https://caesar-cipher.com/ to decipher it.

After trying different key, key=17 seems working.

Output:
```
Instruction manual for Toaster Model 1X764F

IMPORTANT: To enter automatic recovery mode, enter the following recovery key 'ljyxpnvcarmv'

....
```


**Flag:**
```
ljyxpnvcarmv
```
