Ultimately all data you work with in assembly is binary. Sure, you can say that about higher level languages in programming as well, everything you deal with in Javascript is also binary underneath the layers of abstraction, but in assembly it's binary in a meaningful way.

You have all your usual operations, `ADD`, `SUB`, `MUL`, and `DIV`, but at this level they get cumbersome. Due to the number of actual operations required to multiply or divide a value, there are constraints to use certain registers to hold certain values rather than simply passing everything as arguments to the operation, and it forces you to bloat out your program a little bit, or consider that you'll be using them in advance and modify your approach when dealing with these.

Sometimes there's an easier way.

When doubling or dividing a value by two (Assuming the number is not odd, of course), we can cheat. Shifting all of the bits left or right will double or halve the value respectively. So, as an example, if I want to double a value in binary with `MUL`, I would need to do something like this:

```as
MOV rax, 7
MOV bl, 2

MUL bl
```

And that will double 7, storing 14 in rax. A little painful for something so simple, isn't it?

Alternatively:

```as
MOV rax, 7
SHL rax, 1
```

From this example we can see that `SHL reg, n`, will multiply the value by 2, `n` times. Therefore `SHL(reg, n) = reg * 2^n`