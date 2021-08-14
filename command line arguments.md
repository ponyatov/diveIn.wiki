# command line arguments
#args #Rust  #diveIn 

- [Accepting Command Line Arguments](https://doc.rust-lang.org/book/ch12-01-accepting-command-line-arguments.html#accepting-command-line-arguments)

```rust
fn main() {
    // \ args
    let argv: Vec<String> = std::env::args().collect();
    let argc = argv.len();
    let srcf = if argc > 1 { &argv[1] } else { "lib/init.f" };
    let src  = std::fs::read_to_string(srcf).unwrap();
    println!("#{:?} {:?} -> {:?}", argc, argv, srcf);
    println!("{:?}", src);
    // / args
}
```

also: [[reading a file]]
