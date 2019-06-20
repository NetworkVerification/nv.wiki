This page is meant to provide a comprehensive guide to the statements and expressions that can be written in NV. It is (obviously) not a formal grammar; its goal is to provide brief explanation about NV's syntax and capabilities. It omits definitions of the topology and the trans/merge/init functions, which can be found [[here|Structure-of-an-NV-Program]]. It also omits preprocessing, which can be found [[here|Including-NV-Files]].

# Statements
## Variable and Function declarations
Variables and functions may be declared using OCaml syntax:

       let x = e (* Assign variable x the value of the expression e *)
       let f arg1 ... argn = e (* Assign f a function value with arguments arg1 ... argn *)

## Type declarations
Users may declare custom types using the keyword `type`, e.g.

        type bool_opt = option[bool]

All record types must be declared before being used, but otherwise type declarations are useful purely as a convenience for the programmer.

# Base Types

## Booleans
The boolean type is `bool`. The two boolean values are `true` and `false`. NV supports the following operations involving booleans:
* And: `b1 && b2`
* Or: `b1 || b2`
* Not: `!b1`
* If: `if b1 then e1 else e2`. Here, `e1` and `e2` are arbitrary expressions with the same type.

## Integers
NV has separate types for different sizes of integer (measured in bits). For example, 5-bit integers and 16-bit integers have types `int5` and `int16`, respectively.

To support type inference, integer values must also be labeled with their size. This is done by appending 'u' to the value, followed by its size. For example, the 5-bit representation of the value 10 is written `10u5`, and the 16-bit representation is `10u16`. If the size annotation is left off, it is assumed to be 32 -- that is, the values `10` and `10u32` are identical.

NV supports the following integer operations. Each operator must be annotated with a size in the same way as values; also like values, omitted annotations are assumed to be size 32. Both operands must match the size of the operator.
* Addition: `10u5 +u5 11u5`
* Subtraction: (Not currently implemented)
* Comparison: `x <=u5 17u5`, etc. Supported comparisons are `<, <=, >, >=`.

## Nodes
NV has a separate type `tnode` for values which represent nodes in the network. Node values are written as integers with suffix 'n', for example, `0n` or `10n`. 

Node values may be compared using comparison operators with the 'n' suffix: e.g. `node <=n 17n`. The comparison simply compares the integers that represent the nodes. However, unlike integers, nodes cannot be added together (or subtracted). As a result, the only way to create a node value is to write it as a literal. It is an error to write a literal which does not correspond to an actual node, for example, writing `10n` in a network with 5 nodes.

## Edges
NV has a type `tedge` which represents edges in the network. Edge values are written as `<node>~<node>`; for example, `0n~1n`. The 'n' suffix may be omitted in this context, since it is unambiguous; hence it is also acceptable to simply write `0~1`.

As with nodes, it is an error to write an edge literal which does not correspond to an actual edge in the network. 

There is a built-in function `toEdge : tnode -> tnode -> option[tedge]` which, given two nodes, returns the edge corresponding to those nodes if it exists, or `None` otherwise.

# Compound types
## Options
NV supports option types, written as `option[<type>]`, where `<type>` is arbitrary. As in OCaml, the possible values are `Some v` and `None`, where `v` is a value of type `<type>`.

## Tuples

## Records

## Maps




