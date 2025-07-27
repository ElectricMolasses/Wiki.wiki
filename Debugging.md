# GDB

## Starting

You can attach `gdb` to an output file with something like:
```bash
gdb ./main.out
```

## Run

This will take you into `gdb`'s CLI.
From here, if you'd like to run the file you've attached to, you can simply type the `run` command:
```bash
(gdb) r[un]
```

To provide any arguments you simply add them after the run command:
```bash
(gdb) r[un] arg1 arg2
```

## Breakpoints

You can set breakpoints with the `break` command, followed by an identifier of where it should be set, for example:
```bash
(gdb) break *main # This sets a breakpoint at the `main` function
```

You can set relative breakpoints as well, like so:
```bash
(gdb) break *main + 51
```

These breakpoints will apply to all subsequent runs until removed.

We can then remove this like so:
```bash
(gdb) info b
 > Num     Type           Disp Enb Address    What
 >  1      breakpoint     keep y   0x004018c3 <main>
 >  2      breakpoint     keep y   0x004018F6 <main+51>
 (gdb) del break 1
```
`info b` will list all the breakpoints along with their `id`'s, which can then be used to remove them on demand.

Once the program has stopped at a breakpoint we can use `gdb` to get information about the current state. For example, if we want to see the state of the current registers while the application is paused, we could use:
```bash
gdb info reg[ister]
```
The full word `register` works as well, but `gdb` allows for the short form, `reg`.

## Logging

### Print

The `print` command can be used to get more specific information. For example, if we want to see the state of a single register:
```bash
(gdb) p[rint] $rax
> $1 = 93824992235913
(gdb) p[print] $rip
> $3 = (void (*)()) 0x555555555189 <main>
```

### Examine

The `examine` command can be used to specify the format that you want to display information in as well. `examine` will dereference the value that you give it:
```bash
(gdb) x/i $rip # E(x)amine an (i)nstruction at $rip
> 0x555555555189 <main>:       endbr64
```
As we can see, (void (*)()) was dereferenced. With this, we can then pass more detailed arguments to see more. We see the `<main>:` declaration on ...189, and if we want to see the instructions that follow we can prefix the number that we want `before` the `i`. For example:
```bash
(gdb) x/10i $rip
> 0x555555555189 <main>:       endbr64
> 0x55555555518d <main+4>:     push   rbp
> 0x55555555518e <main+5>:     mov    rbp,rsp
> 0x555555555191 <main+8>:     sub    rsp,0x20
> 0x555555555195 <main+12>:    mov    DWORD PTR [rbp-0x4],edi
> 0x555555555198 <main+15>:    mov    QWORD PTR [rbp-0x10],rsi
> 0x55555555519c <main+19>:    mov    QWORD PTR [rbp-0x18],rdx
> 0x5555555551a0 <main+23>:    cmp    DWORD PTR [rbp-0x4],0x1
> 0x5555555551a4 <main+27>:    jg     0x5555555551bc <main+51>
> 0x5555555551a6 <main+29>:
>  lea    rdi,[rip+0xe57]       # 0x555555556004
```

If we'd like to do something like view the top four quad words relative to the stack pointer, we could use examine like so:
```bash
(gdb) x/4gx $rsp # E(x)amine the next 4 (g)iant he(x)'s, starting at the (r)egister (s)tack (p)ointer
```

#### Flags

The format of `e(x)amine` is:

`x/<n><u><f> <address>`
- n: number of elements
- u: the unit size
- f: the display format

Examples:

- /gx: giant hex
- /d: signed numbers
- /u: unsigned numbers
- /a: address
- - Note that gdb will try to provide additional information here, such as `<__libc_start_main+243>` if it's able to determine the location in code

Print also accepts these flags, but since there's no automatic dereference we would need to leverage C style casting, which it supports, to do it manually. For example, the following two commands are equivalent:
```bash
(gdb) x/a $rsp
(gdb) p/a *(long *) $rsp
```

`gdb` will store anything that you (p)rint into a variable. It will show you this by prepending the line with `$#`, where `#` is the number for that variable. You could then print that previous variable with `printf "%lx", $5`, if we wanted to print the variable marked as `$5` as a `long hex`. This can be used to make it easier to understand the data you're currently examining, if you understand how the program is storing that data and what the intent is.

If we want to look at an entire function without already knowing how many instructions long that function is, we can use `disassemble`:
```bash
(gdb) disass[emble] main
> Dump of assembler code for function main:
> 0x555555555189 <+0>:         endbr64
> 0x555555555189 <+4>:         push   rbp
> 0x555555555189 <+5>:         mov    rbp,rsp
# ... Remainder of code
> End of assembler dump.
```

## Stepping

`si` will allow you to `step` into the instruction you're currently at.

`ni` will allow you to move to the `next` instruction in the program.

`finish` will run every instruction remaining in the current function. Once the function returns, control over each step will return to you.

`continue` will resume normal application flow until you reach the next breakpoint, or the program terminates.

For example, if you're on a line that makes a `call` to a particular function, and you press `ni`, you will run the entire function behind the scenes and move to the next line of code in your current "scope". If you press `si`, the debugger will move into the start of that function and allow you to step through its instructions one by one as well.

### Display

This will set what gets logged with each step instruction.
These instructions are cumulative, so if you run multiple, you will get the output of each on every step.

For example:
```bash
(gdb) display/a $rip
1: /a $rip = 0x555555555195 <main+12>
```
Now all following `si` or `ni` instructions will display the `$rip` in an address format so you can better track where in the program you are.

```bash
(gdb) display/4i *(long *) $rip
2: x/4i $rip
=> 0x555555555198 <main+15>:    mov    QWORD PTR [rbp-0x10],rsi
   0x55555555519c <main+19>:    mov    QWORD PTR [rbp-0x18],rdx
   0x5555555551a0 <main+23>:    cmp    DWORD PTR [rbp-0x4],0x1
   0x5555555551a4 <main+27>:    jg     0x5555555551bc <main+51>
```

## Debugger Variables

### Set

You can define your own variables for use in `gdb` with the `set` command.

Store the value in a register:
```bash
(gdb) set $my_var = $rdi
```

Store the value in memory:
```bash
(gdb) set $my_var = *(long *) $rsp
```

You're also able to override the application from the debugger, and manually set addresses and memory to what you want:
```bash
(gdb) set $rax = 0
```
This will actually zero out RAX.

We can, of course, use casting to set hex values into registers as well. Say we want to move the stack pointer:
```bash
(gdb) set *(long *) $rsp = 0x1337
```
Wow, so cool.

A potentially useful trick is to move the instruction pointer by hand:
```bash
(gdb) set $rip = *main + 51
```
Now the program will move to that offset in main, so we could potentially skip code we don't want to run for the purpose of testing.

## Scripting

These are written into `*.gdb` files and they are run with the `-x` flag that `gdb` provides. For example:
```bash
gdb -x my_script.gdb ./main.out
```

The scripts themselves take commands just as though you're using `gdb` yourself:
```gdb
b *main
run arg1
```

We can get into some more complex automation as well, such as:
```gdb
b *main
commands   # Everything in the command block will execute every time the above breakpoint is hit
  silent # Silence the default messaging, still show explicit print
  p/a $rip
  continue
end

run arg1
q
```

## Configuration

`gdb`'s default configuration location is `~/.gdbinit`.
This is simply a script that runs every command within every time gdb starts. Useful modifications here include setting the syntax for disassembly, as so:
```gdb
set disassembly-flavor intel
```