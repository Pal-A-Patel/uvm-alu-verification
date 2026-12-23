# UVM Verification of an 8-bit ALU

**A full UVM testbench, built step by step, that tests 16 ALU operations and catches hidden bugs.**

The design under test (DUT) is an 8-bit ALU with 16 operations: add, subtract, multiply, divide, shifts, rotates, AND, OR, XOR, NOR, NAND, XNOR, greater-than and equal. The goal was to prove it works, and to find the bugs hidden in it.

## Result

17 test cases check every operation. The testbench flagged bugs in the **XNOR, NOR and NAND** logic operations (details in `doc/doc.txt`).

## How it was built

The testbench is built in phases, one UVM component at a time. Each phase has its own folder under `verification/`:

| Phase | Adds |
|---|---|
| 2 · Configuration | Interface, package and top-level testbench |
| 3 · Environment | UVM environment and agent |
| 4 · Sequencer | Transactions, sequences and the sequencer |
| 5 · Driver | Driver that sends stimulus to the ALU |
| 6 · Monitor | Monitor that captures the ALU's outputs |
| 7 · Scoreboard | Scoreboard that checks every result against the expected value |
| 9 · Test cases | 17 directed tests, one per feature |

## Run it

Needs ModelSim/Questa with UVM. From the `script/` folder:

```
csh run.csh              # run a single phase or test
csh regression_test.csh  # run all test cases
```

## Tools

SystemVerilog · UVM · ModelSim/Questa · C shell scripts

## Files

| Folder | What's inside |
|---|---|
| `dut/` | The ALU design under test |
| `verification/` | Testbench, one folder per phase |
| `script/` | Run and regression scripts, file lists and logs |
| `doc/doc.txt` | Design features, test case list and bugs found |
