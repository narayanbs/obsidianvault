#### Alignment 

* **Alignment Forward**

```c
uintptr_t align_forward_uintptr(uintptr_t ptr, uintptr_t align) {
  return (ptr + align - 1) & ~(align - 1);
}
```

* **Alignment to next boundary**

```c
size_t calc_padding_with_header(uintptr_t ptr, uintptr_t alignment, size_t header_size) {
  assert(is_power_of_two(alignment));

  uintptr_t modulo = ptr & (alignment - 1);
  size_t padding = (modulo != 0) ? alignment - modulo : 0;

  if (padding < header_size) {
    size_t needed_space = header_size - padding;
    padding += alignment * ((needed_space + alignment - 1) / alignment);
  }

  return padding;
}


```