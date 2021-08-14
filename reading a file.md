# reading a file

Most data for computational and automation programs is provided in text files as the easiest and human-readable storage format.

```rust
let srcf = if argc > 1 { &argv[1] } else { "lib/init.f" };
let src  = std::fs::read_to_string(srcf).unwrap();
println!("{:?}", src);
```

Here you've got a whole file as a plain text string. Next step I almost never see in tutorials:

> you don't need a string, **you need parsed data** in variables and data structures, to next do something useful with it

So, even you are just starting to learn programming, for real practice use of Rust *you already must get the skill of syntax parser writing* right now.

```
\ system init
\ this is single line comment in FORTH language
\ prefixed with \

\ numbers
-01 +02.30 +5e-5 0xDeadBeef 0b1101
? \ print data stack
. \ clean data stack
? \ must be empty
```

As a sample, there is tiny text data was written in a form of [[FORTH]] language source code. FORTH is the most simple programming language that can ever be written. *Not ease of use, but ease to implement it yourself*. Here we see a few comments, a set of numbers in multiple forms (integer, floating-point, hex, and binary), and a few commands.

- FORTH reads an **input stream** by **words** delimited with spaces one by one and runs associated action on parsed element not looking forward in a source stream: there is a *parse-run-repeat loop*.
- All operations and data loads goes on a **data stack**
	- numbers and strings execute by pushing itself to the stack
	- non-numeric names (groups of arbitrary chars) are treated as addresses in an *associative array*: **vocabulary**
		- classical FORTH addresses low-level memory via integer numbers, but we can avoid it using symbolic addressing
	- name fetches the associated object from the vocabulary and executes this object in a chain
- executable objects such as low-level operations or user-defined functions
	- takes operands from the top of data stack,
	- do something with them, and
	- push results back on the stack

> To get the feel of how FORTH works, please take a side reading: the first chapter of [Starting FORTH](https://www.forth.com/starting-forth/) book is enough to follow. Don't stuck with it: FORTH is fun, but it's just a learning example.

Your program must
- read the source code string char by char
- join chars into groups called **tokens**,
- detect the type of every token, and
- run some Rust code depends on the token **type**, and its text **value**.

For the newbie programmer, it can be a complex task. Parsing is mostly a solved CS problem, but you can easily find some [thick books](https://www.amazon.com/Compilers-Principles-Techniques-Tools-2nd/dp/0321486811) about it, and suddenly forget about what is *your* task you are solving.

The more real way is using some tool or Rust library, which can take the **grammar** you provide and make some code for you which do the parsing in turn. This grammar is a set of rules, every which has two elements:
- **syntax** which describes how your data/code element looks like
- **semantics** in a form of Rust code, which processes the parsed element

The syntax for simple languages is mostly defined in a form of [[regular expression]]s.

```rust
// src/parser.rs
```
