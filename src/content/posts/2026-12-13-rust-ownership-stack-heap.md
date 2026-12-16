---
title: "Rust memory management explained with two lines of code"
pubDatetime: 2026-12-13T10:00:00Z
description: If you come from JavaScript, Python, Java or Go, Rust's ownership model can feel like a wall. Let's climb it slowly using only two innocent lines of code that read and trim a file. By the end you will know what lives on the stack, what lives on the heap, who owns what and why the borrow checker yells at you.
tags:
  - rust
  - tutorial
  - memory
---

If you come from JavaScript, Python, Java or Go you probably never thought too much about memory. You create objects, you use them and at some point a garbage collector cleans up after you. Then you open a Rust book, read the word _ownership_, you think you understand the concept (it's easy) but the compiler starts rejecting code that looks perfectly fine.

Don't worry, we all have been there.

In this post we are not going to read the whole Rust book. We are going to take **just two lines of code**, the kind of code you write in the first five minutes programming after your _Hello World!_ and dissect them until we understand what happens in memory:

```rust
let input = fs::read_to_string("./input").expect("File can't be read");
let input = String::from(input.trim());
```

Looks boring, right? It reads a file and removes the whitespaces at the beginning and end. But these two lines hide almost every important concept you need to start with Rust: stack, heap, ownership, moves, borrowing, slices, shadowing and drop.

Let's go step by step.

## First, a 2 minute refresher: stack vs heap

Your program has (mainly) two places to store data while it runs.

**The stack** is fast and simple. Every time you call a function a block of memory (a _frame_) is pushed with space for its local variables. When the function returns, that frame is popped and everything in it disappears. The catch: the compiler needs to know the **size of everything on the stack at compile time**. An `i32` is always 4 bytes, a `bool` is 1 byte, perfect.

**The heap** is the place for data whose size is unknown at compile time or that can grow: the contents of a file, a list that keeps receiving items, a user's name. You ask the allocator for "N bytes, please", it gives you back a **pointer** (an address) to that memory and someone has to give that memory back when it is no longer needed.

That last sentence is the whole problem of memory management:

- In **C** _you_ call `free()`. Forget it and you leak memory. Call it twice or use the memory after freeing it and you get a bug and a security hole.
- In **JavaScript, Python, Java, Go...** a **garbage collector** periodically looks for memory nobody uses and frees it. Safe and comfortable but it costs runtime work and you don't control _when_ it happens.
- In **Rust** there is no garbage collector and you don't call `free()`. Instead, the compiler knows **at compile time** exactly when every piece of heap memory must be released. And the mechanism that makes that possible is **ownership**.

## The three rules of ownership

Keep these three rules at hand, we will use them all along the post:

1. Each value in Rust has **an owner** (a variable).
2. There can only be **one owner at a time**.
3. When the owner goes **out of scope** the value is **dropped** (its memory is released).

That's it. Everything else is a consequence of these rules.

## Line 1: reading the file

```rust
let input = fs::read_to_string("./input").expect("File can't be read");
```

Let's split it into pieces.

### `fs::read_to_string` returns a `Result`

Reading a file can fail: the file may not exist, you may not have permissions, it may not be valid UTF-8... Rust doesn't have exceptions, so the function signature is:

```rust
pub fn read_to_string<P: AsRef<Path>>(path: P) -> io::Result<String>
```

It returns a `Result<String, io::Error>`, that is, an enum that is either `Ok(String)` with the contents or `Err(io::Error)` with the reason of the failure.

### `.expect(...)` unwraps it (or crashes)

`.expect("File can't be read")` says: _"if this is `Ok`, give me the `String` inside the `Ok(String)` and if it's `Err` stop the program (panic) with this message"_. It's fine for scripts and puzzles. In real applications you would rather handle the error with `match` or propagate it with the `?` operator.

Notice something subtle: `expect` **takes ownership of the `Result`** and **moves** the `String` out of it to us. The `Result` is consumed; it no longer exists. We will come back to the word _move_ in a moment.

### What does a `String` look like in memory?

Here is the first "aha" moment. A `String` is **not** just the text. A `String` is a small struct with three fields that lives **on the stack**:

- `ptr`: a pointer to the heap where the actual bytes are.
- `len`: how many bytes are currently used.
- `capacity`: how many bytes were reserved on the heap.

On a 64-bit machine that's 3 × 8 = **24 bytes on the stack**, always, no matter if the file has 10 bytes or 10 megabytes. The text itself lives **on the heap**.

Let's say our file contains `"  hello rust \n"` (two spaces, the words, a space and a newline, 14 bytes). After line 1 the memory looks like this:

```
        STACK                               HEAP
 ┌─────────────────────┐
 │ input (String)      │
 │  ptr  ──────────────┼──────►  ┌───┬───┬───┬───┬───┬───┬─── ─┬───┬───┐
 │  len      = 14      │         │ ␣ │ ␣ │ h │ e │ l │ l │ ... │ ␣ │\n │
 │  capacity = 14      │         └───┴───┴───┴───┴───┴───┴─── ─┴───┴───┘
 └─────────────────────┘
```

And according to rule 1, **`input` is the owner of that heap buffer**. When `input` goes out of scope, Rust will automatically free those 14 bytes. No `free()`, no garbage collector. The compiler simply inserts the cleanup code (called `drop`) at the right place.

## Interlude: what is a _move_?

Before line 2, let's see why rule 2 (_only one owner at a time_) matters. Look at this:

```rust
let a = String::from("hello");
let b = a;
println!("{a}");
```

In JavaScript, `b = a` would make both variables point to the same object. In Rust, this doesn't compile:

```
error[E0382]: borrow of moved value: `a`
  |
2 |     let a = String::from("hello");
  |         - move occurs because `a` has type `String`, which does not implement the `Copy` trait
3 |     let b = a;
  |             - value moved here
4 |     println!("{a}");
  |               ^^^ value borrowed here after move
```

What happened is that `let b = a;` copied the **24 bytes of the stack struct** (`ptr`, `len`, `capacity`) into `b` but it did **not** copy the heap data. For a moment both `a` and `b` point to the same buffer:

```
 a { ptr ─────┐ }
              ├──►  [h][e][l][l][o]
 b { ptr ─────┘ }
```

If both were owners at the end of the scope Rust would free that buffer **twice**, a classic C bug called _double free_. So Rust says: ownership was **moved** to `b` and `a` is no longer valid. You can't use it anymore. One owner, one `drop`, problem solved at compile time.

> A move is cheap: it only copies a few bytes on the stack. The heap data never moves.

If you really want two independent strings you must say so explicitly with `let b = a.clone();`, which allocates a new heap buffer and copies the bytes. Rust never hides expensive operations from you.

## Line 2: trimming the input

```rust
let input = String::from(input.trim());
```

Three things happen here, so let's read it from the inside out.

### `input.trim()` borrows, it doesn't copy

The signature of `trim` is (simplified):

```rust
pub fn trim(&self) -> &str
```

That `&self` means `trim` **borrows** the string: it can read it but it does not take ownership. The original `input` keeps being the owner.

And what does it return? A `&str` (similar to a reference in C) also called **string slice**. A slice is a _view_ into some existing text. It's another tiny struct on the stack with just two fields:

- `ptr`: pointer to where the view starts.
- `len`: how many bytes the view covers.

The magic is that `trim` **doesn't allocate anything and doesn't copy any byte**. It just calculates where the first non-whitespace character starts and where the last one ends, and returns a pointer into the **same heap buffer**:

```
        STACK                               HEAP
 ┌─────────────────────┐
 │ input (String)      │
 │  ptr  ──────────────┼──────►  ┌───┬───┬───┬───┬───┬───┬─── ─┬───┬───┐
 │  len      = 14      │         │ ␣ │ ␣ │ h │ e │ l │ l │ ... │ ␣ │\n │
 │  capacity = 14      │         └───┴───┴───┴───┴───┴───┴─── ─┴───┴───┘
 └─────────────────────┘                   ▲
 ┌─────────────────────┐                   │
 │ (temporary &str)    │                   │
 │  ptr  ──────────────┼───────────────────┘
 │  len  = 10          │   "hello rust"
 └─────────────────────┘
```

This is what Rust calls a **borrow** (or a **reference**). The slice doesn't own anything so when it disappears nothing is freed. And here comes the most important guarantee of the language:

> **A reference can never outlive the value it points to.**

The compiler (specifically the _borrow checker_) verifies that the owner `input` is alive for as long as the slice is used. If it couldn't prove that, it would refuse to compile. That's how Rust eliminates _dangling pointers_ (pointers to memory that was already freed) without a garbage collector.

### `String::from(...)` creates a new owned string

`String::from(&str)` takes that borrowed view and creates a **brand new `String`**: it asks the allocator for a new heap buffer, copies the 10 bytes of `"hello rust"` into it and returns a `String` that **owns** that new buffer.

```
        STACK                               HEAP
 ┌─────────────────────┐
 │ input #1 (String)   │
 │  ptr  ──────────────┼──────►  [␣][␣][h][e][l][l][o][␣][r][u][s][t][␣][\n]
 │  len = 14, cap = 14 │
 └─────────────────────┘
 ┌─────────────────────┐
 │ input #2 (String)   │
 │  ptr  ──────────────┼──────►  [h][e][l][l][o][␣][r][u][s][t]
 │  len = 10, cap = 10 │
 └─────────────────────┘
```

Now we have **two independent strings, with two independent owners and two heap buffers**. The temporary `&str` from `trim()` has already disappeared; it was only needed while copying.

### `let input = ...` again? That's shadowing

You may have noticed we declared `input` twice. That's not a reassignment (the variable isn't even `mut`), it's **shadowing**: we create a **new variable** that happens to have the same name and, from this line on, hides the previous one.

