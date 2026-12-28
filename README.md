8086 Assembly Language Operations (Project_Owais_24)

A collection of 16-bit x86 Assembly language programs built and tested using the emu8086 microprocessor emulator. This project demonstrates low-level arithmetic, logical operations, register manipulation, and DOS interrupt handling.

Project Structure

Download diagram SVG

Programs Overview


1. Addition & Subtraction (program1_add_sub.asm)

• Purpose: Performs basic arithmetic addition (ADD) and subtraction (SUB) using general-purpose 16-bit registers (AX, BX, CX, DX).
• Concepts Covered: Data segment initialization, immediate/register addressing modes, and flag register updates (CF, ZF, SF).

2. Multiplication & Division (program2_mul_div.asm)

• Purpose: Executes unsigned/signed multiplication (MUL/IMUL) and division (DIV/IDIV).
• Concepts Covered: Handling extended results across DX:AX register pairs, quotient/remainder separation, and overflow prevention.

3. Bitwise Logical Operations (program3_logic.asm)

• Purpose: Demonstrates low-level bit manipulation using AND, OR, XOR, and NOT instructions.
• Concepts Covered: Bit masking, clearing/setting specific bits, and register toggling.

Prerequisites & Setup

To assemble, emulate, and run these programs locally:
1. Install emu8086: Download and install the emu8086 Microprocessor Emulator on Windows.
2. Clone the Repository:bash
git clone https://github.com
Use code with caution.
3. Open a Source File:
	• Launch emu8086.
	• Click Open and select any .asm file from the Project_Owais_24 directory.
4. Compile & Run:
	• Click Emulate (or press F5) to assemble the code and open the emulator window.
	• Click Run to execute the program or Single Step to inspect register and flag changes line by line.

Documentation

Detailed explanations, algorithm steps, register states, and execution screenshots are included in both Project_Report.docx and Project_Report.pdf.

Author

• Muhammad Owais — BSCS Student, University of Layyah
