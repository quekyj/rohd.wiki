
Some useful questions on ROHD.

## Question 1

Is ROHD only support logic data type? In System Verilog, there are other data types such as `reg`, `wire`, `integer`, `real`, `time`, `realtime`, `bit`, `byte`, `shortint`, `int`, `longint`, `shortreal` and `tri`.

**Answer**

As of current, ROHD does not support variables other than logic. There's no need wire, or reg in SystemVerilog (or ROHD). ROHD doesn't support tristate, inout, etc. (yet), though it's feasible to add it.

## Question 2

How to create packed/unpacked port? There are some examples in System Verilog where you can create multidimensional ports as below:

```
input bit inbitA,
output bit outbitA,   

input byte inbyteA,
output byte outbyteA,   

input logic inlogicA,
output logic outlogicA,   

input logic [15:0] in16logicA,
output logic [15:0] out16logicA,   

input logic [3:0][2:0] in2DA,
output logic [3:0][2:0] out2DA,   

input logic [1:0][3:0][2:0] inMDA,
output logic [1:0][3:0][2:0] outMDA,   

input logic [2:0] inMDAUP [1:0][3:0],
output logic [2:0] outMDAUP [1:0][3:0],
```

**Answer**

Multi-dimensional signals are not supported (yet) in ROHD, though you can create Dart `List<Logic>`s of signals, or `List<List<List<Logic>...>>>` s for many dimensions.  This enables all the built-in Dart list and iterable operations on collections of signals.  It's a limitation for connecting to port lists already written in systemverilog though, so support will be added eventually.

## Question 3

Does ROHD support `[WIDTH-1:0]` initialization, where you override the WIDTH parameter to 1?

**Answer**

ROHD actually even supports 0-width signals, which you can't do in SystemVerilog, and will just omit those signals with 0 width when generating SV.  Yes, there's no need to support [0:0] instead of just [0].

## Question 4

What is the maximum number of `BigInt` in ROHD can support? 

**Answer**

The underlying implementation in ROHD for large `LogicValues` uses Dart's `BigInt` implementation (with some extra magic for X and Z).  Dart `BigInt`'s can be really big, as big as your computer can handle.

> Big integers are signed and can have an arbitrary number of significant digits, only limited by memory.

https://api.flutter.dev/flutter/dart-core/BigInt-class.html