It's very idiomatic in Rust when you transform a value step by step and you don't care about the previous version anymore. You don't need to invent names like `raw_input`, `input_trimmed`, `input_final`...

But here is a detail that surprises many people: **shadowing does not drop the old value**. The first `input` is just hidden (you can't name it anymore), but it's still alive, owning its 14 bytes, until the end of the scope. Then Rust drops both variables in reverse order of declaration:

```rust
fn main() {
    let input = fs::read_to_string("./input").expect("File can't be read"); // heap buffer A allocated
    let input = String::from(input.trim());                                  // heap buffer B allocated

    // ... use input (buffer B) ...

} // <- end of scope: drop input #2 (free B), then drop input #1 (free A)
```

No leaks, no double frees and you didn't write a single line of cleanup code.

## "Wait, why not just keep the `&str`?"

Good question! This compiles perfectly:

```rust
let input = fs::read_to_string("./input").expect("File can't be read");
let input = input.trim(); // input is now a &str
```

It's even more efficient: no second allocation, no copy. The second `input` is a slice borrowing from the first one and since the first one lives until the end of the scope (remember, shadowing doesn't drop it) the borrow checker is happy.

So why would we use `String::from`? Because a `&str` is **tied to its owner**. Things change as soon as you try to move the data somewhere else. The classic example is putting this code inside a function:

