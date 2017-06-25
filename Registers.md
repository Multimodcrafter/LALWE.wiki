# Registers in LALWE
The simulated CPU contains registers, just as a normal CPU. The amount, however, is reduced to a minimum and the registers are called and work slightly different than the ones in a real CPU. This is for the sake of simplicity in learning how registers work and are used. The registers and the values stored in them are displayed in the top right section of the CPU visualization, with the exception of the flag register.
## List of Registers
The LALWE CPU contains eleven registers. Their use and identifiers are listed here.
### Program counter (PC)
The value stored in the program counter register points to the next instruction to fetch. At the beginning of an execution cycle, the CPU fetches the instruction stored at the address contained in the PC register and increases the PC by two. At the end of an execution cycle, the CPU compares the PC and the datapointer. If the PC is greater or equal to the datapointer, the program is terminated.  
Code identifier: `pc`
### Accumulator
The accumulator is the main calculation register. For every operation that requires two operands, the accumulator represents the first operand and the argument represents the second operand. The result of such an operation is then again stored in the accumulator.  
Code identifier: `acc`
### In, Indirect 1 and Indirect 2
These three registers can be used as general purpose registers. The In and the Ind1 Registers are not used by the CPU at all which means you can use them however you like. Their intention, however, is as their names tell: Ind1 is meant to be used for manual address calculations and In is intended to hold input values temporarily, in case they can't be directly used in calculations. The Ind2 register can be used freely **unless** you use an indirect variant of a mnemonic (`ldi`, `addi`, `ori`, ...). In that case, the CPU stores the address of the actual value in this register (and thereby overwriting it's contents).  
Code identifiers: `in` `id1` `id2`

### OP-Code and Argument
The OP-Code and Argument registers are fairly straightforward: They hold the OP-Code and Argument of the current Instruction to be executed.  
Code identifiers: `opc` `arg`

### Data pointer, Stack pointer and Frame pointer
These three Registers contain the Addresses of their respective memory sections. The data pointer points to the first RAM-cell right after the end of the code section and is used to calculate the address of global variables. The data pointer should never be changed during the program unless you are very sure about what you are doing, since it will offset any instruction that doesn't use absolute values and could potentially lead to the execution of data. The stack pointer points to the top of the subroutine call-stack and prevents overriding local variables when calling a subroutine from within another subroutine. The frame pointer points to the center of the subroutine call frame. It is used to access local variables and the parameter values of a subroutine call.  
Code identifiers: `dpt` `spt` `fpt`

### Flag
The flag register is displayed beneath the ALU. Instead of showing a number (which would be quite confusing) it displays the value of the first five bits by turning on or off the red lights. Internally it's a register like all the others though. The flags should be self explanatory but here's a short explanation:
* Sign: True when the result is negative
* Parity: True when the amount of 1-bits in the result is odd
* Zero: True when the result is zero
* Overflow: True when the result is too big to fit in a 32-bit integer
* Carry: represents the 33-rd bit of the result

The flag register is only updated when the ALU performs a calculation and not if the accumulator's value changes by any other means.  
Code identifier: `fla`