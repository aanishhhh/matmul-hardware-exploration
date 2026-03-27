# matmul-hardware-exploration

# MatMul Hardware Exploration

## Why I made this

I started looking into hardware design for ML workloads and found that matrix multiplication (MatMul) is used almost everywhere (neural networks, etc.). So I made this small repo to understand how MatMul can actually be implemented in hardware.

---

## What is happening here?

Matrix multiplication is basically a bunch of multiply + add operations.

For example:
C[i][j] = sum of (A[i][k] * B[k][j])

In hardware, this means:
- multipliers
- adders
- and how you connect them

---

## What I explored

I read about a few different ways to design this:

### 1. Combinational
Everything happens in one go.
- fast
- but uses more hardware

### 2. Pipelined (MAC style)
Break the computation into steps.
- better timing
- more practical

### 3. Systolic arrays (just basic idea)
Used in ML accelerators.
- good data reuse
- scalable

I haven’t fully implemented all of these yet, but I tried to understand how they differ.

---

## Code

I wrote a simple 2x2 matrix multiplication in Verilog just to see how it looks at RTL level.
## Code

I wrote a simple 2x2 matrix multiplication module in Verilog just to understand how things connect at RTL level.

### Sample code

verilog
module matmul_2x2(
    input [7:0] a00, a01, a10, a11,
    input [7:0] b00, b01, b10, b11,
    output [15:0] c00, c01, c10, c11
);

assign c00 = (a00 * b00) + (a01 * b10);
assign c01 = (a00 * b01) + (a01 * b11);
assign c10 = (a10 * b00) + (a11 * b10);
assign c11 = (a10 * b01) + (a11 * b11);

endmodule
It’s very basic but helped me understand how multiply and accumulate works in hardware.
 

## What I learned

- Hardware design is more about trade-offs than just making things work
- Area vs speed is always a decision
- Even simple operations become complex when scaled

---

## Next things I want to try

- Make a pipelined version
- Try larger matrices
- Explore how tools like XLS generate hardware
- See how designs behave in OpenROAD (area/timing)

---

 Note

This is just my initial exploration while learning. Still figuring things out.
