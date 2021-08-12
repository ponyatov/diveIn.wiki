# Intro
#Rust #diveIn

**Rust** is a new programming language which focuses on 
- **memory safety** (!),
- performance, and
- parallelization.

Rust first of all is a low-level language, some sort of classical C replacement, but not (maybe?) C++. If you fall for the aggressive rustaman's advertising, first be warned:
> **Rust is a low-level language**, so be ready to be stuck with memory allocations, and other strange concepts.

Also, yet another warning:
> **Rust has no OOP**, it has something close to it -- **Traits**, but there are no well-known mainstream concepts such as classes and inheritance. It's just a different OOP.

The lack of class-based OOP (especially inheritance) forced me to write this book, to share my thought about how programmers with dozens of experience years in mainstream languages can adopt Rust. I myself have a lot of years in programming as a hobby, mostly in Python, but also Java and touch to C++ (C with classes part only). So, when I tried to write code in [Nim](https://nim-lang.org/) and Rust, my brain exploded with misunderstanding.

Rust looks very good for use in tiny systems and embedded applications, such as microcontroller-based devices, automation, and IoT applications. It has no garbage collection and is angry strict with memory access and allocations, so you can develop in Rust for hard real-time systems. The current version of Rust has no support for bitfields (packed structs in C with bit groups), which is an important for embedded, but I think this feature will appear later when Rust will be massively adopted in this domain.

Another area of my interest in implementing computer languages, tiny interpreters, especially no-syntax "languages" works over AST-like data structures in memory (no text scripts and parsers at all). And Rust looks for me very interesting in this area, as an alternative to C/C++. You'll see a bit about it in the next chapters.

## Which areas are good for Rust?

Rust mostly is a system-level language, it is not good (but possible) for Web services, or enterprise information systems.

- tiny system tools
- compilers/interpreters
- OS development, embeded firmware, IoT
- database system implementations (cores)
- game engines
- cryptocurrency/blockchain internals
- high-load network services

If you want to use Rust for Web applications, be ready: it is good for rewriting MVPs and projects which already stabilized, and will not change every week. Also, you will be forced to use Rust in case of your project got under a really high load, but you can't invest in a larger backend infrastructure while staying on the same Python/Java/... stack. Maybe it is time to think about Erlang/Elixir/Phoenix stack, but Rust is a last resort (if you want to progress your projects fast without falling into details).
