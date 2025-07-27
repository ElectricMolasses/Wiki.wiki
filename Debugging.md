# GDB

You can attach `gdb` to an output file with something like:
```bash
gdb ./main.out
```

This will take you into `gdb`'s CLI.
From here, if you'd like to run the file you've attached to, you can simply type the `run` command:
```bash
(gdb) run
```

To provide any arguments you simply add them after the run command:
```bash
(gdb) run arg1 arg2
```

You can set breakpoints with the `break` command, followed by an identifier of where it should be set, for example:
```bash
(gdb) break *main # This sets a breakpoint at the `main` function
```
These breakpoints will apply to all subsequent runs until removed.

We can then remove this like so:
```bash
(gdb) info b
 > Num     Type           Disp Enb Address    What
 >  1      breakpoint     keep y   0x004018c3 in *main at main.c: 25
 (gdb) del 1
```
`info b` will list all the breakpoints along with their `id`'s, which can then be used to remove them on demand.

Once the program has stopped at a breakpoint we can use `gdb` to get information about the current state. For example, if we want to see the state of the current registers while the application is paused, we could use:
```bash
gdb info reg[ister]
```
The full word `register` works as well, but `gdb` allows for the short form, `reg`.

The `print` command can be used to get more specific information. For example, if we want to see the state of a single register:
```bash
(gdb) p[rint] $rax
> $1 = 93824992235913
(gdb) p[print] $rip
> $3 = (void (*)()) 0x555555555189 <main>
```