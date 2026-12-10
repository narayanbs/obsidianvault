`od` stands for Octal Dump. It is a Linux command used to display the contents of a file in different numerical representations, such as octal, decimal, hexadecimal, and ASCII.

It is particularly useful when working with binary files, where commands like `cat` may display unreadable characters.

## 1. Basic syntax

bash

```bash
od [options] filename
```

## 2. Common examples

Suppose `data.txt` contains the following integers written using `mmap()`:

c

```c
ptr[0] = 10;
ptr[1] = 20;
ptr[2] = 30;
```

You can inspect the file using:

| Command | Meaning |
| --- | --- |
| `od data.txt` | Displays contents in octal (default) |
| `od -t d4 data.txt` | Displays signed 4-byte decimal integers |
| `od -t x4 data.txt` | Displays 4-byte hexadecimal integers |
| `od -t c data.txt` | Displays characters |
| `od -t x1 data.txt` | Displays individual bytes in hexadecimal |

## 3. Understanding your command

bash

```bash
od -An -td4 data.txt
```

Let's break it down:

- `od`: Execute the octal dump utility.
- `-A n`: Do not display file offsets (addresses).
- `-t`: Specify the output format.
- `d`: Display signed decimal numbers.
- `4`: Read 4 bytes at a time.

Output:

text

```text
 10 20 30
```

## 4. Why is od useful when learning mmap()?

When you write integers using:

c

```c
int *ptr = mmap(...);

ptr[0] = 100;
ptr[1] = 200;
ptr[2] = 300;
```

These integers are stored as binary data, not as their textual representations.

For example:

- Textual `100` occupies 3 bytes (characters).
- Binary integer `100` typically occupies 4 bytes on common Linux systems.

`od` lets you inspect the actual binary representation stored in your file.

In short: `od` is like `cat`, but instead of treating the file as ordinary text, it lets you inspect the underlying bytes and interpret them in different formats.