```rust
fn read_input() -> &str {
    let input = fs::read_to_string("./input").expect("File can't be read");
    input.trim()
}
```

This does **not** compile:

```
error[E0106]: missing lifetime specifier
 --> src/main.rs:1:20
  |
1 | fn read_input() -> &str {
  |                    ^ expected named lifetime parameter
```

Think about it in terms of memory. `input` is a local variable that owns the heap buffer. When `read_input` returns `input` goes out of scope and **its buffer is freed**. If we returned a slice pointing into it the caller would receive a pointer to freed memory. In C that compiles and explodes at runtime (if you are lucky). In Rust it simply doesn't compile.

The fix is to return something that **owns** its data:

```rust
fn read_input() -> String {
    let input = fs::read_to_string("./input").expect("File can't be read");
    String::from(input.trim())
}
```

Now the new `String` is **moved** to the caller who becomes its new owner. And the original untrimmed `input`? It's dropped when the function ends.

So as a rule of thumb:

- Use **`&str`** (a borrow) when you just need to _look at_ some text that someone else owns.
- Use **`String`** (an owned value) when you need to _keep_ the text, return it, store it in a struct or send it somewhere else.

> By the way `input.trim().to_string()` and `input.trim().to_owned()` do exactly the same as `String::from(input.trim())`. Pick the one you like most.

