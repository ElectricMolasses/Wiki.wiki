## System V AMD64 ABI

### Calling convention

| Argument type                  | Registers                  |
| ------------------------------ | ---------------------------|
| Integer/pointer arguments 1-6  | RDI, RSI, RDX, RCX, R8, R9 |
| Floating point arguments 1-8   | XMM0 - XMM7                |
| Excess arguments               | Stack                      |
| Static chain pointer           | R10                        |


