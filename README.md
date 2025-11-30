# 🔓 HeroCTF - Bootloader Reverse Engineering

<div align="center">

![Category](https://img.shields.io/badge/Category-Reverse%20Engineering-blue?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge)
![Crypto](https://img.shields.io/badge/Crypto-AES--128%20ECB-purple?style=for-the-badge)
![Arch](https://img.shields.io/badge/Architecture-ARMv7-green?style=for-the-badge)

*A reverse engineering challenge where you need to extract an AES-encrypted flag from a modified U-Boot bootloader*

</div>

---

## 📋 Table of Contents

- [Challenge Overview](#-challenge-overview)
- [Initial Reconnaissance](#-initial-reconnaissance)
- [Binary Analysis](#-binary-analysis)
- [Bootloader Interaction](#-bootloader-interaction)
- [Application Reverse Engineering](#-application-reverse-engineering)
- [AES Key Extraction](#-aes-key-extraction)
- [Flag Decryption](#-flag-decryption)
- [Scripts and Tools](#-scripts-and-tools)
- [Flag](#-flag)

---

## 🎯 Challenge Overview

We are provided with a binary file `u-boot.bin` and a network endpoint:

```
nc dynX.heroctf.fr XXXX
```

The objective is to find the flag encrypted with **AES-128 ECB** hidden in this U-Boot bootloader.

---

## 🔍 Initial Reconnaissance

### Binary Identification

```bash
$ file u-boot.bin
u-boot.bin: DOS executable (COM), start instruction 0xea0000b8

$ binwalk u-boot.bin
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             ARM exception vectors
1114632       0x110208        CRC32 polynomial table
```

The file is a **U-Boot** bootloader compiled for **ARMv7 32-bit little-endian** architecture, designed to run on QEMU.

### Version Information

```
U-Boot 2026.01-rc2-00041-g69cc92d6869b-dirty (Nov 16 2025 - 21:41:23 +0100)
```

---

## 🔬 Binary Analysis

### Searching for Interesting Strings

When analyzing the binary strings, several elements stand out:

#### 1. Autoboot Passphrase (offset `0xEAA44`)

```
bFoL^GMSThEpSPVX2LU@Zx^58M$h!nMaoRBzu7Wa
```

This 40-character string is associated with U-Boot's `bootstopkeycrypt` feature, allowing interruption of automatic boot.

#### 2. U-Boot Configuration

```
bootcmd=go 0x40200000
fwaddr=0x40200000
fwsize=0x00000B30
loadaddr=0x40200000
```

The bootloader executes an application of **2864 bytes** (0xB30) loaded at address `0x40200000`.

#### 3. Displayed Encrypted Flag

During execution, the bootloader displays:

```
Boot completed, here is your flag : CE04188B3AA1F39921E5ABBCB0BD7531BB723B6ECA66C3FEDCA81C587E8588350C1035DA0D1C58E6868FE8E46CFC7551
```

These are **48 bytes** (3 AES blocks) in hexadecimal.

---

## 💻 Bootloader Interaction

### Connection and Boot Interruption

```bash
$ nc dyn11.heroctf.fr 14169

Press passphrase to stop autoboot, or wait 5 seconds to start boot
bFoL^GMSThEpSPVX2LU@Zx^58M$h!nMaoRBzu7Wa
=>
```

By entering the passphrase we found, we gain access to the **U-Boot shell**!

### Environment Exploration

```
=> printenv
arch=arm
board=qemu-arm
bootcmd=go 0x40200000
fwaddr=0x40200000
fwsize=0x00000B30
...
```

### Memory Dump

```
=> md 0x40200000 100
40200000: e3a0d312 eb000000 eafffffe e92d40f0  .............@-.
40200010: e24dd0f4 e59f109c e28d0030 eb000203  ..M.....0.......
...
```

We can now analyze the ARM code of the application!

---

## 🔧 Application Reverse Engineering

### Application Structure

The application at `0x40200000` is 0xB30 bytes and contains:

| Offset | Content |
|--------|---------|
| `0x000 - 0xAF3` | ARM code |
| `0xAF4 - 0xB2F` | String "Boot completed, here is your flag : " |
| `0xB30 - 0xB33` | Newline + padding |
| `0xB34 - 0xB3B` | Magic numbers (AES key part 1) |
| `0xB3C - 0xB3F` | Magic number "BBBB" |
| `0xB40 - 0xB67` | Encoded data |
| `0xB68 - 0xD77` | AES S-box |

### Magic Numbers Discovery

```
=> md 0x40200b30 20
40200b30: 0000000a dec03713 0df0adba 42424242  .....7......BBBB
40200b40: 66778899 4c51466b 60767058 70701060  ..wfkFQLXpv``.pp
```

We immediately identify:
- `0x1337c0de` → **"leet code"** (1337 speak)
- `0xbaadf00d` → **"bad food"** (classic debug value)
- `0x42424242` → **"BBBB"** (fill pattern)

### Clues in the Encoded Data

By applying XOR 0x03 to the data at `0x40200b40`:

```python
data = bytes.fromhex("998877666b46514c587076606010707065766f6f7a7c107b736f13121410677c611313776f131767")
result = bytes([b ^ 0x03 for b in data])
# Partial result: "..tehERO[succ.ssfully..xpl....d.b..tl..d"
```

We can guess the message: **"the HERO successfully exploited bootloader"**!

This is a subtle hint about the flag content.

---

## 🔑 AES Key Extraction

### The Revelation

The "magic numbers" are not just debug markers... **they are part of the AES key!**

The 16-byte key starts at offset `0x40200b34`:

```
Offset    Hex (LE)      Bytes
0xB34     dec03713  →   13 37 c0 de
0xB38     0df0adba  →   ba ad f0 0d
0xB3C     42424242  →   42 42 42 42
0xB40     66778899  →   99 88 77 66
```

### Final AES Key

```
13 37 c0 de ba ad f0 0d 42 42 42 42 99 88 77 66
```

Or in hexadecimal: `1337c0debaadf00d4242424299887766`

---

## 🏆 Flag Decryption

### Decryption Script

```python
from Crypto.Cipher import AES

# Encrypted flag (displayed by the bootloader)
encrypted = bytes.fromhex(
    "CE04188B3AA1F39921E5ABBCB0BD7531"
    "BB723B6ECA66C3FEDCA81C587E858835"
    "0C1035DA0D1C58E6868FE8E46CFC7551"
)

# AES key extracted from 0x40200b34
key = bytes([
    0x13, 0x37, 0xc0, 0xde,  # 1337c0de (leet)
    0xba, 0xad, 0xf0, 0x0d,  # baadf00d (bad food)
    0x42, 0x42, 0x42, 0x42,  # BBBB
    0x99, 0x88, 0x77, 0x66   # encoded data
])

# AES-128 ECB decryption
cipher = AES.new(key, AES.MODE_ECB)
flag = cipher.decrypt(encrypted)

print(flag.decode().rstrip('\x00'))
```

### Result

```
Hero{SUCC3SSFULLY_3XPL0173D_B00TL04D3R}
```

---

## 🛠️ Scripts and Tools

### Tools Used

| Tool | Usage |
|------|-------|
| `binwalk` | Binary analysis |
| `strings` | String extraction |
| `netcat` | Service connection |
| `Python 3` | Analysis scripts |
| `pycryptodome` | AES decryption |

### Complete Solution Script

```python
#!/usr/bin/env python3
"""
HeroCTF Bootloader - Complete Solution
"""

from Crypto.Cipher import AES

def solve():
    # Challenge data
    encrypted_hex = (
        "CE04188B3AA1F39921E5ABBCB0BD7531"
        "BB723B6ECA66C3FEDCA81C587E858835"
        "0C1035DA0D1C58E6868FE8E46CFC7551"
    )
    
    # Key hidden in magic numbers @ 0x40200b34
    # 1337c0de + baadf00d + BBBB + data start
    key = bytes([
        0x13, 0x37, 0xc0, 0xde,
        0xba, 0xad, 0xf0, 0x0d,
        0x42, 0x42, 0x42, 0x42,
        0x99, 0x88, 0x77, 0x66
    ])
    
    encrypted = bytes.fromhex(encrypted_hex)
    cipher = AES.new(key, AES.MODE_ECB)
    flag = cipher.decrypt(encrypted)
    
    return flag.decode().rstrip('\x00')

if __name__ == "__main__":
    print(f"🚩 Flag: {solve()}")
```

---

## 🚩 Flag

```
Hero{SUCC3SSFULLY_3XPL0173D_B00TL04D3R}
```

---

## 📚 Lessons Learned

1. **Magic numbers can be significant** - What looks like debug values (`1337c0de`, `baadf00d`) can be part of the solution.

2. **Dynamic analysis complements static analysis** - Access to the U-Boot shell via the passphrase allowed us to dump memory and better understand the behavior.

3. **Clues are everywhere** - The hidden message ("successfully exploited bootloader") foreshadowed the flag content with leet speak style.

4. **Knowing U-Boot helps** - Understanding the `bootstopkeycrypt` mechanism and commands like `md`, `printenv`, `go` was essential.

---

<div align="center">

**Made with ☕ and 🔍 by Hash**

*HeroCTF 2025*

</div>
