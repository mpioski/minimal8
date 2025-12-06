# minimal8
A 8 bit CPU written in Go


## Registers
| Register | Binary | Bit |
|:---------|:------:|:---:|
| A        |   00   |  8  |
| B        |   01   |  8  |
| C        |   10   |  8  |
| D        |   11   |  8  |

## Instructions
[OPCODE (4 bits)] [REG/SRC (2 bits)] [MODE/DEST (2 bits)]

| 4-bit Opcode | Mnemonic       | Bytes | Description                                   |
| ------------ | -------------- | ----- |-----------------------------------------------|
| `0000`       | `NOP`          | **1** | No operation                                  |
| `0001`       | `LDI Rn, imm`  | **2** | Load immediate value into register            |
| `0010`       | `LDR Rn, addr` | **2** | Load from memory into register                |
| `0011`       | `STR Rn, addr` | **2** | Store register into memory                    |
| `0100`       | `ADD Rn, imm`  | **2** | Add immediate to register                     |
| `0101`       | `ADD Rn, Rm`   | **1** | Add register to register                      |
| `0110`       | `JMP addr`     | **2** | Jump to address                               |
| `0111`       | `JZ Rn, addr`  | **2** | Jump if register is zero                      |
| `1000`       | `JNZ Rn, addr` | **2** | Jump if register is non-zero                  |
| `1001`       | `OUT Rn`       | **1** | Output register to MMIO                       |
| `1010`       | `IN Rn`        | **1** | Read input MMIO into register                 |
| `1011`       | `CMP Rn, imm`  | **2** | Compare register with immediate; update flags |
| `1100`       | `CMP Rn, Rm`   | **1** | Compare two registers; update flags           |

## Flags
**Z**ero, **C**arry, **N**egative, **O**verflow

## Addressing Mode

| Bits   |     Name      |
|--------|:-------------:|
| **00** |   Immediate   |
| **01** | Direct Memory |
| **10** |   Register    |
| **11** |     MMIO      |
