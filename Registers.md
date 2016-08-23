# Registers in LALWE
The simulated CPU contains registers, just as a normal CPU. The amount, however, is reduced to a minimum and the registers are called and work slightly different than the ones in a real CPU. This is for the sake of simplicity in learning how registers work and are used. The registers and the values stored in them are displayed in the top right section of the CPU visualization, with the exception of the flag register.
## List of Registers
The LALWE CPU contains eleven registers. Their use and identifiers are listed here.
### Program counter (PC)
The value stored in the program counter register points to the next instruction to fetch. At the beginning of an execution cycle, the CPU fetches the instruction stored at the address contained in the PC register. At the end of an execution cycle, the CPU compares the PC and the datapointer. If the PC is greater or equal to the datapointer, the program is terminated.  
Code identifier: `pc`
### Accumulator
The accumulator is the main calculation register. For every operation that requires two operands, the accumulator represents the first operand and the argument represents the second operand. The result of such an operation is then again stored in the accumulator.  
Code identifier: `acc`
### In, Ind1 and Ind2
These three registers are used to load values from RAM or to temporarily store user input. Every value loaded with the `ld` command, is loaded into the In register. The number that the user enters when prompted by the `in` command, is loaded into the In register too. The Ind1 register is used when indirectly loading a value with the `ldi` command. When a value needs to be loaded indirectly, because the indirect variant of a mnemonic was used (e.g. `divi`), then the register Ind2 is used.  
Code identifiers: `in` `ind1` `ind2`
