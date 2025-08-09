Category: Forensic

Description:
>Near the galactic core, you find a beacon indicating that an ancient civilization hid one of their worlds within a nearby black hole. Is this what passes for intergalactic humor, or is there actually something in there?
>Hint: ls -b will help you get past the first hurdle. Good luck and godspeed.

#### Write-up
This challenge involved analyzing a corrupted disk image to recover a key hidden within an XOR-encrypted PNG file.

#### **1. Filesystem Analysis**

First, we mount the provided disk image `blackhole.img` to inspect its contents.

```bash
sudo mount blackhole.img /mnt/
cd /mnt/singularity/
```

Listing the contents of the `singularity` directory reveals some filesystem trickery.

```bash
$ ls -b
ls: cannot access 'singularity': Structure needs cleaning
\t\t\t\   CAN\ YOU\ ESCAPE\ THE\ EVENT\ HORIZON?  singularity
```

There are three entries:
*   A directory named with non-printable characters (`\t\t\t\ `). Which is the tab key.
*   A file or directory with a long name.
*   A corrupted entry `singularity` that points to itself, causing a `Structure needs cleaning` error. This is a distraction.

 To proceed, we must navigate directly into the directory with the unusual name.

```bash
# Using quotes to handle the tabs and space in the name (or use actual tab key)
cd "\t\t\t "
```

Inside this directory, we find the target file: `masked_key.png`.

#### **2. Identifying the Encryption**

Analyzing the file with `hexdump` reveals a distinct, repeating 64-byte pattern at the very end.

```bash
$ hexdump -C masked_key.png | tail
...
000e4000  45 56 45 4e 54 20 48 4f 52 49 5a 4f 4e 20 45 56  |EVENT HORIZON EV|
000e4010  45 4e 54 20 48 4f 52 49 5a 4f 4e 20 45 56 45 4e  |ENT HORIZON EVEN|
000e4020  54 20 48 4f 52 49 5a 4f 4e 20 45 56 45 4e 54 20  |T HORIZON EVENT |
000e4030  48 4f 52 49 5a 4f 4e 20 45 56 45 4e 54 20 48 4f  |HORIZON EVENT HO|
```
This pattern, which includes the string "EVENT HORIZON", strongly suggests a repeating key XOR cipher. The last 64 bytes of the file are the key, and the rest of the file is the data encrypted with that key.

#### **3. Decryption Script**

We can write a simple Python script to perform the decryption. The script reads the entire file, separates the data from the 64-byte key, and then XORs the data with the repeating key.

```python
# Read the entire masked file in binary mode
with open('masked_key.png', 'rb') as f:
    data = f.read()

# The key is the last 64 bytes
key = data[-64:]

# The encrypted image data is everything before the key
encrypted_image = bytearray(data[:-64])

# Decrypt by XORing each byte of the image with the repeating key
decrypted_image = bytearray()
for i in range(len(encrypted_image)):
    decrypted_image.append(encrypted_image[i] ^ key[i % 64])

# Write the decrypted bytes to a new file
with open('unmasked_key.png', 'wb') as f:
    f.write(decrypted_image)

print("Decryption complete. See unmasked_key.png")
```

#### **4. Revealing the Flag**

After copying `masked_key.png` out of the mounted image, we run the script.

```bash
cp masked_key.png ~/
cd ~
python3 solve.py
```

This creates `unmasked_key.png`. Opening this new image file reveals the flag.

unmasked_key.png:
![[blackhole.png]]

**Flag:**
```
Hacking Radiation
```