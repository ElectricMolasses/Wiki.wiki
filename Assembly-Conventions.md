## System V AMD64 ABI

### Calling convention

| Argument type                  | Registers                  |
| ------------------------------ | ---------------------------|
| Integer/pointer arguments 1-6  | RDI, RSI, RDX, RCX, R8, R9 |
| Floating point arguments 1-8   | XMM0 - XMM7                |
| Excess arguments               | Stack                      |
| Static chain pointer           | R10                        |


## Intel ABI

### Register Preservation

#### Volatile

`EAX`, `ECX`, and `EDX` are by convention considered volatile registers. When conforming to convention you can nuke or garble these registers all you want without considering how they may affect  the rest of the system.

With that under consideration, if you are calling another function from your own and you want to preserve these values, it is your responsibility to move them elsewhere.

#### Non-Volatile

All other registers are by convention non-volatile, and any values stored in them must be preserved across function calls. 

For example, if `R8` contains `0xb8`, and in your function you leverage `R8` to store your own value, the previous value of `R8` MUST be returned to the register before your function returns, lest you cause unintended side effects for the rest of the program.