## Bonus: borrowing has rules too

We have only used _shared_ (read-only) borrows (`&`). Rust also has _mutable_ borrows (`&mut`), and they follow one last rule:

> At any given time you can have **either** any number of shared references (`&T`) **or** exactly one mutable reference (`&mut T`). Never both.

For example, this doesn't compile:

```rust
let mut input = fs::read_to_string("./input").expect("File can't be read");
let trimmed = input.trim();   // shared borrow of input
input.push_str("more text");  // mutable borrow of input  <- error!
println!("{trimmed}");        // shared borrow still in use
```

Why is Rust so strict? Let's draw it. Before calling `push_str`, `trimmed` points **inside** the heap buffer of `input`:

```
        STACK                               HEAP
 ┌─────────────────────┐
 │ input (String)      │
 │  ptr  ──────────────┼──────►  [␣][␣][h][e][l][l][o][␣][r][u][s][t][␣][\n]
 │  len = 14, cap = 14 │                ▲
 └─────────────────────┘                │
 ┌─────────────────────┐                │
 │ trimmed (&str)      │                │
 │  ptr  ──────────────┼────────────────┘
 │  len = 10           │
 └─────────────────────┘
```

The buffer is full (`len` equals `capacity`), so there is no room for the 9 bytes of `"more text"`. `push_str` needs to allocate a bigger buffer, copy the bytes and **free the old one**. If Rust allowed it, the memory could end up like this:

```
        STACK                               HEAP
 ┌─────────────────────┐
 │ input (String)      │         new buffer
 │  ptr  ──────────────┼──────►  [␣][␣][h][e][l][l][o] ... [m][o][r][e] ...
 │  len = 23, cap = 28 │
 └─────────────────────┘         old buffer (freed!)
 ┌─────────────────────┐         [✗][✗][✗][✗][✗][✗][✗][✗][✗][✗][✗][✗][✗][✗]
 │ trimmed (&str)      │                ▲
 │  ptr  ──────────────┼────────────────┘  dangling pointer!
 │  len = 10           │
 └─────────────────────┘
```

`input` is fine because `push_str` updated its `ptr` but nobody told `trimmed` which still points to the freed memory. Other languages solve this with a garbage collector or by letting you shoot yourself in the foot. Rust detects it at compile time.

## Recap

Our two humble lines taught us quite a lot:

```rust
let input = fs::read_to_string("./input").expect("File can't be read");
let input = String::from(input.trim());
```

- A `String` is a small struct on the **stack** (`ptr`, `len`, `capacity`) that **owns** a buffer on the **heap**.
- `read_to_string` returns a `Result`; `expect` consumes it and **moves** the `String` out to us.
- Assigning an owned value to another variable **moves** it: only the stack struct is copied, and the old variable becomes invalid. That's how Rust avoids double frees.
- `trim()` **borrows** the string and returns a `&str`, a **slice** that points into the same heap buffer. Zero allocations, zero copies.
- A reference can **never outlive** its owner. The borrow checker enforces it at compile time, so no dangling pointers.
- `String::from(&str)` **allocates a new heap buffer** and copies the bytes, giving us a new independent owner.
- **Shadowing** creates a new variable with the same name; the old value is not dropped until the end of the scope.
- When an owner goes out of scope Rust **drops** its value automatically. No `free()` no garbage collector.

The first weeks with Rust you will fight the compiler a lot. That's normal. But every time it complains try to draw the stack and the heap like we did here and ask yourself two questions: _who owns this data?_ and _how long does it live?_ Most of the time the compiler is just protecting you from a bug you would have found much later in production.

Happy coding (and happy borrowing)!
