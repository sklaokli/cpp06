# cpp06

42 Bangkok C++98 Module 06 — C++ casts (`static_cast`, `reinterpret_cast`, `dynamic_cast`) and runtime type identification.

## Exercises

| Exercise | Binary | Focus |
| :--- | :--- | :--- |
| `ex00/` | `test` | `ScalarConverter` converting literals across `char`, `int`, `float`, and `double` |
| `ex01/` | `test` | Pointer serialization (`uintptr_t`) via `reinterpret_cast` (`Serializer`, `Data`) |
| `ex02/` | `test` | Runtime type identification (`A`, `B`, `C` from `Base*`/`Base&`) via `dynamic_cast` |

## Build

```bash
cd ex00 && make && ./test 42.0f
```
