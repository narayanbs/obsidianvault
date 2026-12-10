# MAP_SHARED vs MAP_PRIVATE

The main difference is in whether modifications to a memory mapping should be shared with other processes or kept private to the process.

- `MAP_SHARED`: Use it when you want changes made by one process to be visible to other processes.
- `MAP_PRIVATE`: Use it when you want a process to modify its own copy without affecting other processes or the original file.

Let's look at practical use cases.

## 1. Use cases of MAP\_SHARED

Shared modifications### Use case 1: Inter-process communication (IPC)

Suppose you have two processes:

- Process A produces data.
- Process B consumes data.

You can use `MAP_SHARED | MAP_ANONYMOUS` to create a shared memory region.

Inter Process Communication | Operating-Systems-Notes

[sachiniwt.github.io](<https://sachiniwt.github.io/Operating-Systems-Notes/6-Inter-Process-Communication.html?utm_source=chatgpt.com>)

Example:

c

```c
int *shared = mmap(
    NULL,
    sizeof(int),
    PROT_READ | PROT_WRITE,
    MAP_SHARED | MAP_ANONYMOUS,
    -1,
    0
);
```

Process A:

c

```c
*shared = 100;
```

Process B:

c

```c
printf("%d\n", *shared);
```

Process B can observe `100`.

Why use it?

- Fast IPC.
- Avoids copying data between processes.
- Useful for producer-consumer architectures.
- Useful for shared counters, queues, and buffers.

You still need synchronization mechanisms such as process-shared mutexes or semaphores.

### Use case 2: Memory-mapped file editing

Suppose you want to modify a large file.

Instead of repeatedly using `read()` and `write()`, you can map the file into memory.

c

```c
int fd = open("data.txt", O_RDWR);

char *ptr = mmap(
    NULL,
    4096,
    PROT_READ | PROT_WRITE,
    MAP_SHARED,
    fd,
    0
);

ptr[0] = 'H';

msync(ptr, 4096, MS_SYNC);
```

The modification is reflected in the underlying file.

Why use it?

- Efficient file access.
- Convenient random access.
- Useful for database storage engines and file-processing applications.
- Changes can be synchronized to the file.

### Use case 3: Shared data between multiple applications

Imagine multiple applications need access to a common data structure.

For example:

- A monitoring process updates system statistics.
- A dashboard process reads those statistics.
- Another process performs analysis.

A shared memory region can provide a common data area.

This avoids repeatedly serializing and transferring the same data.

## 2. Use cases of MAP\_PRIVATE

### Use case 1: Loading executable files

This is one of the most important real-world use cases.

When Linux executes a program, the ELF loader maps executable segments into the process's virtual address space.

These mappings are generally private mappings.


Why `MAP_PRIVATE`?

Imagine two processes execute the same program.

text

```text
Process A                 Process B
    |                         |
    v                         v
  Program                   Program
    |                         |
    +-----------+-------------+
                |
        Same executable file
```

Both processes can initially share physical pages containing executable code.

But suppose Process A modifies a writable memory page.

The kernel uses copy-on-write:

1. Initially, both processes can reference the same physical page.
2. Process A attempts to modify it.
3. A page fault occurs.
4. The kernel creates a private copy of the page.
5. Process A modifies its copy.
6. Process B continues using its original page.

Why use it?

- Multiple processes can execute the same program.
- Saves physical memory.
- Each process gets independent writable memory.
- Changes don't modify the executable file.

### Use case 2: Loading a file for read-only processing with private modifications

Suppose you want to load a configuration file and experiment with modifications without changing the original file.

c

```c
char *ptr = mmap(
    NULL,
    4096,
    PROT_READ | PROT_WRITE,
    MAP_PRIVATE,
    fd,
    0
);
```

Now:

c

```c
ptr[0] = 'X';
```

The modification is private to your process.

The original file remains unchanged.

Why use it?

- Testing modifications.
- Parsing files.
- Temporary in-memory modifications.
- Avoiding accidental modification of the original file.

### Use case 3: Copy-on-write after fork()

This is another important Linux use case.

Consider:

c

```c
int main()
{
    int *ptr = mmap(
        NULL,
        sizeof(int),
        PROT_READ | PROT_WRITE,
        MAP_PRIVATE | MAP_ANONYMOUS,
        -1,
        0
    );

    *ptr = 10;

    if (fork() == 0) {
        *ptr = 50;
        printf("Child: %d\n", *ptr);
    }
    else {
        wait(NULL);
        printf("Parent: %d\n", *ptr);
    }
}
```

Output:

text

```text
Child: 50
Parent: 10
```

Why?

Because `MAP_PRIVATE` ensures that modifications are private.

The child initially inherits the mapping, but when it writes to the page, copy-on-write creates a separate physical page.

## 3. MAP\_SHARED vs MAP\_PRIVATE: Practical comparison

| Scenario                          | Recommended mapping |
| --------------------------------- | ------------------- |
| Shared memory IPC                 | `MAP_SHARED`        |
| Producer-consumer buffer          | `MAP_SHARED`        |
| Shared counters between processes | `MAP_SHARED`        |
| Modifying a file through memory   | `MAP_SHARED`        |
| Loading executable segments       | `MAP_PRIVATE`       |
| Independent process memory        | `MAP_PRIVATE`       |
| Temporary file modifications      | `MAP_PRIVATE`       |
| Copy-on-write after fork          | `MAP_PRIVATE`       |

## 4. Interview question: Why does Linux use MAP\_PRIVATE for executable loading?

A good answer:

Linux uses `MAP_PRIVATE` for writable executable segments so that multiple processes can initially share physical pages while maintaining independent modifications. When a process writes to a shared page, copy-on-write creates a private copy. This saves memory and ensures that one process cannot modify another process's memory or the executable file through that mapping.

My recommendation for understanding this deeply: Study the relationship between `mmap()`, `fork()`, page tables, and copy-on-write. In particular, understand what happens to the PTE (Page Table Entry) when a process writes to a `MAP_PRIVATE` page. That's where the real Linux memory-management concepts come together.