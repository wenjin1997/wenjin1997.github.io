---
layout:     post

title: "Programming Rust"
description: "My reading notes on Programming Rust."
author: "Jade Xie"
date:         2022-07-05
published:    2022-07-05
tags:
     - Rust
     - Notes

categories:   [ Tech ]
URL:          "2022/07/05/Programming-Rust/"
---

These are my notes from reading *Programming Rust*.

## Chapter 3. Fundamental Types

* Rust supports type inference.
* Functions can be generic.

Rust types

| Type                                    | Description                     |
| --------------------------------------- | ------------------------------- |
| i8,i16,i32,i64,i128,u8,u16,u32,u64,u128 |                                 |
| isize,usize                             |                                 |
| f32,f64                                 |                                 |
| bool                                    |                                 |
| char                                    |                                 |
| (char, u8, i32)                         | Divisions                            |
| ()                                      |                                 |
| `struct S { x: f32, y:f32 }`            | Structure                          |
| `struct T (i32, char);`                 | Tuple-like struct               |
| `struct E;`                             | Unit-like struct; has no fields |
| `enum Attend { OnTime, Late(u32) }`     |                                 |
| `Box<Attend>`                           |                                 |
| &i32,&mut i32                           |                                 |
| String                                  |                                 |
| &str                                    |                                 |
| [f64; 4], [u8; 256]                     |                                 |
| `Vec<f64>`                              |                                 |
| &[u8], &mut [u8]                        |                                 |
| Option<&str>                            |                                 |
| Result<u64, Error>                      |                                 |
| &dyn Any, &mut dyn Read                 |                                 |
| fn(&str) -> bool                        |                                 |
| (Clousure types have no written form)   | Clousure                        |

### Fixed-Width Numerical Types

If you need some of the values expressed by any precision, you can view the *num* package.

#### Integer Types

Unlike C and C++, Rust sees characters as a different type of value, a char not u8 or u32 (although the characters are 32 bits long).

Rust requires that the index of the array must be a value of the usize type.

In Rust integers, a suffix can be used to indicate their type, such as `42u8`. If a specific type of integer is not specified, Rust will store the value in a given type, pass to the desired parameter of the function, compare another value with a particular type, and finally, if there are multiple possibilities, `i32` is one, the `i32` type is defaulted, otherwise it will be wrong.

Prefix `0x`, `0o` and `0b` means hexadecimal, octadecimal and binary.

In order to indicate a longer number more clearly, the number can also be underlined, e. g. `4_294_967_295`. Numbers with prefixes and suffixes can still be underlined.

Although the numbers and characters in Rust are different types, **bytes** (*byte characters*) is also provided, i.e. the u8 numeric volume: `b'X'` is the ASCII encoded character `X`, which is a u8 value. For example, because the ASCII code for character A is 65, the `b'A'` equals `65u8`. The byte dimension can only appear in the ASCII code character.

Characters for special ACSII encoding

| Character | Byte literal |
| --------- | ------------ |
| Single quotation marks    | `b'\''`      |
| Backslash    | `b'\\'`      |
| Line Break      | `b'\n'`      |
| Back to the car.      | `b'\r'`      |
| Tabs    | `b'\t'`      |

Some ASCII encoded characters can be expressed on hexadecimal, which makes them easier to read. For example, `b'\x1b'`.

Converts between integer types can be used as `as` operators. For example, `10_i8 as u16`.

Some methods for integer numbers see [std::i32](https://rustwiki.org/zh-CN/std/primitive.i32.html#).

```rust
assert_eq!(2_u16.pow(4), 16);
assert_eq!((-4_i32).abs(), 4);
assert_eq!(0b101101_u8.count_ones(), 4);
```

Look at this code down here.

```rust
println!("{}", (-4).abs());
```

There is no type of value given here, is there a default `i32`? But it's wrong:

```text
error: can't call method `abs` on ambiguous numeric type `{integer}`
```

Why? Because Rust wanted to know clearly the integer type of a value before calling a type of its own. The default value for i32 is only for cases where the type is still unclear after all methods of calling have been resolved, and it is too late here, so it's wrong. In other words, I'm going to call the `abs()` method here, and this is when I have to determine the type, and I have to wait to deduce the default type. The solution is wrong.

```rust
println!("{}", (-4_i32).abs());
println!("{}", i32::abs(-4));
```

Note **The method is called before the one dollar prefix.**, so be careful when dealing with negative numbers. For example, `-4_i32.abs()`, without brackets, the function `4_i32.abs()` will be called first, then the negative number will be taken, and the final result will be 4.

#### Checked, Wrapping, Saturating, and Overflowing Arithmetic

In Debug mode, errors are reported if the integer number operation spills over. But *wraps* when publishing mode construction.

> In a release build, the operation *wraps around*: it produces the value equivalent to the mathematically correct result modulo the range of the value. (In neither case is overflow undefined behavior, as it is in C and C++.)

That's by default, and if that's not what you want, you can call some methods, mainly four categories.

* ***Checked*** operations return an Option of the result: Some(v) if the mathematically correct result can be represented as a value of that type, or None if it cannot.
* ***Wrapping*** operations return the value equivalent to the mathematically correct result modulo the range of the value.
* ***Saturating*** operations return the representable value that is closest to the mathematically correct result. In other words, the result is “clamped” to the maximum and minimum values the type can represent.
* ***Overflowing*** operations return a tuple (result, overflowed), where result is what the wrapping version of the function would return, and overflowed is a bool indicating whether an overflow occurred.

| Operation           | Name suffix | Example                               |
| ------------------- | ----------- | ------------------------------------- |
| Addition            | add         | 100_i8.checked_add(27) == Some(127)   |
| Subtraction         | sub         | 10_u8.checked_sub(11) == None         |
| Multiplication      | mul         | 128_u8.saturating_mul(3) == 255       |
| Division            | div         | 64_u16.wrapping_div(8) == 8           |
| Remainder           | rem         | (-32768_i16).wrapping_rem(-1) == 0    |
| Negation            | neg         | (-128_i8).checked_neg() == None       |
| Absolute value      | abs         | (-32768_i16).wrapping_abs() == -32768 |
| Exponentiation      | pow         | 3_u8.checked_pow(4) == Some(81)       |
| Bitwise left shift  | shl         | 10_u32.wrapping_shl(34) == 40         |
| Bitwise right shift | shr         | 40_u64.wrapping_shr(66) == 10         |

#### Floating-Point Types

![img](/img/2022-07-05-Programming-Rust/programming-rust-floating-point.png)

An index or type suffix contains at least one fraction after the integer part, which is distinguished from the whole digital face. The `5.` integer part is followed by only one decimal point and is also a valid floating point constant.

The default type of floating point number is f64.

For the purposes of type extrapolation, no mutual extrapolation is made between the whole number in Rust and the floating point number.

f32 and f64 have special values such as `INFINITY`, `NEG_INFINITY`, `NAN` (that not-a-number value), `MIN` and `MAX`.

[std::f32](https://rustwiki.org/zh-CN/std/primitive.f32.html) and [std::f64](https://rustwiki.org/zh-CN/std/primitive.f64.html) provide many methods.

[std::f32::consts](https://rustwiki.org/zh-CN/std/f32/consts/index.html) and [std::f64::consts](https://rustwiki.org/zh-CN/std/f64/consts/index.html) provide some mathematical constants.

Rust is a hidden conversion without a value, so if the type of parameter and the type of parameter for the function that is imported is not consistent, it does not occur here, and therefore it is reported that the conversion is only visible with the `as` operator.

### The bool Type

In Rust, the value of the Bool type is true and false.

Rust is very strict in the context in which a Boolean value is requested. Control structures `if` and `while` require a Bool expression, and short-circuit logic operators `&&` and `||` require a Bool form. `if x!= 0 { ... }` must be written in this way, not simply `if x { ... }`.

Rust can convert the bool value to a number using the ass operator, but it cannot be converted to a bool value in turn.

```rust
assert_eq!(false as i32, 0);
assert_eq!(true as i32, 1);
```

Although only one person can mean the bool value, Rust bottom store the bool value by one whole byte so that you can create a pointer to point at it.

### Characters

char type for a single Unicode character, 32 bits.

Characters can be expressed as hexadecimals or `\u{}`.

* Hexadecimals can be used if the character is coded within ASCII. For example, `'\xHH'`.
* You can also use `\u{}` to indicate any Unicode encoded character. For example, `'\u{HHHHHH}'`.

Characters must be in the range of valid Unicode code points.

There is no hidden conversion between char and other types. Of course, as an operator can convert the char type to an integer type, and if the type is less than 32 bits, cut it off. On the contrary, only the u8 type can be converted to the char type with ass operator. It is also natural that Rust should be reliable, and other numerical types may be invalid characters when converted to char type. However, `std::char::from_u32` can convert any u32 type, and `Option<char>` returns.

[char(primitive type)](https://rustwiki.org/zh-CN/std/primitive.char.html) documents have relevant methods.

### Tuples

bar groups can combine different types of values and can be used in functions that return multiple different types of values.

With `a.0` you can get specific elements.

The index of the array must be constant, not variable, like `t[i]` or `t.i`, which is wrong.

The values that correspond to the array can be matched in a mode. It is useful to return multiple values with a given variable value or function. Use a metagroup to indicate that the variables are clear, such as width and height, and can be placed together in one group, with a clearer semantic definition.

unit type `()` can be used for the return type of function, which means nothing is returned.

A comma can be added at the end of a given group, and it is easy to see that the list removes or adds elements. If it is a single value, the `("lonely hearts",)` is clearer than the `("lonely hearts")`, and it is judged to be a cell, not a bracketed expression.

### Pointer Types

#### References

`&x` produced a reference to `x`, which was borrowed from `x` in Rust's terminology.

In Rust, references are always not empty. Rust tracks ownership and lifetime values, and during the compilation period it checks the suspension pointer, releases twice and errors in the pointer are invalid.

* & T: Unchangeable shared references
* &mut T: Variable monopolistic references

Considers non-variable and variable references as individual readers and multiple readers.

#### Boxes

The type of pointer used for stack distribution.

```rust
let t = (12, "eggs");
let b = Box::new(t); // 在堆上分配内存，类型为 Box<(i32, &str)>
```

#### Raw Pointers

* *const T
* *mut T

The original pointer can only be quoted in unsafe blocks.

### Arrays, Vectors, and Slices

There are three types of data that represent a continuous piece of memory.

* `[T; N]` is the array. The length of the array must be determined during the compilation period.
* `Vec<T>` is the vector of the T-type. Dynamically distributed, the elements are stored on a stack.
* `&[T]` and `&mut [T]` are shared slices or variable slices called T. Slices can be seen as a fat pointer, pointing to the first element and containing the number of elements that can be accessed.

Some methods:

* `v.len()` returns the number of elements.
* `v[i]` indicates the i element of v, note that the index i must be of the uize type. Rust always checks if i is not in a valid range.

#### Arrays

Generate arrays directly in square brackets, or [T; N] generate arrays, and Rust does not provide an uninitiated array.

The length of an array must be determined at the time of compilation, not using variables such as `[true; n]`. This is wrong. If you want to get the length of an array during running, you should use a vector.

When calling some arrays, Rust secretly converts the reference to an array to a slice, so that any slice method can be used directly on one array.

```rust
let mut chaos = [3, 5, 4, 1, 2];
chaos.sort(); // 这里隐式地转换为 &mut [i32]，调用了切片的 sort 方法
assert_eq!(chaos, [1, 2, 3, 4, 5]);
```

In this regard, [Official documents](https://rustwiki.org/zh-CN/std/primitive.array.html) That's what I'm saying.

> The array is forced to convert to `slices ([T]) `, so you can call the slice method on the array. In fact, this provides most APIs for processing arrays. Slices are dynamic in size and do not force the conversion of arrays.

#### Vectors

The containers distributed on the pile.

`vec!` or `Vec::new()` can be used to generate new vectors.

Dynamically add elements:

```rust
let mut primes = vec![2, 3, 5, 7];
primes.push(11);
```

Could create vector:

```rust
fn new_pixel_buffer(rows: usize, cols: usize) -> Vec<u8> {
  vec![0; rows * cols]
}
```

Interpret structure:

```rust
let v: Vec<i32> = (0..5).collect(); // 这里必须指定 v 的类型，因为 collect 方法有很多种
assert_eq!(v, [0, 1, 2, 3, 4]);
```

Like arrays, vectors are secretly converted to slice types when some methods are called.

An `Vec<T>` contains three values: the pointer for a stack of buffer which is created and owned by `Vec<T>`; the capacity in the buffer; the number of the elements, i.e. the length.

Know the vector's capacity, you can create it with `Vec::with_capacity`. Increase efficiency and reduce redistribution space.

The `capacity` method returns the capacity of the vector when it does not need to be redistributed.

Some methods:

* insert
* remove
* pop

You can use for an iterative on the vector.

#### Slices

Slice, direct to the quoted data, as a fat pointer, point to the first element, and include the pen.

### String Types

#### String Literals

String field is in double quotes.

```rust
// 空格和换行照样输出
println!("In the room the women come and go,
  Singing of Mount Abora");

// 去掉换行
println!("It was a bright, cold day in April, and \
      there were four of us—\
      more or less.")

// raw strings
let default_win_install_path = r"C:\Program Files\Gorillas"; 
let pattern = Regex::new(r"\d+(\.\d+)*");

// 包含双引号
println!(r###"
      This raw string started with 'r###"'.
      Therefore it does not end until we reach a quote mark ('"')
      followed immediately by three pound signs ('###'):
"###);
```

#### Byte Strings

With a b prefix is a byte node.

```rust
let method = b"GET"; // &[u8; 3] 类型
assert_eq!(method, &[b'G', b'E', b'T']);
```

#### Strings in Memory

Memory is stored with UTF-8 encoding.

```rust
let noodles = "noodles".to_string(); // String 底层是 Vec<u8>
let oodles = &noodles[1..]; // &str
let poodles = "ಠ_ಠ"; // &str
```

Memory layout:

![img](/img/2022-07-05-Programming-Rust/rust-programming-string.png)

#### String

`&str` is like `&[T]`, while `String` is like `Vec<T>`.

Start:

```rust
// to_string 方法
let error_message = "too many pets".to_string();

// format!
assert_eq!(format!("{}°{:02}′{:02}′′N", 24, 5, 23),
                     "24°05′23′′N".to_string());

// 数组、向量的 concat、join 方法
let bits = vec!["veni", "vidi", "vici"]; 
assert_eq!(bits.concat(), "venividivici"); 
assert_eq!(bits.join(", "), "veni, vidi, vici");
```

#### Using Strings

Strings support the == and != operators. Two strings are equal if they contain the same characters in the same order (regardless of whether they point to the same location in memory).

#### Other String-Like Types

* Stick to **String** and **&str** for Unicode text.
* When working with filenames, use **std::path::PathBuf** and **&Path** instead.
* When working with binary data that isn’t UTF-8 encoded at all, use **`Vec<u8>`** and **&[u8]**.
* When working with environment variable names and command-line arguments in the native form presented by the operating system, use **OsString** and **&OsStr**.
* When interoperating with C libraries that use null-terminated strings, use **std::ffi::CString** and **&CStr**.

### Type Aliases

Type alias `type`:

```rust
type Bytes = Vec<u8>;
```

## Chapter 4. Ownership and Moves

Manage memory, with the desired effect:

* When we choose a time, the memory can be released in time.
* After the memory is released, there's no pointer to it.

Current memory management programme:

* GC, Garbage Recycling. Solved the problem of the pin, but there will be a world stoppage when we expect the memory to be released.
* It has complete control over memory, such as C and C++. But it is demanding for programmers, and sometimes mistakes can be made when inappropriately used.

The secret weapon is a restriction on your program's use of the pointer. These restrictions will be safe, but they will not lose their freedom.

> Rust’s radical wager, the claim on which it stakes its success and that forms the root of the language, is that **even with these restrictions in place, you’ll find the language more than flexible enough for almost every task and that the benefits**—the elimination of broad classes of memory management and concurrency bugs—will justify the adaptations you’ll need to make to your style. The authors of this book are bullish on Rust exactly because of our extensive experience with C and C++. For us, Rust’s deal is a no-brainer.

### Ownership

In Rust, the concept of ownership is built in the language and will be enforced through a compiler check. Each value has one owner, who determines its lifetime. When the owner is released, the value it has is also released.

```rust
{
  let point = Box::new((0.625, 0.5)); // point allocated here 
  let label = format!("{:?}", point); // label allocated here , 这里返回 String
  assert_eq!(label, "(0.625, 0.5)");
}									  // both dropped here
```

Memory layout:

![image-20220709110854213](/img/2022-07-05-Programming-Rust/rust-programming-fig4-3.png)

Like a variable will have its values, the structure will have its fields, the arrays, the arrays and the elements.

Let's see another complex example:

```rust
struct Person { name: String, birth: i32 }

let mut composers = Vec::new();
composers.push(Person { name: "Palestrina".to_string(),
                        birth: 1525 });
composers.push(Person { name: "Dowland".to_string(),
                        birth: 1563 });
composers.push(Person { name: "Lully".to_string(),
												birth: 1632 }); 
for composer in &composers {
		println!("{}, born {}", composer.name, composer.birth);
}
```

Memory layout:

![image-20220709111433484](/img/2022-07-05-Programming-Rust/image-20220709111433484.png)

Each value has a separate owner, who can easily decide when to drop it. But a separate value may have many other values, such as vectors in this example. The owner and the value they have will form an **Tree**. It is a variable at the root of each tree, and the whole tree will follow when it is out of range.

Rust usually does not obviously drop its value, but by leaving the variable's field, removing one element from the vector, or something.

How does Rust achieve flexibility under these strict constraints? Some of the ways are outlined below:

* You can **move** values from one owner to another. This allows you to build, rearrange, and tear down the tree.
* Very simple types like integers, floating-point numbers, and characters are excused from the ownership rules. These are called **Copy** types.
* The standard library provides the reference-counted pointer types **Rc** and **Arc**, which allow values to have multiple owners, under some restrictions.
* You can “**borrow a reference**” to a value; references are non-owning pointers, with limited lifetimes.

### Moves

In Rust, for most types, operations like assigning a value to a variable, passing it to a function, or returning it from a function don’t copy the value: they *move* it. **The source** relinquishes ownership of the value to the destination and **becomes uninitialized**; the destination now controls the value’s lifetime. Rust programs build up and tear down complex structures one value at a time, one move at a time.

Look at the variable values in Python.

```python
s = ['udon', 'ramen', 'soba'] 
t=s
u=s
```

_Other Organiser

![image-20220709132630820](/img/2022-07-05-Programming-Rust/image-20220709132630820.png)

Memory layout after code execution:

![image-20220709131847520](/img/2022-07-05-Programming-Rust/image-20220709131847520.png)

Python has copied the pointer from s into t and u and updated the list’s reference count to 3. Assignment in Python is cheap, but because it creates a new reference to the object, we must maintain reference counts to know when we can free the value.

Let's see what happens in the C++:

```c++
using namespace std;
vector<string> s = { "udon", "ramen", "soba" }; 
vector<string> t = s;
vector<string> u = s;
```

Started Memory Layout

![image-20220709132451059](/img/2022-07-05-Programming-Rust/image-20220709132451059.png)

Memory layout after code execution:

![image-20220709132539575](/img/2022-07-05-Programming-Rust/image-20220709132539575.png)

Depending on the values involved, assignment in C++ can consume unbounded amounts of memory and processor time. The advantage, however, is that it’s easy for the program to decide when to free all this memory: when the variables go out of scope, everything allocated here gets cleaned up automatically.

Realization in Rust:

```rust
let s = vec!["udon".to_string(), "ramen".to_string(), "soba".to_string()]; 
let t = s;
let u = s;
```

_Other Organiser

![image-20220709132918760](/img/2022-07-05-Programming-Rust/image-20220709132918760.png)

After `let t = s;`, the ownership moves to t.

![image-20220709133027720](/img/2022-07-05-Programming-Rust/image-20220709133027720.png)

This is when s becomes uninitiated, and the `let u = s;` execution is wrong because the uninitiated variable is used.

Consider the consequences of Rust’s use of a move here. Like Python, the assignment is cheap: the program simply moves the three-word header of the vector from one spot to another. But like C++, ownership is always clear: the program doesn’t need reference counting or garbage collection to know when to free the vector elements and string contents.

If you want to achieve a citation like Python, you can use Rc and Arc, and if you want a deep copy like C++, you can call the cline() method visibly.

#### More Operations That Move

It's just that there's a lot of stuff going on here.

* To pass parameters to a function, ownership will be given to parameters
* Returns a value from a function that will give ownership to the caller
* Creates a meta-group that gives value ownership to a meta-set

Moving values around like this may sound inefficient, but there are two things to keep in mind. First, the moves always apply to the value proper, not the heap storage they own. For vectors and strings, the *value proper* is the three-word header alone; the potentially large element arrays and text buffers sit where they are in the heap. Second, the Rust compiler’s code generation is good at “seeing through” all these moves; in practice, the machine code often stores the value directly where it belongs.

#### Moves and Control Flow

 If it’s possible for a variable to have had its value moved away and it hasn’t definitely been given a new value since, it’s considered uninitialized. 

#### Moves and Indexed Content

We’ve mentioned that a move leaves its source uninitialized, as the destination takes ownership of the value. **But not every kind of value owner is prepared to become uninitialized.** 

```rust
// Build a vector of the strings "101", "102", ... "105"
let mut v = Vec::new(); for i in 101 .. 106 {
      v.push(i.to_string());
  }
// Pull out random elements from the vector.
let third = v[2]; // error: Cannot move out of index of Vec 
let fifth = v[4]; // here too
```

To see vector as a whole, it is not possible to single out v[2] move. If you really want to take out the elements, there are some ways:

```rust
// Build a vector of the strings "101", "102", ... "105"
let mut v = Vec::new(); for i in 101 .. 106 {
      v.push(i.to_string());
}

// 1. Pop a value off the end of the vector:
let fifth = v.pop().expect("vector empty!"); 
assert_eq!(fifth, "105"); // ["101", "102", "103", "104"]

// 2. Move a value out of a given index in the vector, 
// and move the last element into its spot:
let second = v.swap_remove(1);
assert_eq!(second, "102"); // ["101", "104", "103"]

// 3. Swap in another value for the one we're taking out:
let third = std::mem::replace(&mut v[2], "substitute".to_string()); 
assert_eq!(third, "103"); // ["101", "104", "substitute"]
  
// Let's see what's left of our vector.
assert_eq!(v, vec!["101", "104", "substitute"]);
```

Let's see the cycle.

```rust
let v = vec!["liberté".to_string(), 
  			    "égalité".to_string(),
                "fraternité".to_string()];

for mut s in v { 
    s.push('!');
    println!("{}", s);
}
```

Here in the for-cycle, the ownership of v gives the for-cycles, and v becomes an uninitiated state, and for the cycle separates each element and gives the ownership to each. Because s has ownership, you can modify the string internally.

The following code is wrong because the ownership of v is given to the loop, so the v can no longer be used at the end.

```rust
let v = vec!["liberté".to_string(), 
  				"égalité".to_string(),
  				"fraternité".to_string()];

for mut s in v { 
    s.push('!');
    println!("{}", s);
}
let _u = v; // error[E0382]: use of moved value: `v`
```

If you want an element value in the structure, you can call the `std::mem::replace` method and position the original value with `None`.

```rust
struct Person { name: Option<String>, birth: i32 }
let mut composers = Vec::new();
composers.push(Person { name: Some("Palestrina".to_string()),
  birth: 1525 });  

let first_name = std::mem::replace(&mut composers[0].name, None); 
// let first_name = composers[0].name.take(); // 和上述语句达到的效果一样
assert_eq!(first_name, Some("Palestrina".to_string())); 
assert_eq!(composers[0].name, None);
```

### Copy Types: The Exception to Moves

Assigning a value of a Copy type copies the value, rather than moving it. The source of the assignment remains initialized and usable, with the same value it had before. Passing Copy types to functions and constructors behaves similarly.

The standard Copy types include all the machine integer and floating-point numeric types, the char and bool types, and a few others. A tuple or fixed-size array of Copy types is itself a Copy type.

Only types for which a simple bit-for-bit copy suffices can be Copy. As a rule of thumb, any type that needs to do something special when a value is dropped cannot be Copy.

Custom structure or list type can be used to achieve Copy tripit with attribute macros.

```rust
#[derive(Copy, Clone)]
struct Label { number: u32 }
```

 In Rust, every move is a byte-for-byte, shallow copy that leaves the source uninitialized. Copies are the same, except that the source remains initialized. 

One of Rust’s principles is that costs should be apparent to the programmer. Basic operations must remain simple. Potentially expensive operations should be explicit, like the calls to `clone` in the earlier example that make deep copies of vectors and the strings they contain.

### Rc and Arc: Shared Ownership

The Rc and Arc types are very similar; the only difference between them is that an Arc is safe to share between threads directly—the name Arc is short for *atomic reference count*—whereas a plain Rc uses faster non-thread-safe code to update its reference count. 

In the preceding example, Rust was used to achieve the effects of the citation in Python:

```rust
use std::rc::Rc;

// Rust can infer all these types; written out for clarity
let s: Rc<String> = Rc::new("shirataki".to_string()); 
let t: Rc<String> = s.clone();
let u: Rc<String> = s.clone();
```

Memory layout:

![image-20220709143228683](/image-20220709143228683.png)

Rust’s memory and thread-safety guarantees depend on ensuring that no value is ever simultaneously shared and mutable. Rust assumes the referent of an Rc pointer might in general be shared, so it must not be mutable.

However, Rust does promise ways to create useful reports of other kinds; this is called *invireability*.

You can sometimes avoid loop references of Rc points by using *weak points*, **std::rc::Weak**, for some of the Links instead.

## Chapter 5. References

Rust also has non-owning pointer types called *references*, which have no effect on their referents’ lifetimes.

In fact, it’s rather the opposite: **references must never outlive their referents**. You must make it apparent in your code that no reference can possibly outlive the value it points to. To emphasize this, Rust refers to creating a reference to some value as *borrowing* the value: what you have borrowed, you must eventually return to its owner.

### **References to Values**

 A reference lets you access a value without affecting its ownership. References come in two kinds:

* A *shared reference* lets you read but not modify its referent. However, you can have as many shared references to a particular value at a time as you like. The expression `&e `yields a shared reference to e’s value; if e has the type T, then &e has the type &T, pronounced “ref T.” Shared references are Copy.
* If you have a *mutable reference* to a value, you may both read and modify the value. However, **you may not have any other references of any sort to that value active at the same time**. The expression &mut e yields a mutable reference to e’s value; you write its type as &mut T, which is pronounced “ref mute T.” Mutable references are not Copy.

```rust
fn show(table: &Table) {
  for (artist, works) in table {
  	println!("works by {}:", artist); 
    for work in works {
      println!("  {}", work);
    }
  } 
}
```

Iterating over a shared reference to a HashMap is defined to produce shared references to each entry’s key and value: artist has changed from a `String` to a `&String`, and works from a `Vec<String>` to a `&Vec<String>`.

The inner loop is changed similarly. Iterating over a shared reference to a vector is defined to produce shared references to its elements, so work is now a &String. No ownership changes hands anywhere in this function; it’s just passing around non-owning references.

When we pass a value to a function in a way that moves ownership of the value to the function, we say that we have passed it ***by value***. If we instead pass the function a reference to the value, we say that we have passed the value ***by reference***. 

### **Working with References**

#### **Rust References Versus C++ References**

In Rust, references are created explicitly with the `&` operator, and dereferenced explicitly with the `*` operator.

Since references are so widely used in Rust, the . operator implicitly dereferences its left operand, if needed.

```rust
struct Anime { name: &'static str, bechdel_pass: bool };
let aria = Anime { name: "Aria: The Animation", bechdel_pass: true };
let anime_ref = &aria;
assert_eq!(anime_ref.name, "Aria: The Animation"); 
  
// Equivalent to the above, but with the dereference written out:
assert_eq!((*anime_ref).name, "Aria: The Animation");
```

The `println!` macro used in the show function expands to code that uses the `. `operator.

The `. `operator can also implicitly borrow a reference to its left operand, if needed for a method call.

```rust
let mut v = vec![1973, 1968];
v.sort(); // implicitly borrows a mutable reference to v
(&mut v).sort(); // equivalent, but more verbose
```

#### **Assigning References**

```rust
let x = 10; 
let y = 20; 
let mut r = &x;

if b { r = &y; }

assert!(*r == 10 || *r == 20);
```

The reference r initially points to x. But if b is true, the code points it at y instead.

![image-20220711094925795](/img/2022-07-05-Programming-Rust/image-20220711094925795.png)

#### **References to References**

```rust
struct Point { x: i32, y: i32 }
let point = Point { x: 1000, y: 729 }; 
let r: &Point = &point;
let rr: &&Point = &r;
let rrr: &&&Point = &rr;
```

The . operator follows as many references as it takes to find its target.

```rust
assert_eq!(rrr.y, 729);
```

![image-20220711095223237](/img/2022-07-05-Programming-Rust/image-20220711095223237.png)

So the expression `rrr.y`, guided by the type of `rrr`, actually traverses three references to get to the `Point` before fetching its `y` field.

#### **Comparing References**

```rust
let x = 10;
let y = 10; 

let rx = &x;
let ry = &y; 

let rrx = &rx;
let rry = &ry; 

assert!(rrx <= rry);
assert!(rrx == rry);
```

Compares the operator with the `.` operator to remove the reference to the final target value.

`std::ptr::eq` can be used to compare whether the address is equal:

```rust
assert!(rx == ry); // their referents are equal 
assert!(!std::ptr::eq(rx, ry)); // but occupy different addresses
```

The type of comparison operator at both ends must be the same:

```rust
assert!(rx == rrx); // error: type mismatch: `&i32` vs `&&i32` 
assert!(rx == *rrx); // this is okay
```

#### **References Are Never Null**

Rust references are never null. There is no default initial value for a reference (you can’t use any variable until it’s been initialized, regardless of its type) and Rust won’t convert integers to references (outside of unsafe code), so you can’t convert zero into a reference.

In Rust, if you need a value that is either a reference to something or not, use the type `Option<&T>`. 

#### **Borrowing References to Arbitrary Expressions**

Rust lets you borrow a reference to the value of any sort of expression at all:

```rust
fn factorial(n: usize) -> usize { 
  (1..n+1).product()
}

let r = &factorial(6); 
// Arithmetic operators can see through one level of references. 
assert_eq!(r + &1009, 1729);
```

Rust simply creates an anonymous variable to hold the expression’s value and makes the reference point to that. The lifetime of this anonymous variable depends on what you do with the reference:

* If you immediately assign the reference to a variable in a let statement (or make it part of some struct or array that is being immediately assigned), then Rust makes the anonymous variable live as long as the variable the let initializes. 
* Otherwise, the anonymous variable lives to the end of the enclosing statement.

#### **References to Slices and Trait Objects**

***fat pointers***:

* **A reference to a slice** is a fat pointer, carrying the starting address of the slice and its length. 
* Rust’s other kind of fat pointer is a ***trait object***, a reference to a value that implements a certain trait. A trait object carries a value’s address and a pointer to the trait’s implementation appropriate to that value, for invoking the trait’s methods.

### **Reference Safety**

#### **Borrowing a Local Variable**

You can’t borrow a reference to a local variable and take it out of the variable’s scope:

```rust
{
	let r;
  {
  	let x = 1;
  	r = &x; 
  }
	assert_eq!(*r, 1); // bad: reads memory `x` used to occupy 
}
```

The variables r and x both have a lifetime, extending from the point at which **they’re initialized until the point that the compiler can prove they are no longer in use**. The third lifetime is that of a reference type: the type of the reference we borrow to x and store in r.

**We say that the variable's lifetime must *contain* or *enclose* that of the reference borrowed from it.** lifetime of the variable must contain or cover the life of the reference period borrowed from it.

Here’s another kind of constraint: **if you store a reference in a variable r, the reference’s type must be good for the entire lifetime of the variable, from its initialization until its last us**.

**We say that the reference’s lifetime must contain or enclose the variable’s.** The reference life period must include or cover the life period of the variable that saves it.

The first kind of constraint limits how large a reference’s lifetime can be, while the second kind limits how small it can be.

The following lifetime is correct:

![image-20220711103418336](/img/2022-07-05-Programming-Rust/image-20220711103418336.png)

First, understand the constraints arising from the way the program uses references; then, find lifetimes that satisfy them. 

#### **Receiving References as Function Arguments**

* **Every static must be initialized.**
* Mutable statics are inherently not thread-safe (after all, any thread can access a static at any time), and even in single-threaded programs, they can fall prey to other sorts of reentrancy problems. For these reasons, you may access a mutable static only within an unsafe block. In this example we’re not concerned with those particular problems, so we’ll just throw in an unsafe block and move on.

`fn f<'a>(p: &'a i32)`, we’re defining a function that takes a reference to an i32 with any given lifetime 'a.

In other words, we were unable to write a function that stashed a reference in a global variable without reflecting that intention in the function’s signature. In Rust, a function’s signature always exposes the body’s behavior.

 If we do see a function with a signature like `g(p: &i32)` (or with the lifetimes written out, `g<'a>(p: &'a i32)`), we can tell that it *does not* stash its argument `p` anywhere that will outlive the call.

#### **Passing References to Functions**

```rust
// This could be written more briefly: fn g(p: &i32), 
// but let's write out the lifetimes for now.
fn g<'a>(p: &'a i32) { ... }

let x = 10; 
g(&x);
```

According to the signature of g, Rust knows that it will not save the p to a variable that exceeds the call lifetime; any lifetime that covers calls meets `'a`.

```rust
fn f(p: &'static i32) { ... }
       
let x = 10; 
f(&x); // error
```

Here `&x` cannot survive longer than `x`, and the function signature requirement `&x` is as long as `&'static`, which cannot be satisfied and is therefore misreported.

#### **Returning References**

```rust
// v should have at least one element.
fn smallest(v: &[i32]) -> &i32 { 
  let mut s = &v[0];
  for r in &v[1..] {
  	if *r < *s { s = r; } 
  }
  s
}
```

If a function has only one reference as a parameter and returns one reference, they have the same lifetime.

#### **Structs Containing References**

lifetime must be written when the reference type appears in another type of definition.

```rust
struct S {
	r: &'static i32 // 这里 r 必须写上生命周期
}
```

Or...

```rust
struct S<'a>{
  r: &'a i32
}
```

lifetime saves any reference in r preferably contains `'a`, while `'a` must also live longer than any value saved in S.

 The lifetime of any reference you store in r had better enclose 'a, and 'a must outlast the lifetime of wherever you store the S.

The assignment s = S { ... } stores this S in a variable whose lifetime extends to the end of the example, constraining 'a to outlast the lifetime of s.

And now Rust has arrived at the same contradictory constraints as before: 'a must not outlive x, yet must live at least as long as s.

#### **Distinct Lifetime Parameters**

```rust
struct S<'a> { 
  x: &'a i32,
  y: &'a i32 
}
```

The following is the code:

```rust
let x = 10; let r;
{
	let y = 20; 
  {
    let s = S { x: &x, y: &y };
    r = s.x; 
  }
}
println!("{}", r);
```

If you work through the code carefully, you can follow its reasoning:

* Both fields of S are references with the same lifetime 'a, so Rust must find a single lifetime that works for both s.x and s.y.
* We assign r = s.x, requiring 'a to enclose r’s lifetime. (r <= 'a)
* We initialized s.y with &y, requiring 'a to be no longer than y’s lifetime. ('a <= y)

#### **Omitting Lifetime Parameters**

Three rules (see [lifetime Validity with Reference](https://rustwiki.org/zh-CN/book/ch10-03-lifetime-syntax.html)):

* The first rule is that each parameter quoted has its own lifetime parameter. In other words, the function with one reference parameter has one lifetime parameter: `fn foo<'a>(x: &'a i32)`, the function with two references has two different lifetime parameters, `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`, and so on.

* The second rule is that if only one input lifetime parameter is given, it is given to all output lifetime parameters: `fn foo<'a>(x: &'a i32) -> &'a i32`.

* The third rule is that if the method has multiple input lifetime parameters and one of them is `&self` or `&mut self`, the method by which an object is described (method) (relators: see chapter 17 for the object of Rust), then all output lifetime parameters are given `self` lifetime. The third rule makes it easier to read and write because fewer symbols are required.

### Sharing Versus Mutation
Throughout its lifetime, a shared reference makes its referent read-only: you may not assign to the referent or move its value elsewhere. 

1. *Shared access is read-only access.*

   Values borrowed by shared references are read-only. Across the lifetime of a shared reference, neither its referent, nor anything reachable from that referent, can be changed *by anything*. There exist no live mutable references to anything in that structure, its owner is held read-only, and so on. It’s really frozen.

2. *Mutable access is exclusive access.*

   A value borrowed by a mutable reference is reachable exclusively via that reference. Across the lifetime of a mutable reference, there is no other usable path to its referent or to any value reachable from there. The only references whose lifetimes may overlap with a mutable reference are those you borrow from the mutable reference itself.

### **Taking Arms Against a Sea of Objects**

![image-20220712115540366](/img/2022-07-05-Programming-Rust/image-20220712115540366.png)

![image-20220712115559036](/img/2022-07-05-Programming-Rust/image-20220712115559036.png)

## Chapter 6. Expressions

Most of Rust's expressions are expressions.

### An Expression Language

* In Rust, if and match can produce values. A match expression can be passed on to a function or macro.
* Rust does not have a three-dollar operator.
* All control process tools in Rust are expressions.

### Precedence and Associativity

* The priority of closure is at the end.
* All of the operators that can normally be selected are left-associative.
* Compare operator, assign operator and range operator `..` Can't get a link.

### Blocks and Semicolons

* The value of block is the value of the last expression.
* **Let the declaration must have a semicolon.**
* **If an expression does not exist then always return ().**

### Declarations

* Let the declaration must have a semicolon.
* Let the declaration can only state the variable and not initialize it.
* It cannot be used without initializing a variable.
* Variables are masked and can be of different types.
* ** A block can contain * feature item* (item) designations**, meaning any statement that can appear in the global context of a program or module, such as {\fn, regulation or use.
* Embedded fn cannot use local variables in scope.
* blocks can even contain a complete module.

### if and match

* **If expression condiment must be of the bool type**, Rust does not convert values or pointers to the Boolean type.
* If the expression is not necessary, the brackets surrounding the conditions are not necessary. In fact, rustc warns when unnecessary brackets are found. But the brackets are necessary.
* An expression with only if no else equals an empty else block. Therefore, **If expression does not exist then always returns `()`.**
* The compiler can optimise the match expression by using a jump table (jump table). If each branch of a mATCH produces a constant, the same optimisation can be applied. At this point, the compiler constructs an array of these values, and the mAT will be compiled into a view of the array. There is no branch in the compiled code except for a border check.
* **Rust forbids Match expression not covering all situations.**
* All branches of **All blocks of an if-expression must produce the same type of value, and the same for a match expression**, match expression must also return the same type of value.

### if let

```rust
if let pattern = expr {
  block1
} else {
  block2
}
```

Equivalent

```rust
match expr {
  pattern => { block1 }
  _ => { block2 }
}
```

### Loops

There are four looping expressions:

```rust
while condition {
  block
}

while let pattern = expr {
  block
}

loop {
  block
}

for pattern in iterable {
  block
}
```

* While and for the values are always () and the circular values are `()`.
* Use loop to circulate indefinitely unless you meet break, return or thread panics.
* **The `for` cycle consumes one value per inverted value, sometimes using a reference.**

### Control Flow in Loops

* break can only be in loop, not in match.
* **You can give break an expression whose value is the value of the loop.**
* Naturally, **All break expressions must be of the same type in a cycle**, and this type is the type of loop.
* **Loop with lifetime labels**, then you can break this label, and break can also carry a value expression.
* The label can also be used as a reference.

### return Expressions

* The returnturn expression exits the current function and returns a value to the caller.
* The function is seen as a block expression.
* **Return can give up running work.**

### Why Rust Has loop

Rust compiler analyzes the control process of your program:

* Check return type
* Check that local variables do not use uninitialized values
* Warning unreachable code

These are referred to above as **Sensitivity** (low-sensitive) analyses.

Rust pursues simplicity, and its flow-sensitive analysis does not check the cyclical conditions at all, but only assumes that any of the conditions in the procedure are true or false.

`!` is a dispersive function. For example, break, return, Panic!() Infinity cycle, std::proces::exit() does not end in the usual way, and these can skip the previously stated type of consistent rule.

### Function and Method Calls

* The `.location()` method may take the player 's value or reference.
* The `.` operator can automatically de-quote `player` or borrow a reference. You can receive values or references.
* Static method `Vec::new()`, non-static method calls by value: `my_vec.len()`.
* For pane, function or method to call with a flounder turbofish operator, e. g. `return Vec::<i32>::with_capcity(1000);`

### Fields and Elements

The point operator or the left side of the square brackets is a reference or a smart pointer, which can be automatically dequoted, an expression called **`lvalues`**, which can appear on the left side of an agreement.

Operators:

```rust
..
a ..
.. b
a .. b
..= b
a ..= b
```

### Reference Operators

* &
* & mut
* `*` Operator to solve references

### Arithmetic, Bitwise, Comparsion, and Logical Operators

* **`-` and `+` cannot be used on an unmarked numerical type.**
* `%` can also be used on floating point numbers.
* `!` indicates not in place.
* The bit operator has a higher priority than the comparative operator.
* The type of the comparing operator at both ends must be of a bool type.

### Assignment

* Rust can have composite operators: `+=` `-=` `*=`
* Rust **Not supported** chain assignment, like `a = b = 3`
* Rust **Nothing.** Auto-Additional and Self-Deductive Operators: `++` and `--`.

### Type Casts

`as` can be used for type conversions. Several types of conversions are allowed:

* Any built-in values can be converted between them.
* Bool, char or C-like enum can be converted to integer. u8 may be converted to char.
* Some of the types of needles containing unsafe are also allowed.

Some auto-conversions, known as *refer references to forced conversions* (deref coercions):

* `&String` -> `&str`
* `&Vec<i32>` -> `&[i32]`
* `&Box[Chessboard]` -> `&Chessboard`

They achieved the built-in Delef tripit.

### Closures

```rust
let is_even = |x| x % 2 == 0;
```

Rust automatically extrapolates the type. Call closure just like call a function:

```rust
assert_eq!(is_even(14), true);
```

### Onward

Expressions just we think running code.

## Chapter 7.  Error Handling

### Panic

Panic is a bug in the program itself. Like:

* The array crosses.
* Integer divided by zero
* For an `Result` call `.expect()`.
* The claim is a failure.

The panic either opens the stack or suspends the program, and it is tacit to do so.

#### Unwinding

Panic happened:

* Terminal printing error information
* Run the `RUST_BACKTRACE=1` will expand the stack. The resources will be closed, and the drop method will be called.
* Finally, thread exits.

Panic is not a breakdown, not an undefined act. Panic, like Java, is operating abnormally, its behaviour is clearly defined and should not have happened.

Panic is safe, and it does not violate any of Rust's security rules. It does not cause a suspension pointer or initialization of half of the value in the memory, and the rest of process can still be operated after Rust's launch.

Panic is thread level.

There is a way to expand the trap and run Panic thread alive and continue running. Use the `std::panic::catch_unwind()` function in the standard library.

#### Aborting

* If the `.drop()` method triggers the second Panic when Rust tries to clean up after the first Panic, it will be considered fatal. Rust will stop and stop the whole process.
* Compiler plus `-C panic=abort`, the first panic terminates the program immediately.

### Result

If the value is not used, a warning will be given.

#### Catching Errors

Use the match to handle error

```rust
match get_weather(hometown) {
  Ok(report) => {
    display_weather(hometown, &report);
  }
  Err(err) => {
    println!("error querying the weather: {}", err);
    schedule_weather_retry();
  }
}
```

But it's too long up here. There are some ways:

```rust
// 1. 返回一个bool值
result.is_ok()
result.is_err()
// 2. 返回成功的值，返回 Option<T>, 成功就返回值，失败就返回 None
result.ok()
// 3. 返回失败的值
result.err()
// 4. 返回成功的值，否则就返回 fallback，抛弃错误的值，只有在存在适当后备值的情况下才可以使用这个方法
result.unwrap_or(fallback)
// 5. 返回成功的值，否则返回 fallback_fn，这里可以是一个函数或者闭包，这个方法适合计算
//    后备值如果用不上会浪费的情况。只有在返回错误结果时才会调用 fallback_fn
result.unwrap_or_else(fallback_fn)
// 6. 返回成功的值，否则就 panic
result.unwrap()
result.expect(message) // panic 时打印信息
// 7. 将 Result<T, E> 转换为 Result<&T, &E>，这对于还要用原来的 result 的值很有用
result.as_ref()
// 8. 将 Result<T, E> 转换为 Result<&mut T, &mut E>
result.as_mut()
```

#### Result Type Aliases

In the stdd:io module of the std:io:

```rust
pub type Result<T> = result::Result<T, Error>;
```

Here's the type arias.

#### Printing Errors

`std::io::Error`, `std::fmt::Error`, `std::str::Utf8Error` and so on achieved `std::error::Error` trip. Some common ways:

* `println!()`

  Print error, with `{}` to print short error information, and with `{:?}` to print error in Debug mode.

* `err.to_string()`

  Returns the error message string.

* `err.source()`

  Returns an option that contains a potential error.

```rust
use std::error::Error;
use std::io::{Write, stderr};

/// Dump an error message to `stderr`.
///
/// If another error happens while building the error message or 
/// writing to `stderr`, it is ignored.
fn print_error(mut err: &dyn Error) {
  let _ = writeln!(stderr(), "error: {}", err); 
  while let Some(source) = err.source() {
  	let _ = writeln!(stderr(), "caused by: {}", source);
    err = source;
  }
}

```

If you want to spread an error, you can use the `anyhow` package in Rust's unstable version.

#### Propagating Errors

If an error occurs, we want the caller to handle it.

```rust
let weather = get_weather(hometown)?;
let weather = try!(get_weather(hometown));
```

The behaviour of the `?` operator depends on the return value of this function:

* If successful, it opens Result and removes the success value.
* In the case of an error result, it returns immediately from the closed function and spreads the error result upwards along the call chain.

The `?` operator can be achieved with a match expression.

`?` It could be used in a similar way. `Option` In a flash that categories Option, you can use? to unwrap a value and turn early in the case of None.

#### Working with Multiple Error Types

* `?` cannot convert `std::num::ParseIntError` to `std::io::Error` type.
* Errors in all standard libraries can be converted to `Box<dyn std::error::Error + Send + Sync + 'static'>` type.

```rust
type GenericError = Box<dyn std::error::Error + Send + Sync + 'static>;
type GenericResult = Result<T, GenericError>;
```

`?` calls the `GenericError::from()` method for automatic conversion.

* If one of these particular types of errors is to be addressed, other errors can be spread using a broad approach `error.downcast_ref::<ErrorType>()`

#### Dealing with Errors That "Can't Happen"

* Use `.unwrap()` method when we do not want to deal with errors that will not happen.
* You can also use the `.expect(message)` method.

#### Ingoring Errors

```rust
let _ = writeln!(stderr(), "error: {}", err);
```

Use `let _ = ...` to prohibit warnings.

#### Handling Errors in main()

* Normally, `?` cannot be used in the Main function because the `main()` function does not return `Result`.
* The simplest way is to use the `.expect()` method. When an error occurs, you can pass and return a non-zero exit code.
* Or you can return an `Result` type so that you can print errors in `?` and in Debug `{:?}`.

```rust
fn main() -> Result<(), TideCalcError> { }
```

* Or you can process the corresponding error yourself. You can use the `print_error()` method to print the error in the profile with `if let`.

#### Declaring a Custom Error Type

* Customizes the `Error` type, which can be achieved with a struct. Errors should achieve `fmt::Display` and `std::error::Error` trip.
* Or use directly `thiserror` to add attribute macro `#[derive(Error)]`.

```rust
use thiserror::Error;
#[derive(Error, Debug)]
#[error("{message:} ({line:}, {column})")]
pub struct JsonError {
  message: String,
  line: usize,
  column: usize,
}
```

#### Why Results?

* Records errors in the code and makes decisions about errors.
* Allows the error to spread, and the transmission path is visible.
* Each function has a type of return, which makes it clearer that the function cannot fail.
* Rust will check if the value of the Result type is used.
* Because Result is a data type, it is easier to process a series of successful or failed values and to store them.

## Chapter 8. Crates and Modules

### Crates

Rust programs are made of *crates*. Each crate is a complete, cohesive unit: all the source code for a single library or executable, plus any associated tests, examples, tools, configuration, and other junk.

To understand what packages are and how they work together, you can run an `cargo build` command for an existing item that you rely on, with the `--verbose` tag.

Cargo's dependence will form *dependency *.

Cargo will use the `--crate-type lib` option, and will tell rustc not to look for the Main() function, but to generate an `.rlib` file that contains a compiled code that can be used later in creating a library or `.rlib` file.

> When compiling libraries, Cargo uses the -- crate-type lib option. This tells rustc not to look for a main() function but instead to produce an *.rlib* file containing compiled code that can be used to create binaries and other *.rlib* files.
>

Cargo uses the `--crate-type bin` option, and the result of the compilation will be a binary enforceable document for the target platform.

When running each rustc command, Cargo gives the filename of each library that the current package is using the `--extern` option. So, when Rustc sees the `use image::png::PNGEncoder`, he knows where the disk is, looking for the code from the library. Rust compilers need access to `.rlib` files because they contain code compiled from a third-party library. Rust links these code static to the final enforceable document. The `.rlib` file also contains type information on which Rust can check that the library features used in our code do exist in the corresponding package, thereby ensuring that they are used correctly. This document also contains a copy of the public interconnectivity function, the pane and the macro of the package, which will not be compiled into machine code until Rust encounters the code that calls them.

`cargo build --release` produces optimized codes, which run faster, but are prepared over a longer period of time and do not check a full spill and skip `debug_assert!()` assertions, and they are generally not reliable with regard to stack tracking information generated by Panic.

#### Editions

To evolve without breaking existing code, Rust uses *editions*. The 2015 edition of Rust is compatible with Rust 1.0. The 2018 edition changed **async** and **await** into keywords, streamlined the module system, and introduced various other language changes that are incompatible with the 2015 edition. 

Rust promises that the compiler will always accept all extant editions of the language, and programs can freely mix crates written in different editions. It’s even fine for a 2015 edition crate to depend on a 2018 edition crate. In other words, **a crate’s edition only affects how its source code is construed; edition distinctions are gone by the time the code has been compiled**. This means there’s no pressure to update old crates just to continue to participate in the modern Rust ecosystem. Similarly, **there’s no pressure to keep your crate on an older edition to avoid inconveniencing its users**. **You only need to change editions when you want to use new language features in your own code.**

If you have a crate written in an older edition of Rust, the **cargo fix** command may be able to help you automatically upgrade your code to the newer edition. The Rust Edition Guide explains the cargo fix command in detail.

#### Build Profiles

Build Analysis

| Command Line               | Blocks used by Cargo.toml |
| -------------------- | -------------------- |
| cargo build          | [profile.dev]        |
| cargo build --realse | [profile.realse]     |
| cargo test           | [profile.test]       |

To enable optimization and debugging at the same time, this can be done:

```toml
[profile.realse]
debug = true # 在发布构建中启用调试标记
```

Here you can set the -g option for controlling rustc. With this configuration, you can execute `cargo build --realse` and get a binary file with debug symbol. Optimization settings are not affected.

### Modules

```rust
mod spores {
  use cells::{Cell, Gene};

  /// A cell made by an adult fern. It disperses on the wind as part of
  /// the fern life cycle. A spore grows into a prothallus -- a whole
  /// separate organism, up to 5mm across -- which produces the zygote
  /// that grows into a new fern. (Plant sex is complicated.)
  pub struct Spore { 
    ...
  }

  /// Simulate the production of a spore by meiosis.
  pub fn produce_spore(factory: &mut Sporangium) -> Spore { 
    ...
  }

  /// Extract the genes in a particular spore.
  pub(crate) fn genes(spore: &Spore) -> Vec<Gene> { 
    ...
  }
  /// Mix genes to prepare for meiosis (part of interphase).
  fn recombine(parent: &mut Cell) { 
    ...
  }

  ...
}
```

One function is marked pub(crate), **meaning that it is available anywhere inside this crate**, but isn’t exposed as part of the external interface. It can’t be used by other crates, and it won’t show up in this crate’s documentation.

Anything that isn’t marked pub is private and **can only be used in the same module** in which it is defined, or **any child modules**.

#### Nested Modules

Mod can be nested.

It’s also possible to specify`pub(super)`, making an item visible to the parent module only, and `pub(in <path>)`, which makes it visible in a specific parent module and its descendants.

#### Modules in Separate Files

These three options—modules in their own file, modules in their own directory with a *mod.rs*, and modules in their own file with a supplementary directory containing submodules—give the module system enough flexibility to support almost any project structure you might desire.

#### Paths and Imports

Use the `::` operator.

```rust
if s1 > s2 {
	std::mem::swap(&mut s1, &mut s2);
}
```

Or import with `use`.

```rust
use std::mem;

if s1 > s2 {
	mem::swap(&mut s1, &mut s2);
}
```

Import multiple modules at a time:

```rust
use std::collections::{HashMap, HashSet}; // import both
use std::fs::{self, File}; // import both `std::fs` and `std::fs::File`. 
use std::io::prelude::*; // import everything
```

Alias on Import

```rust
use std::io::Result as IOResult;

// This return type is just another way to write `std::io::Result<()>`:
fn save_spore(spore: &Spore) -> IOResult<()> 
...
```

The module does not automatically inherit a name from its parent module. Keyword sub is an alias of the parent module, and self is an alias for the current module. Keyword curte is a package containing the current module.

```rust
// proteins/synthesis.rs
use crate::proteins::AminoAcid; // explicitly import relative to crate root

pub fn synthesize(seq: &[AminoAcid]) // ok 
...
```

Use a path relative to the root, which is also effective when the module moves.

`use super::*` allows the child module to obtain a private entry for the parent module.

Absolute path:

```rust
// 外部 crate
use ::image::Pixels; // the `image` crate's `Pixels`
// 自己定义的模块
use self::image::Sampler; // the `image` module's `Sampler`
```

#### **The Standard Prelude**

Furthermore, a few particularly handy names, like Vec and Result, are included in the *standard prelude* and automatically imported. Rust behaves as though every module, including the root module, started with the following import:

```rust
use std::prelude::v1::*;
```

The standard prelude contains a few dozen commonly used traits and types.

See  [`std::prelude`](https://rustwiki.org/zh-CN/std/prelude/index.html).

#### **Making use Declarations pub**

```rust
// in plant_structures/mod.rs
...
pub use self::leaves::Leaf; 
pub use self::roots::Root;
```

This means that Leaf and Root are public items of the plant_structures module. They are still simple aliases for `plant_structures::leaves::Leaf` and `plant_structures::roots::Root`.

#### **Making Struct Fields pub**

```rust
pub struct Fern {
	pub roots: RootSet, 
  pub stems: StemSet
}
```

Outside the module, only public fields are accessible.

#### **Statics and Constants**

```rust
pub const ROOM_TEMPERATURE: f64 = 20.0; // degrees Celsius
pub static ROOM_TEMPERATURE: f64 = 68.0; // degrees Fahrenheit
```

A constant is a bit like a C++ #define: the value is compiled into your code every place it’s used. A static is a variable that’s set up before your program starts running and lasts until it exits. Use constants for magic numbers and strings in your code. Use statics for larger amounts of data, or any time you need to borrow a reference to the constant value.

There are no mut constants. 

### **Turning a Program into a Library**

The first step is to factor your existing project into two parts: **a library crate**, which contains all the shared code, and **an executable**, which contains the code that’s only needed for your existing command-line program.

By default, cargo build looks at the files in our source directory and figures out what to build. When it sees the file *src/lib.rs*, it knows to build a library. The code in *src/lib.rs* forms the *root module* of the library. Other crates that use our library can only access the public items of this root module.

### **The src/bin Directory**

We can keep our program and our library in the same crate, too. Put this code into a file named *src/bin/efern.rs*:

```rust
use fern_sim::{Fern, run_simulation};
fn main() {
  let mut fern = Fern {
  	size: 1.0,
    growth_rate: 0.001
   };
  run_simulation(&mut fern, 1000);
  println!("final fern size: {}", fern.size);
}
```

Because we’ve put this file into *src/bin*, Cargo will compile both the fern_sim library and this program the next time we run cargo build. We can run the efern program using cargo run --bin efern. Here’s what it looks like, using --verbose to show the commands Cargo is running.

```toml
[dependencies]
fern_sim = { path = "../fern_sim" }
```

You can use Fern_sim as a separate item, and then add dependency on Cargo.toml.

### Attributes

Any item in the Rust program can be trimmed with attributes.

* `#[allow(non_camel_case_types)]` can not use camel naming.
* `#[cfg]` Conditionalisation
* Inline function `#[inline]`. When a function or method is defined in one crate and we call in another crate, this attribute can be used visibly.
  * `#[inline(always)]` requires the function to be inlined at every call point
  * `#[inline(never)]` requires a function to never inline
* `#[cfg]` and `#[allow]` can be used in an entire module or anything in it, but `#[inline]` and `#[test]` can only be used on individual items.
* Use an inner attribute (`#!`) at the top of `main.rs` or `lib.rs` to apply an attribute to the entire crate. An inner attribute can also apply to its enclosing module or function. Some attributes, such as `#![feature]`, apply only to the whole crate.
* `#![feature]` is used to indicate Rust language instability, which is experimental in nature. When this posture stabilizes, the compiler warns that `#![feature]` should be removed.

### Tests and Documention

* The `#[test]` tag function, which indicates that this is a test function, uses `cargo test` to test all test functions, and if you only want to test one, you can test a specific function with `cargo test name`.
* `assert!(expr)`: Pass the test if the expression is true, otherwise panic.
* `assert_eq!(v1, v2)`: Distinguishing v1 and v2 is equal.
* `debug_assert!` and `debug_assert_eq!` can be used if you only want to test the equivalence in debug mode.
* `#[should_panic]` indicates that you will Panic. Or return `Result<(), E>`.
* `cargo build` and `cargo build --realse` will skip the `#[test]` test code.
* When running `cargo test`, cargo compiles two codes. One is regular and the other is a test program and a test package is enabled.
* `#[cfg(test)]` Marks the entire module.
* Usually cargo test will enable multiple threads to run multiple tests at a time, with `cargo test name` and `cargo test -- --test-threads 1` limiting only one thread test.
* `cargo test -- --no-capture`: also output those passed tests.

#### Integration Tests

* Integrated testing, which can be used to test some public APIs from a user’s perspective.
* Creates a separate `tests` folder in the same path as the `src`. When running the `cargo test`, integration testing and unit testing will run. If you want to run the integration test, you can run a specific integration test by command `cargo test --test unfurl`.

#### Documentation

```rust
cargo doc --no-deps --open
```

* --no-deps: Generates only your own document, not all the crates on which it relies.
* --open: Open the document in the browser.
* The resulting document is placed under the target/doc directory.
* The document comment for `///` is similar to the `#[doc]` attribute. The `//!` and `#![doc]` properties are the same.
* The link to the document comment can also be linked to the document with the corresponding code.
* One special feature of doc comments in Rust is that Markdown links can use Rust item paths, like leaves::Leaf, instead of relative URLs, to indicate what they refer to.

```rust
/// Create and return a [`VascularPath`] which represents the path of
/// nutrients from the given [`Root`][r] to the given [`Leaf`](leaves::Leaf). 
///
/// [r]: roots::Root
pub fn trace_path(leaf: &leaves::Leaf, root: &roots::Root) -> VascularPath {
	... 
}
```

You can also add search aliases to make it easier to find things using the built-in search feature.

```rust
#[doc(alias = "route")] 
pub struct VascularPath {
	... 
}
```

Code in document:

```rust
/// A block of code in a doc comment:
///
////	if samples::everything().works() {
////	    println!("ok");
////	}
```

Or in Markdown format:

```rust
  /// Another snippet, the same code, but written differently:
  ///
  /// ```
  /// if samples::everything().works() {
  ///     println!("ok");
  /// }
  /// ```
```

#### Doc-Tests

* Rust will also test the code in the document comment, which will be hidden in the `fn main()` function.
* The idea behind doc-tests is not to put all your tests into comments. Rather, you write the best possible documentation, and Rust makes sure the code samples in your documentation actually compile and run.
*  To hide a line of a code sample, put a # followed by a space at the beginning of that line.
*  rustdoc therefore treats any code block containing the exact string fn main as a complete program and doesn’t add anything to it.
* To tell Rust to compile your example, but stop short of actually running it, use a fenced code block with the `no_run` annotation.
* If the code isn’t even expected to compile, use `ignore` instead of `no_run`. Blocks marked with `ignore` don’t show up in the output of cargo run, but no_run tests show up as having passed if they compile.
* If the code block isn’t Rust code at all, use the name of the language, like c++ or sh, or text for plain text. 

### **Specifying Dependencies**

With a version number:

```toml
image = "0.6.1"
```

Git repository address and revised version number:

```toml
image = { git = "https://github.com/Piston/image.git", rev = "528f19c" }
```

You can specify which rev, tag or branch to use.

Another way is to specify a directory containing a dependent package source code:

```toml
image = { path = "vendor/image" }
```

#### **Versions**

Cargo's interpretation of `image = "0.6.1"` written in Cargo. Toml is not as strict. It uses the latest version of the image compatible with version 0.6.1.

Compatibility judgments are largely based on the idea of a “seniorized version”.

* A version starting with 0.0 was too original and Cargo would not assume that it was compatible with any other version.
* Versions starting with 0x (basic x is not 0) are considered compatible with other versions starting with 0x.
* If the project reaches Version 1.0, only the new main version number will undermine compatibility.

Different items have different needs for dependencies and versions. Therefore, operators can be used to specify versions. For example, `>`, `>=`, `<=`.

Use wildcard `*` for any version, which is not uncommon.

#### **Cargo.lock**

Cargo will export a Cargo.lock file to record the exact version number of each package it uses. If the version number of the Cargo.toml file is manually modified or `cargo update` is run, the new version number will be saved in the Cargo.lock document.

The reliance on keeping in the Git coding is similar.

If your project is an enforceable document, you should submit Cargo.lock to the version control system. If it's a regular Rust library, you don't have to submit Cargo. Lock. If your project is a shared library, there is no such downstream cargo user, then you should provide Cargo.lock.

### **Publishing Crates to crates.io**

`cargo package` lets Cargo pack. An `.crate` file will be created that contains the source file of the library and Cargo.toml.

`cargo package --list` can see what files it contains.

```toml
[package]
name = "fern_sim"
version = "0.1.0"
edition = "2018"
authors = ["You <you@example.com>"]
license = "MIT"
homepage = "https://fernsim.example.com/"
repository = "https://gitlair.com/sporeador/fern_sim"
documentation = "http://fernsim.example.com/docs"
description = """
Fern simulation, from the cellular level up.
"""
```

You can specify local dependency and version numbers at the same time, but ensure that they are synchronized:

```toml
image = { path = "vendor/image", version = "0.13.0" }
```

And then it was published:

```bash
$ cargo login 5j0dV54BjlXBpUUbfIj7G9DvNl1vsWW1
$ cargo publish
Updating registry `https://github.com/rust-lang/crates.io-index`
     Uploading fern_sim v0.1.0 (file:///.../fern_sim)
```

### Workspace

The use of the Cargo workspace saves time and disk space. So-called workspace is a package sharing the same build catalogue and Cargo.lock files.

To use the workspace, it is only necessary to create a Cargo.toml file under the root directory of the repository and to place the following rows:

```toml
[workspace]
members = ["fern_sim", "fern_img", "fern_video"]
```

Here fern_sim etc. are the names of the subdirectories containing your crates. Delete any leftover *Cargo.lock* files and *target* directories that exist in those subdirectories.

The command `cargo build --workspace` builds all crates in the current workspace. `cargo test` and `cargo doc` accept the `--workspace` option as well.

## **Chapter 9. Structs**

Rust has three kinds of struct types, ***named-field***, ***tuple-like***, and ***unit-like***, which differ in how you refer to their components: a named-field struct gives a name to each component, whereas a tuple- like struct identifies them by the order in which they appear. Unit-like structs have no components at all; these are not common, but more useful than you might think.

### **Named-Field Structs**

```rust
/// A rectangle of eight-bit grayscale pixels.
struct GrayscaleMap { 
  pixels: Vec<u8>, 
  size: (usize, usize)
}
```

The names of the structural bodies are named after the camels, and the fields are written in snake-shaped terms.

You can use `key: value` syntax for some fields and shorthand for others in the same struct expression.

To access a struct’s fields, use the familiar `.` operator.

You can set the structure to the pub, but the field is by default private. This can create the structure or modify it in some public way.

Using `.. EXPR`, any field that does not appear will take its own value from `EXPR`, provided that `EXPR` is a different value for the same structure type.

### **Tuple-Like Structs**

Catalogue structure:

```rust
struct Bounds(usize, usize);
```

Access via `.` operator.

Defines the structure to define a function implicitly:

```rust
fn Bounds(elem0: usize, elem1: usize) -> Bounds { ... }
```

*newtypes*, i.e. a structure containing only one component that is subject to a more rigorous type of inspection.

```rust
struct Ascii(Vec<u8>);
```

### **Unit-Like Structs**

```rust
struct Onesuch;
```

This type of value does not account for any memory, like `()`.

> Rust doesn’t bother actually storing unit-like struct values in memory or generating code to operate on them, because it can tell everything it might need to know about the value from its type alone. But logically, an empty struct is a type with values like any other—or more precisely, **a type of which there is only a single value**.

### **Struct Layout**

```rust
struct GrayscaleMap { 
  pixels: Vec<u8>, 
  size: (usize, usize)
}
```

A possible memory layout:

![image-20220715110333582](/img/2022-07-05-Programming-Rust/image-20220715110333582.png)

Rust does not guarantee that fields or elements of a structure are stored in some order in the memory, but ensures that the values of the field are stored directly in the memory blocks of the structure.

### **Defining Methods with impl**

Functions defined in an impl block are called *associated functions*, since they’re associated with a specific type. The opposite of an associated function is a *free function*, one that is not defined as an impl block’s item.

* `self`
* `&self`
* `&mut self`

When calling the method, the `.` Operator is secretly converted. If the method is defined as borrowing, it is converted to a reference. Note that `self` moves ownership.

#### **Passing Self as a Box, Rc, or Arc**

A method’s self argument can also be a `Box<Self>`, `Rc<Self>`, or `Arc<Self>`. Such a method can only be called on a value of the given pointer type. Calling the method passes ownership of the pointer to it.

```rust
let mut bq = Box::new(Queue::new());

// `Queue::push` expects a `&mut Queue`, but `bq` is a `Box<Queue>`. 
// This is fine: Rust borrows a `&mut Queue` from the `Box` for the 
// duration of the call.
bq.push('■');
```

Rust automatically borrows a reference from pointer types like Box, Rc, and Arc, so &self and &mut self are almost always the right thing in a method signature, along with the occasional self.

```rust
impl Node {
	fn append_to(self: Rc<Self>, parent: &mut Node) {
    parent.children.push(self);
  }
}
```

If the caller has an `Rc<Node>` at hand, it can call append_to directly, passing the Rc by value:

```rust
let shared_node = Rc::new(Node::new("first")); 
shared_node.append_to(&mut parent);
```

Again, for most methods, &self, &mut self, and self (by value) are all you need. But if a method’s purpose is to affect the ownership of the value, using other pointer types for self can be just the right thing.

#### **Type-Associated Functions**

```rust
impl Queue {
	pub fn new() -> Queue {
    Queue { older: Vec::new(), younger: Vec::new() }
  }
}
```

Separating a type’s methods from its definition may seem unusual, but there are several advantages to doing so:

* It’s always easy to find a type’s data members. 
* Pulling methods out into an impl block allows a single syntax for all three. In fact, Rust uses this same syntax for defining methods on types that are not structs at all, such as enum types and primitive types like i32. 
* The same impl syntax also serves neatly for implementing traits, which we’ll go into in Chapter 11.

### **Associated Consts**

```rust
pub struct Vector2 { 
  x: f32,
  y: f32, 
}
  
impl Vector2 {
  const ZERO: Vector2 = Vector2 { x: 0.0, y: 0.0 }; 
  const UNIT: Vector2 = Vector2 { x: 1.0, y: 0.0 };
}
```

Use:

```rust
let scaled = Vector2::UNIT.scaled_by(2.0); // scaled_by() 方法需要自己定义，这里没有列出
```

### **Generic Structs**

```RUST
pub struct Queue<T> { 
  older: Vec<T>,
  younger: Vec<T>
}
```


Relevant methods:

```rust
impl<T> Queue<T> {
  pub fn new() -> Queue<T> {
    Queue { older: Vec::new(), younger: Vec::new() }
  }

  pub fn push(&mut self, t: T) { 
    self.younger.push(t);
  }

  pub fn is_empty(&self) -> bool { 
    self.older.is_empty() && self.younger.is_empty()
  }
  ... 
}
```
Use `Self`:
```rust
pub fn new() -> Self {
  Queue { older: Vec::new(), younger: Vec::new() }
}
```

For associated function calls, you can supply the type parameter explicitly using the ::<> (turbofish) notation:

```rust
let mut q = Queue::<char>::new();
```

### **Structs with Lifetime Parameters**

```rust
fn find_extrema<'s>(slice: &'s [i32]) -> Extrema<'s> { 
  let mut greatest = &slice[0];
  let mut least = &slice[0];

  for i in 1..slice.len() {
    if slice[i] < *least    { least     = &slice[i]; } 
    if slice[i] > *greatest { greatest  = &slice[i]; }
  }
  Extrema { greatest, least }
}
```

The lifetime parameter here, of course, could also be omitted, as it could be inferred from three rules.

### **Deriving Common Traits for Struct Types**

```rust
#[derive(Copy, Clone, Debug, PartialEq)]
struct Point { 
  x: f64,
  y: f64 
}
```

### **Interior Mutability**
Supports internal variability, using `Cell<T>` and `RefCell<T>`, defined in the `std::cell` module.

`Cell<T>` is a structure that contains only one type of `T` private value. The only special place for Cell is you can acquire or set the value of its private field without having to quote its own mut.

* `Cell::new(value)`: Create a new Cell and move the value into it.
* `cell.get()`: returns a copy of the cell median. Call is required to achieve Copy trip.
* `cell.set(value)`: Saves the value to the cell, discards the value saved between.

`RefCell<T>` is a broad type that contains only one T-type value. Unlike Cell, `RefCell<T>` supports the reference to its T-type value for borrowing.
* `RefCell::new(value)`: Create a new RefCell to move the value into it.
* `ref_cell.borrow()`: returns an `Ref<T>`, which is basically a shared reference to the middle of ref_cell.
* `ref_cell.borrow_mut()`: Returns a `RefMut<T>`, essentially a mutable reference to the value in ref_cell. This method panics if the value is already borrowed.
* `ref_cell.try_borrow()`, `ref_cell.try_borrow_mut()` : Work just like `borrow()` and `borrow_mut()`, but return a `Result`. Instead of panicking if the value is already mutably borrowed, they return an `Err` value.

This is a lot like how normal references work. The only difference is that normally, when you borrow a reference to a variable, Rust checks at compile time to ensure that you’re using the reference safely. If the checks fail, you get a compiler error. RefCell enforces the same rule using run-time checks. So if you’re breaking the rules, you get a panic (or an Err, for try_borrow and try_borrow_mut).

The other drawback is less obvious and more serious: cells—and any types that contain them—are not thread-safe. 

**Supplement: See [`RefCell` and Internal Variable Modes](https://rustwiki.org/zh-CN/book/ch15-05-interior-mutability.html#refcellt-和内部可变性模式)**.

- Because `RefCell<T>` allows variable borrowing checks to be performed while running, we can modify the internal value even if `RefCell<T>` is inflexible.

Structure is the logic of “with” and the logic of “or” is the list.

## Chapter 10. Enums and Patterns

### **Enums**
```rust
enum Ordering { 
  Less,
  Equal,
  Greater, 
}
```
This is in the standard library. Imports are used. You can also define a list yourself and import it yourself.
```rust
enum Pet { 
  Orca,
  Giraffe,
  ... 
}

use self::Pet::*;
```

In memory, values of C-style enums are stored as integers. Occasionally it’s useful to tell Rust
which integers to use:
```rust
enum HttpStatus { 
  Ok = 200,
  NotModified = 304,
  NotFound = 404,
  ...
}
```
Otherwise Rust will assign the numbers for you, starting at 0.

By default, Rust stores C-style enums using the smallest built-in integer type that can accommodate them. Most fit in a single byte.

`#[repr]` can choose an itemised memory expression for itself.

An integer may be converted to an integer, but not vice versa.

Like a structure, you can define the method by adding attributes to the count.

#### Enums with Data
One enumerator can contain three variants:
```rust
enum RelationshipStatus { 
  Single,
  InARelationship,
  ItsComplicated(Option<String>),
  ItsExtremelyComplicated {
    car: DifferentialEquation,
    cdr: EarlyModernistPoem,
  },
}
```
All constructors and fields of an enum share the same visibility as the enum itself.

#### Enums in Memory

In the memory, a small integer label is required for each construction with data.

Each of the `RoughTime` tectonics is occupied by eight bytes.

![image-20220715164735845](/img/2022-07-05-Programming-Rust/image-20220715164735845.png)

For optimization, some generic layouts can be made without a tag at all, as we'll see later.

#### **Rich Data Structures Using Enums**
```rust
use std::collections::HashMap;

enum Json { 
  Null,
  Boolean(bool),
  Number(f64),
  String(String),
  Array(Vec<Json>), 
  Object(Box<HashMap<String, Json>>),
}
```

Memory layout:

![image-20220716084624016](/img/2022-07-05-Programming-Rust/image-20220716084624016.png)

In the memory, the Jason type is worth four machine words. String and Vec are worth three machine words, and Rust is adding a tag section. Null and Boolean values do not use that much memory space, but all Jason values must be equal in size.

`Box<HashMap>` has only one machine word because it is a pointer pointing to the data assigned to the stack.

#### **Generic Enums**
```rust
enum Option<T> { 
  None,
  Some(T), 
}

enum Result<T, E> { 
  Ok(T),
  Err(E), 
} 
```

**If type `T` is a reference or type of `Box` or other smart pointer, Rust will save the signature slot for `Option<T>`.** Therefore, only one machine byte is stored in the `Option<Box<i32>>` memory. 0 is `None` and non-zero is the value of the `Some` envelope.

```rust
// An ordered collection of `T`s.
enum BinaryTree<T> { 
  Empty,
  NonEmpty(Box<TreeNode<T>>),
}

// A part of a BinaryTree.
struct TreeNode<T> { 
  element: T,
  left: BinaryTree<T>,
  right: BinaryTree<T>, 
}
```

![image-20220716091503724](/img/2022-07-05-Programming-Rust/image-20220716091503724.png)

The only way to access the data count is to be safe: the mode of use.

### **Patterns**

The field of an item cannot be accessed directly through the `.` operator. The mode can be matched by a Match expression.

expression produces value, mode consumption value.

Mode Matches each component of a left-to-right comparison mode, checking in turn whether the current value matches it. If not, move to the next mode.

| Mode Type                | Example:               | Annotations                                                  |
| ----------------------- | ------------------ | ----------------------------------------------------- |
| Literal                 |                    |                                                       |
| Range                   |                    |                                                       |
| Wildcard Variable       |                    |                                                       |
| ref variable            |                    |                                                       |
| Binding with subpattern |                    |                                                       |
| Enum pattern            |                    |                                                       |
| Tuple pattern           |                    |                                                       |
| Array pattern           |                    |                                                       |
| Slice pattern           |                    |                                                       |
| Struct pattern          |                    |                                                       |
| Reference               |                    |                                                       |
| Multiple patterns       | `'a' | 'A'`        | In refutable patterns only (match, if let, while let) |
| Guard expression        | `x if x * x <= r2` | In match only (not valid in let, etc.)                |

#### **Literals, Variables, and Wildcards in Patterns**
```rust
let calendar = match settings.get_string("calendar") { 
  "gregorian" => Calendar::Gregorian,
  "chinese" => Calendar::Chinese,
  "ethiopian" => Calendar::Ethiopian,
  other => return parse_error("calendar", other), 
};
```
You can use wildcard `_`.
```rust
let caption = match photo.tagged_pet() 
{
  Pet::Tyrannosaur => "RRRAAAAAHHHHHH",
  Pet::Samoyed => "*dog thoughts*",
  _ => "I'm cute, love me", // generic caption, works for any pet
};
```
Even if you are very sure that nothing else will happen, at least one backup Panic branch must be added:
```rust
// There are many Shapes, but we only support "selecting" 
// either some text, or everything in a rectangular area. 
// You can't select an ellipse or trapezoid.
match document.selection() {
  Shape::TextSpan(start, end) => paint_text_selection(start, end),
  Shape::Rectangle(rect) => paint_rect_selection(rect),
  _ => panic!("unexpected selection type"),
}
```

#### Tuple and Struct Patterns
metagroup mode matching bytes:
```rust
fn describe_point(x: i32, y: i32) -> &'static str { 
  use std::cmp::Ordering::*;
  match (x.cmp(&0), y.cmp(&0)) {
    (Equal, Equal) => "at the origin",
    (_, Equal) => "on the x axis",
    (Equal, _) => "on the y axis",
    (Greater, Greater) => "in the first quadrant",
    (Less, Greater) => "in the second quadrant",
    _ => "somewhere else",
  } 
}
```

The structure model is in brackets:
```rust
match balloon.location {
  Point { x: 0, y: height } =>
    println!("straight up {} meters", height), 
  Point { x: x, y: y } =>
    println!("at ({}m, {}m)", x, y),
}
```

In structure mode matching, `...` can be used to tell Rust you don't care about other fields:
```rust
Some(Account { name, language, .. }) =>
  language.show_custom_greeting(name),
```

#### Array and Slice Patterns
Numerical match:
```rust
fn hsl_to_rgb(hsl: [u8; 3]) -> [u8; 3] { 
  match hsl {
    [_, _, 0] => [0, 0, 0],
    [_, _, 255] => [255, 255, 255],
    ...
  } 
}
```

Slices match:
```rust
fn greet_people(names: &[&str]) { 
  match names {
    [] => { println!("Hello, nobody.") },
    [a] => { println!("Hello, {}.", a) },
    [a, b] => { println!("Hello, {} and {}.", a, b) },
    [a, .., b] => { println!("Hello, everyone from {} to {}.", a, b) }
  } 
}
```

#### Reference Patterns
For references, Rust supports two modes: `ref` and `&`. **Elements of the former borrowing matching value, and the latter matching reference**.

A mode is required for borrowing instead of `move`. Use keyword `ref`.
```rust
match account {
  Account { ref name, ref language, .. } => {
    ui.greet(name, language);
    ui.show_settings(&account); // ok 
  }
}
```

**Use `ref mut` borrowing `mut` Reference** :

```rust
match line_result {
  Err(ref err) => log_error(err),   // `err` is &Error (shared ref) 
  Ok(ref mut line) => {             // `line` is &mut String (mut ref)
    trim_comments(line);            // modify the String in place
    handle(line);
  }
}
```

Matches references in a mode starting with `&`.
```rust
match sphere.center() { 
  &Point3d { x, y, z } => ... // 这里 x, y, z 是值，实现了 Copy trait
}
```
Expression `(x, y)` creates a group of new dollars with two values, while mode `(x, y)` is the opposite: it matches a group of cells and destroys them and takes out two values. The same is true for `&`: Expression `&` creates a reference, `&` matches a reference in mode. In matching references, lifetime is a condition. The `mut` operation cannot be performed on shared references. It cannot move values from references (including `mut` references).

```rust
match friend.borrow_car() {
  Some(&Car { engine, .. }) => // error: can't move out of borrow 这里 engine 没有实现 Copy trait
    ... 
  None => {}
}
```

Amendments:
```rust
Some(&Car { ref engine, .. }) => // ok, engine is a reference
```

You can use `&` mode to obtain the character to which the reference refers:
```rust
match chars.peek() { // chars.peek() 返回 Option<&char>
  Some(&c) => println!("coming up: {:?}", c), 
  None => println!("end of chars"),
}
```

#### Match Guards
```rust
match point_to_hex(click) {
  None => Err("That's not a game space."), 
  Some(hex) => {
    if hex == current_hex {
      Err("You are already there! You must click somewhere else")
    } else { 
      Ok(hex)
    } 
  }
}
```
But Rust also provides match guards, extra conditions that must be true in order for a match arm to apply, written as `if CONDITION`, between the pattern and the arm’s `=>` token:

```rust
match point_to_hex(click) {
  None => Err("That's not a game space."), 
  Some(hex) if hex == current_hex =>
    Err("You are already there! You must click somewhere else"),
  Some(hex) => Ok(hex)
}
```
If the pattern matches, but the condition is false, matching continues with the next arm.

#### Matching Multiple Possibilities
```rust
let at_end = match chars.peek() { 
  Some(&'\r') | Some(&'\n') | None => true, 
  _ => false,
};
```
Or...
```rust
match next_char {
  '0'..='9' => self.read_number(),
  'a'..='z' | 'A'..='Z' => self.read_word(),
  ' ' | '\t' | '\n' => self.skip_whitespace(), 
  _ => self.handle_punctuation(),
}
```

#### Binding with @ Patterns
**`x @ pattern` matches given pattern, but after success it is not based on elements of a matching value to create a variable, but to move the matching value as a whole or copy it to a variable `x`**.

```rust
rect @ Shape::Rect(..) => {
  optimized_paint(&rect)
}
```
`@ ` patterns are also useful with ranges:

```rust
match chars.next() {
  Some(digit @ '0'..='9') => read_number(digit, chars), 
  ...
},
```

#### Where Patterns Are Allowed
The meaning is always the same: instead of just storing a value in a single variable, Rust uses pattern matching to take the value apart.

```rust
// ...unpack a struct into three new local variables
let Track { album, track_number, title, .. } = song; 

// ...unpack a function argument that's a tuple
fn distance_to((x, y): (f64, f64)) -> f64 { ... }

// ...iterate over keys and values of a HashMap
for (id, document) in &cache_map {
  println!("Document #{}: {}", id, document.title);
}

// ...automatically dereference an argument to a closure
// (handy because sometimes other code passes you a reference 
// when you'd rather have a copy)
let sum = numbers.fold(0, |a, &num| a + num);
```
*irrefutable patterns* and *refutable pattern* below.
```rust
 // ...handle just one enum variant specially
if let RoughTime::InTheFuture(_, _) = user.date_of_birth() { 
  user.set_time_traveler(true);
}

// ...run some code only if a table lookup succeeds
if let Some(document) = cache_map.get(&id) { 
  return send_cached_response(document);
}

// ...repeatedly try something until it succeeds
while let Err(err) = present_cheesy_anti_robot_task() { 
  log_robot_attempt(err);
  // let the user try again (it might still be a human)
}

// ...manually loop over an iterator
while let Some(_) = lines.peek() { 
  read_paragraph(&mut lines);
}
```

#### Populating a Binary Tree
```rust
enum BinaryTree<T> {
    Empty,
    NonEmpty(Box<TreeNode<T>>),
}

struct TreeNode<T> {
    element: T,
    left: BinaryTree<T>,
    right: BinaryTree<T>,
}

impl<T: Ord>  BinaryTree<T> {
    fn add(&mut self, value: T) {
        match *self {
            BinaryTree::Empty =>
                *self = BinaryTree::NonEmpty(Box::new(TreeNode{
                    element: value,
                    left: BinaryTree::Empty,
                    right: BinaryTree::Empty,
                })),
            BinaryTree::NonEmpty(ref mut node) =>
                if value <= node.element {
                    node.left.add(value);
                } else {
                    node.right.add(value);
                }
        }
    }
}

fn main() {
    let mut tree = BinaryTree::Empty;
    tree.add("Mercury");
    tree.add("Venus");
}
```
## **Chapter 11. Traits and Generics**

Rust supports polymorphism with two related features: **traits** and **generics**.

Generics and traits are closely related: generic functions use traits in bounds to spell out what types of arguments they can be applied to. So we’ll also talk about **how `&mut dyn Write` and `<T: Write>` are similar, how they’re different**, and how to choose between these two ways of using traits.

### **Using Traits**

* A value that implements `std::io::Write` can write out bytes.
* A value that implements `std::iter::Iterator` can produce a sequence of values.
* A value that implements `std::clone::Clone` can make clones of itself in memory.
* A value that implements `std::fmt::Debug` can be printed using println!() with the {:?} format specifier.

Trait itself has to be in the field. Otherwise, all Trait's methods are hidden.

But since Rust makes you import the traits you plan to use, crates are free to take advantage of this superpower. To get a conflict, you’d have to import two traits that add a method with the same name to the same type. This is rare in practice. (If you do run into a conflict, you can spell out what you want using fully qualified method syntax, covered later in the chapter.)

The reason **Clone and Iterator** methods work without any special imports is that they’re always in scope by default: they’re part of **the standard prelude**, names that Rust automatically imports into every module.

#### **Trait Objects**

Rust doesn’t permit variables of type dyn Write:

```rust
use std::io::Write;

let mut buf: Vec<u8> = vec![];
let writer: dyn Write = buf; // error: `Write` does not have a constant size
```

A variable’s size has to be known at compile time, and types that implement Write can be any size.

```rust
let mut buf: Vec<u8> = vec![];
let writer: &mut dyn Write = &mut buf; // ok
```

A reference to a trait type, like writer, is called a ***trait object***. Like any other reference, a trait object points to some value, it has a lifetime, and it can be either mut or shared.

#### **Trait object layout**

In memory, **a trait object is a fat pointer** consisting of a pointer to the value, plus a pointer to a table representing that value’s type. **Each trait object therefore takes up two machine words.**

![image-20220716142028472](/img/2022-07-05-Programming-Rust/image-20220716142028472.png)

 In Rust, as in C++, **the vtable is generated once, at compile time**, and shared by all objects of the same type. Everything shown in the darker shade in Figure 11-1, **including the vtable, is a private implementation** detail of Rust. Again, these aren’t fields and data structures that you can access directly. Instead, the language automatically uses the vtable when you call a method of a trait object, to determine which implementation to call.

Rust automatically converts ordinary references into trait objects when needed. 

```rust
let mut local_file = File::create("hello.txt")?; 
say_hello(&mut local_file)?;
```

Likewise, Rust will happily convert a `Box<File>` to a `Box<dyn Write>`, a value that owns a writer in the heap:

```rust
let w: Box<dyn Write> = Box::new(local_file);
```

This kind of conversion is the only way to create a trait object. What the compiler is actually doing here is very simple. At the point where the conversion happens, Rust knows the referent’s true type (in this case, File), so it just adds the address of the appropriate vtable, turning the regular pointer into a fat pointer.

#### **Generic Functions and Type Parameters**
```rust
fn say_hello(out: &mut dyn Write)   // plain function
fn say_hello<W: Write>(out: &mut W) // generic function
```
```rust
fn say_hello<W: Write>(out: &mut W) // generic function

say_hello(&mut local_file)?; // calls say_hello::<File>
say_hello(&mut bytes)?; // calls say_hello::<Vec<u8>>
```

This process is known as ***monomorphization***, and the compiler handles it all automatically.

```rust
// calling a generic method collect<C>() that takes no arguments 
let v1 = (0 .. 1000).collect();             // error: can't infer type
let v2 = (0 .. 1000).collect::<Vec<i32>>(); // ok
```

```rust
fn run_query<M, R>(data: &DataSet, map: M, reduce: R) -> Results 
  where M: Mapper + Serialize,
        R: Reducer + Serialize
{ ... }
```
lifetime Parameters:
```rust
/// Return a reference to the point in `candidates` that's
/// closest to the `target` point.
fn nearest<'t, 'c, P>(target: &'t P, candidates: &'c [P]) -> &'c P
  where P: MeasureDistance 
{
  ... 
}
```
lifetime won't affect the machine code in any way.

All the features introduced in this section—bounds, where clauses, lifetime parameters, and so forth—**can be used on all generic items**, not just functions.

#### Which to Use
```rust
trait Vegetable { 
  ...
}

struct Salad<V: Vegetable> { 
  veggies: Vec<V>
}
```
The salad structure is performed in a generic function, but only in one vegetable.

Vec may not be used directly, given the large differences in the size of the vegetable values.
```rust
struct Salad {
  veggies: Vec<dyn Vegetable> // error: `dyn Vegetable` does
                              // not have a constant size
}
```
This can be achieved by:

```rust
struct Salad {
  veggies: Vec<Box<dyn Vegetable>>
}
```

Another possible reason to use trait objects is to reduce the total amount of compiled code. 

So there are three advantages to choosing a generic function without considering both salads or low-resource environments:
* The first discovery is **speed**. The dynamic search time is eliminated by static distribution.
* The second advantage of generics is that **not every trait can support trait objects**.
* The third advantage of generics is that it’s easy to **bound a generic type parameter with several traits at once**, as our top_ten function did when it required its T parameter to implement Debug + Hash + Eq. Trait objects can’t do this: types like &mut (dyn Debug + Hash + Eq) aren’t supported in Rust. (You can work around this with subtraits, defined later in this chapter, but it’s a bit involved.)

### Defining and Implementing Traits
DEFINIT:
```rust
/// A trait for characters, items, and scenery -
/// anything in the game world that's visible on screen. 
trait Visible {
  /// Render this object on the given canvas.
  fn draw(&self, canvas: &mut Canvas);
  /// Return true if clicking at (x, y) should /// select this object.
  fn hit_test(&self, x: i32, y: i32) -> bool;
}
```
Enter the tripit, with `impl TraitName for Type`.

Everything defined in a trait `impl` must actually be a feature of the trait.

The assistive method, which is not in the Trait, is to be implemented in the `impl Type`. It can also be called upon when it is achieved in the Trait.

#### Default Methods

Trait's default is achieved:

```rust
trait Write {
  fn write(&mut self, buf: &[u8]) -> Result<usize>; 
  fn flush(&mut self) -> Result<()>;

  fn write_all(&mut self, buf: &[u8]) -> Result<()> { 
    let mut bytes_written = 0;
    while bytes_written < buf.len() {
      bytes_written += self.write(&buf[bytes_written..])?;
    }
    Ok(()) 
  }
  ... 
}
```

#### **Traits and Other People’s Types**

Rust lets you implement any trait on any type, as long as **either the trait or the type is introduced in the current crate**.

The sole purpose of this particular trait is to add a method to an existing type, char. This is called an ***extension trait***.

```rust
trait IsEmoji {
  fn is_emoji(&self) -> bool;
}

/// Implement IsEmoji for the built-in character type.
impl IsEmoji for char {
  fn is_emoji(&self) -> bool {
    ... 
  }
}
assert_eq!('$'.is_emoji(), false);
```

You can even use a generic impl block to add an extension trait to a whole family of types at once.
```rust
/// You can write HTML to any std::io writer.
impl<W: Write> WriteHtml for W {
  fn write_html(&mut self, html: &HtmlDocument) -> io::Result<()> {
    ... 
  }
}
```
We said earlier that when you implement a trait, either the trait or the type must be new in the current crate. This is called the **orphan rule**. It helps Rust ensure that trait implementations are unique. 

#### Self in Traits
```rust
pub trait Clone {
  fn clone(&self) -> Self;
  ...
}
```
As a type of return, Self means that the type of `x.clone()` is the type of `x`, regardless of the type.

**The use of the Self type tripit does not coexist with the trip objects.**

```rust
pub trait Spliceable {
  fn splice(&self, other: &Self) -> Self;
}

// error: the trait `Spliceable` cannot be made into an object
fn splice_anything(left: &dyn Spliceable, right: &dyn Spliceable) { 
  let combo = left.splice(right);
  // ...
}
```
Rust rejects this code because it has no way to type-check the call `left.splice(right)`. The whole point of trait objects is that the type isn’t known until run time. Rust has no way to know at compile time if left and right will be the same type, as required.

```rust
pub trait MegaSpliceable {
  fn splice(&self, other: &dyn MegaSpliceable) -> Box<dyn MegaSpliceable>;
}
```
There’s no problem type-checking calls to this `.splice()` method because the type of the argument other is not required to match the type of self, as long as both types are MegaSpliceable.

#### Subtraits
```rust
/// Someone in the game world, either the player or some other 
/// pixie, gargoyle, squirrel, ogre, etc.
trait Creature: Visible {
  fn position(&self) -> (i32, i32); 
  fn facing(&self) -> Direction; 
  ...
}
```
Here, we say that **Creature is a subtrait of Visible**, and that Creature is Visible’s supertrait.

But in Rust, **a subtrait does not inherit the associated items of its supertrait**; each trait still needs to be in scope if you want to call its methods.

In fact, **Rust’s subtraits are really just a shorthand for a bound on Self**. A definition of Creature like this is exactly equivalent to the one shown earlier:
```rust
trait Creature where Self: Visible { 
  ...
}
```

#### Type-Associated Functions
Traits can include type-associated functions, Rust’s analog to static methods:
```rust
trait StringSet {
  /// Return a new empty set. 
  fn new() -> Self; // 没有 self 参数

  /// Return a set that contains all the strings in `strings`.
  fn from_slice(strings: &[&str]) -> Self; // 没有 self 参数

  /// Find out if this set contains a particular `value`.
  fn contains(&self, string: &str) -> bool;

  /// Add a string to this set.
  fn add(&mut self, string: &str); 
}
```
If you want to use `&dyn StringSet` trait objects, you must change the trait, adding the bound where `Self: Sized` to each associated function that doesn’t take a self argument by reference:
```rust
trait StringSet { 
  fn new() -> Self
    where Self: Sized;
  
  fn from_slice(strings: &[&str]) -> Self
    where Self: Sized;
  
  fn contains(&self, string: &str) -> bool;
  
  fn add(&mut self, string: &str); 
}
```
**With these additions, StringSet trait objects are allowed; they still don’t support `new` or `from_slice`, but you can create them and use them to call `.contains()` and `.add()`.**

### Fully Qualified Method Calls
```rust
"hello".to_string()

str::to_string("hello")

ToString::to_string("hello")

<str as ToString>::to_string("hello") // a fully qualified method call
```
With fully qualified calls, you can say exactly which method you mean, and that can help in a few odd cases:
* When two methods have the same name.
  ```rust
  outlaw.draw(); // error: draw on screen or draw pistol? 
  
  Visible::draw(&outlaw);   // ok: draw on screen
  HasPistol::draw(&outlaw); // ok: corral
  ```
* When the type of the self argument can’t be inferred:
  ```rust
  let zero = 0; // type unspecified; could be `i8`, `u8`, ...
  
  zero.abs();     // error: can't call method `abs` 
                  // on ambiguous numeric type
  
  i64::abs(zero); // ok
  ```
* When using the function itself as a function value:
  ```rust
  let words: Vec<String> =
    line.split_whitespace()     // iterator produces &str values
      .map(ToString::to_string) // ok 
      .collect();
  ```
* When calling trait methods in macros.

### Traits That Define Relationships Between Types

Traits can also be used in situations where there are multiple types that have to work together. They can describe relationships between types.

#### Associated Types (or How Iterators Work)

```rust
pub trait Iterator {
	type Item;
	fn next(&mut self) -> Option<Self::Item>;
	... 
}
```
The first feature of this trait, `type Item;`, is an associated type.

```rust
use std::fmt::Debug;
fn dump<I>(iter: I)
  where I: Iterator, I::Item: Debug
{
  ...
}
```

trait object:
```rust
fn dump(iter: &mut dyn Iterator<Item=String>) { 
  for (index, s) in iter.enumerate() {
  	println!("{}: {:?}", index, s);
  }
}
```

#### Generic Traits (or How Operator Overloading Works)
```rust
/// std::ops::Mul, the trait for types that support `*`.
pub trait Mul<RHS> {
  /// The resulting type after applying the `*` operator 
  type Output;
  
  /// The method for the `*` operator
  fn mul(self, rhs: RHS) -> Self::Output; 
}
```

The type parameter here means the same thing that it means on a struct or function: **Mul is a generic trait, and its instances `Mul<f64>`, `Mul<String>`, `Mul<Size>`, etc., are all different traits**.

Generic traits get a special dispensation when it comes to the orphan rule: **you can implement a foreign trait for a foreign type**, so long as one of the trait’s type parameters is a type defined in the current crate. 

```rust
pub trait Mul<RHS=Self> { 
  ...
}
```
The syntax `RHS=Self` means that RHS defaults to Self. If I write `impl Mul for Complex`, without specifying Mul’s type parameter, it means impl `Mul<Complex> for Complex`. In a bound, if I write `where T: Mul`, it means where `T: Mul<T>`.

#### impl Trait
```rust
use std::iter;
use std::vec::IntoIter;
fn cyclical_zip(v: Vec<u8>, u: Vec<u8>) ->
  iter::Cycle<iter::Chain<IntoIter<u8>, IntoIter<u8>>> { 			 					             
  v.into_iter().chain(u.into_iter()).cycle()
}
```
It's too cumbersome to write:
```rust
fn cyclical_zip(v: Vec<u8>, u: Vec<u8>) -> Box<dyn Iterator<Item=u8>> { 
    Box::new(v.into_iter().chain(u.into_iter()).cycle())
}
```
But this is dynamic distribution, affecting efficiency. `impl Trait` is available.
```rust
fn cyclical_zip(v: Vec<u8>, u: Vec<u8>) -> impl Iterator<Item=u8> { 
  v.into_iter().chain(u.into_iter()).cycle()
}
```

```rust
fn make_shape(shape: &str) -> impl Shape { 
  match shape {
    "circle" => Circle::new(),
    "triangle" => Triangle::new(), // error: incompatible types 
    "shape" => Rectangle::new(),
  } 
}
```
It’s important to note that **Rust doesn’t allow trait methods to use `impl Trait` return values**.

```rust
fn print<T: Display>(val: T) { 
  println!("{}", val);
}

fn print(val: impl Display) { 
  println!("{}", val);
}
```
There is one important exception. Using generics allows callers of the function to specify the type of the generic arguments, like `print::<i32>(42)`, while using impl Trait does not.

#### Associated Consts
```RUST
trait Greet {
  const GREETING: &'static str = "Hello"; 
  fn greet(&self) -> String;
}
```

```rust
fn fib<T: Float + Add<Output=T>>(n: usize) -> T { 
  match n {
    0 => T::ZERO,
    1 => T::ONE,
    n => fib::<T>(n - 1) + fib::<T>(n - 2)
  } 
}
```

### Reverse-Engineering Bounds
And fight with the compiler, plus the Bounds.
```rust
use std::ops::{Add, Mul};

fn dot<N>(v1: &[N], v2: &[N]) -> N
where N: Add<Output=N> + Mul<Output=N> + Default + Copy 
{
  let mut total = N::default(); 
  for i in 0 .. v1.len() {
    total = total + v1[i] * v2[i];
  }
  total
}

#[test]
fn test_dot() {
  assert_eq!(dot(&[1, 2, 3, 4], &[1, 1, 1, 1]), 10); 
  assert_eq!(dot(&[53.0, 7.0], &[1.0, 5.0]), 88.0);
}
```

Or use a third-party library `num`.
```rust
use num::Num;

fn dot<N: Num + Copy>(v1: &[N], v2: &[N]) -> N { 
  let mut total = N::zero();
  for i in 0 .. v1.len() {
    total = total + v1[i] * v2[i];
  }
  total
}
```

Why does Rust design it like this? Why don't you mimic the Duck Type? The advantages of this design are:
* A broad code can be made capable of forward compatibility.
* You know where the trouble is if you can keep it through the compiler.
* Perhaps the most important advantage of clearly writing binding is that they exist both in codes and in documents.

### Traits as a Foundation
Traits are one of the main organizing features in Rust, and with good reason. There’s nothing better to design a program or library around than a good interface.

## **Chapter 12. Operator Overloading**

The traits for operator overloading fall into a few categories depending on what part of the language they support.

| Category                 | Trait                  | Operator                               |
| -------------------- | ---------------------- | ------------------------------------ |
| Unary operators      | std::ops::Neg          | `-x`                                 |
|                      | std::ops::Not          | `!x`                                 |
| Arithmetic operators | std::ops::Add          | `x + y`                              |
|                      | std::ops::Sub          | `x - y`                              |
|                      | std::ops::Mul          | `x * y`                              |
|                      | std::ops::Div          | `x / y`                              |
|                      | std::ops::Rem          | `x % y`                              |
| Bitwise operators    | std::ops::BitAnd       | `x & y`                              |
|                      | std::ops::BitOr        | `x | y`                              |
|                      | std::ops::BitXor       | `x ^ y`                              |
|                      | std::ops::Shl          | `x << y`                             |
|                      | std::ops::Shr          | `x >> y`                             |
| Compound assignment  | std::ops::AddAssign    | `x += y`                             |
| arithmetic operators | std::ops::SubAssign    | `x -= y`                             |
|                      | std::ops::MulAssign    | `x *= y`                             |
|                      | std::ops::DivAssign    | `x /= y`                             |
|                      | std::ops::RemAssign    | `x %= y`                             |
| Compound assignment  | std::ops::BitAddAssign | `x &= y`                             |
| bitwise operators    | std::ops::BitOrAssign  | `x |= y`                             |
|                      | std::ops::BitXorAssign | `x ^= y`                             |
|                      | std::ops::ShlAssign    | `x <<= y`                            |
|                      | std::ops::ShrAssign    | `x >>= y`                            |
| Comparison           | std::cmp::PartialEq    | `x == y`, `x != y`                   |
|                      | std::cmp::PartialOrd   | `x < y`, `x <= y`, `x > y`, `x >= y` |
| Indexing             | std::ops::Index        | `x[y]`、`&x[y]`                      |
|                      | std::ops::IndexMut     | `x[y] = z`、`&mut x[y]`              |

### **Arithmetic and Bitwise Operators**

`std::ops::Add` Definitions:

```rust
trait Add<Rhs = Self> { 
  type Output;
  fn add(self, rhs: Rhs) -> Self::Output; 
}
```

Achieved:

```rust
use std::ops::Add;

impl<T> Add for Complex<T> 
  where T: Add<Output = T>, 
{
  type Output = Self;
  fn add(self, rhs: Self) -> Self {
    Complex {
      re: self.re + rhs.re, 
      im: self.im + rhs.im,
    } 
  }
}
```

Mixed realization, plus left and right do not require the same type:

```rust
use std::ops::Add;

impl<L, R> Add<Complex<R>> for Complex<L> 
  where L: Add<R>, {
    type Output = Complex<L::Output>;
    fn add(self, rhs: Complex<R>) -> Self::Output {
      Complex {
        re: self.re + rhs.re, 
        im: self.im + rhs.im,
      } 
    }
}
```

#### **Unary Operators**

Note that ! complements bool values and performs a bitwise complement (that is, flips the bits) when applied to integers; it plays the role of both the ! and ~ operators from C and C++.

```rust
trait Neg { 
  type Output;
  fn neg(self) -> Self::Output; 
}

trait Not { 
  type Output;
  fn not(self) -> Self::Output; 
}
```

Achievement of a complex number:

```rust
use std::ops::Neg;
impl<T> Neg for Complex<T> 
  where T: Neg<Output = T>, 
{
  type Output = Complex<T>; 
  fn neg(self) -> Complex<T> {
    Complex {
      re: -self.re,
      im: -self.im,
    }
  } 
}
```

#### **Binary Operators**

All of Rust’s numeric types implement the arithmetic operators. Rust’s integer types and bool implement the bitwise operators. There are also implementations that accept references to those types as either or both operands.

You can use the + operator to concatenate a String with a &str slice or another String. However, Rust does not permit the left operand of + to be a &str, to discourage building up long strings by repeatedly concatenating small pieces on the left. (This performs poorly, requiring time quadratic in the final length of the string.) 

#### **Compound Assignment Operators**

A compound assignment expression is one like `x += y` or `x &= y`: it takes two operands, performs some operation on them like addition or a bitwise AND, and stores the result back in the left operand. In Rust, t**he value of a compound assignment expression is always `()`, never the value stored**.

Many languages have operators like these and usually define them as shorthand for expressions like `x = x + y` or `x = x & y`. However, Rust doesn’t take that approach. Instead, **`x += y` is shorthand for the method call `x.add_assign(y)`, where `add_assign` is the sole method of the `std::ops::AddAssign` trait**:

```rust
trait AddAssign<Rhs = Self> {
  fn add_assign(&mut self, rhs: Rhs);
}
```

The built-in trait for a compound assignment operator is **completely independent** of the built-in trait for the corresponding binary operator. 

### **Equivalence Comparisons**

```rust
pub trait PartialEq<Rhs: ?Sized = Self> {
    /// This method tests for `self` and `other` values to be equal, and is used
    /// by `==`.
    #[must_use]
    #[stable(feature = "rust1", since = "1.0.0")]
    fn eq(&self, other: &Rhs) -> bool;

    /// This method tests for `!=`.
    #[inline]
    #[must_use]
    #[stable(feature = "rust1", since = "1.0.0")]
    #[default_method_body_is_const]
    fn ne(&self, other: &Rhs) -> bool {
        !self.eq(other)
    }
}
```

Quick achieve with attributes:

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
struct Complex<T> { 
  ...
}
```

Rust’s automatically generated implementation is essentially identical to our hand-written code, comparing each field or element of the type in turn.

This means that comparing non-Copy values like Strings, Vecs, or HashMaps doesn’t cause them to be moved, which would be troublesome:

```rust
let s = "d\x6fv\x65t\x61i\x6c".to_string();
let t = "\x64o\x76e\x74a\x69l".to_string(); 
assert!(s == t); // s and t are only borrowed...

// ... so they still have their values here.
assert_eq!(format!("{} {}", s, t), "dovetail dovetail");
```

Why is this trait called PartialEq? The traditional mathematical definition of an *equivalence relation*, of which equality is one instance, imposes three requirements. For any values x and y:

* If x = is true, then y = must be true as well. In other words, swaping the two sides of an equality company doesn't expect the result.

* Transitivity: If x == y and y == z, then it must be the case thatx == z. Given any chain of values, each equal to the next, each value in the chain is directly equal to every other. Equality is contagious.

* It must always be true that x = x.

**`PartialEq` has achieved only the first two, self-reversible.** e. g. `f32` and `f64` are not enough. `0.0/0.0` produces non-numbered values `NaN`.

```rust
assert!(f64::is_nan(0.0 / 0.0)); 
assert_eq!(0.0 / 0.0 == 0.0 / 0.0, false); 
assert_eq!(0.0 / 0.0 != 0.0 / 0.0, true);

assert_eq!(0.0 / 0.0 < 0.0 / 0.0, false); 
assert_eq!(0.0 / 0.0 > 0.0 / 0.0, false); 
assert_eq!(0.0 / 0.0 <= 0.0 / 0.0, false); 
assert_eq!(0.0 / 0.0 >= 0.0 / 0.0, false);
```

`Eq` Trait：

```rust
trait Eq: PartialEq<Self> {}
```

You can also use properties to achieve it quickly:

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq)]
struct Complex<T> { 
  ...
}
```

### **Ordered Comparisons**

`std::cmp::PartialOrd`：

```rust
trait PartialOrd<Rhs = Self>: PartialEq<Rhs> 
where
      Rhs: ?Sized,
{
  fn partial_cmp(&self, other: &Rhs) -> Option<Ordering>;
  
  fn lt(&self, other: &Rhs) -> bool { ... } 
  fn le(&self, other: &Rhs) -> bool { ... } 
  fn gt(&self, other: &Rhs) -> bool { ... } 
  fn ge(&self, other: &Rhs) -> bool { ... }
}
```

```rust
pub enum Ordering {
    /// An ordering where a compared value is less than another.
    #[stable(feature = "rust1", since = "1.0.0")]
    Less = -1,
    /// An ordering where a compared value is equal to another.
    #[stable(feature = "rust1", since = "1.0.0")]
    Equal = 0,
    /// An ordering where a compared value is greater than another.
    #[stable(feature = "rust1", since = "1.0.0")]
    Greater = 1,
}
```

But if partial_cmp returns None, that means self and other are unordered with respect to each other: neither is greater than the other, nor are they equal.  Among all of Rust’s primitive types, only comparisons between floating-point values ever return None: specifically, **comparing a NaN (not-a-number) value with anything else returns None**.

If you know that values of two types **are always ordered with respect to each other**, then you can implement the stricter `std::cmp::Ord` trait:

```rust
pub trait Ord: Eq + PartialOrd<Self> {
  /// This method returns an [`Ordering`] between `self` and `other`.
  ///
  /// By convention, `self.cmp(&other)` returns the ordering matching the expression
  /// `self <operator> other` if true.
  ///
  /// # Examples
  ///
  /// ```
  /// use std::cmp::Ordering;
  ///
  /// assert_eq!(5.cmp(&10), Ordering::Less);
  /// assert_eq!(10.cmp(&5), Ordering::Greater);
  /// assert_eq!(5.cmp(&5), Ordering::Equal);
  /// ```
  #[must_use]
  #[stable(feature = "rust1", since = "1.0.0")]
  fn cmp(&self, other: &Self) -> Ordering;
  // ...
}
```

Almost all types that implement PartialOrd should also implement Ord. In the standard library, **f32 and f64 are the only exceptions to this rule**.

**Sort should achieve both `Partial Ord` and `Ord`**  .You might want to sort by upper bound, for instance, and it’s easy to do that with  `sort_by_key` :

```rust
intervals.sort_by_key(|i| i.upper);
```

**The `Reverse` wrapper type** takes advantage of this by implementing `Ord` with a method that simply inverts any ordering. 

```rust
use std::cmp::Reverse; 
intervals.sort_by_key(|i| Reverse(i.lower));
```

### **Index and IndexMut**

On any other type, the expression `a[i]` is normally shorthand for `*a.index(i)`, where index is a method of the `std::ops::Index` trait. However, if the expression is being assigned to or borrowed mutably, it’s instead shorthand for `*a.index_mut(i)`, a call to the method of the `std::ops::IndexMut` trait.

```rust
trait Index<Idx> {
  type Output: ?Sized;
  fn index(&self, index: Idx) -> &Self::Output;
}

trait IndexMut<Idx>: Index<Idx> {
  fn index_mut(&mut self, index: Idx) -> &mut Self::Output;
}
```

You can refer to a subslice with an expression like `a[i..j]` because they also implement `Index<Range<usize>>`. That expression is shorthand for:

```rust
*a.index(std::ops::Range { start: i, end: j })
```

```rust
use std::collections::HashMap; 

let mut m = HashMap::new(); 
// HashMap<&str, i32>, 实现了 Index<&str> trait
m.insert("十", 10); 
m.insert("百", 100); 
m.insert("千", 1000); 
m.insert("万", 1_0000); 
m.insert("億", 1_0000_0000);
assert_eq!(m["十"], 10); 
assert_eq!(m["千"], 1000);

// 等价于
use std::ops::Index; 
assert_eq!(*m.index("十"), 10); 
assert_eq!(*m.index("千"), 1000);
```

The Index trait’s associated type `Output` specifies what type an indexing expression produces: for our HashMap, the Index implementation’s Output type is `i32`.

Rust automatically selects `index_mut` when the indexing expression occurs in a context where it’s necessary. 

```rust
let mut desserts =
  vec!["Howalon".to_string(), "Soan papdi".to_string()];
desserts[0].push_str(" (fictional)");
desserts[1].push_str(" (real)");
```

The last two lines are the same code as the following:

```rust
use std::ops::IndexMut; 
(*desserts.index_mut(0)).push_str(" (fictional)"); (*desserts.index_mut(1)).push_str(" (real)");
```

One limitation of `IndexMut` is that, by design, it **must return a mutable reference to some value**.

The most common use of indexing is **for collections**. 

This is how `Index` and `IndexMut` implementations are supposed to behave: **out-of-bounds access is detected and causes a panic**, the same as when you index an array, slice, or vector out of bounds.

### **Other Operators**

**Not all operators can be overloaded in Rust**. As of Rust 1.50, **the error-checking `?` operator** works only with Result and Option values, though work is in progress to expand this to user-defined types as well. Similarly, **the logical operators `&&` and `||`** are limited to Boolean values only. **The `..` and `..=` operators** always create a struct representing the range’s bounds, **the `&` operator** always borrows references, and **the `=` operator** always moves or copies values. None of them can be overloaded.

Rust **does not support overloading the function call operator, `f(x)`**. Instead, when you need a callable value, you’ll typically just write a closure. 

## **Chapter 13. Utility Traits**

*Language extension traits*

* Drop, Deref and DerefMut
* From and Into

*Marker traits*

* Sized
* Copy

*Public vocabulary traits*

* Default
* AsRef, AsMut, Borrow and BorrowMut
* TryFrom and TryInto
* ToOwned

| Trait                                     | Description                                                  |
| ----------------------------------------- | ------------------------------------------------------------ |
| [Drop](#drop)                                  | Destructors. Cleanup code that Rust runs automatically whenever a value is dropped. |
| [Sized](#sized)                                 | Marker trait for types with a fixed size known at compile time, as opposed to types (such as slices) that are dynamically sized. |
| [Clone](#clone)                                 | Types that support cloning values.                           |
| [Copy](#copy)                                  | Marker trait for types that can be cloned simply by making a byte-for-byte copy of the memory containing the value. |
| [Deref and DerefMut](#deref-and-derefmut) | Traits for smart pointer types.                              |
| [Default](#default)                               | Types that have a sensible “default value.”                  |
| [AsRef and AsMut](#asref-and-asmut)                       | Conversion traits for borrowing one type of reference from another. |
| [Borrow and BorrowMut](#borrow-and-borrowmut)                  | Conversion traits, like AsRef/AsMut, but additionally guaranteeing consistent hashing, ordering, and equality. |
| [From and Into](#from-and-into)                         | Conversion traits for transforming one type of value into another. |
| [TryFrom and TryInto](#tryfrom-and-tryinto)                   | Conversion traits for transforming one type of value into another, for transformations that might fail. |
| [ToOwned](#toowned)                               | Conversion trait for converting a reference to an owned value. |

### Drop

`std::ops::Drop` trait

```rust
trait Drop {
  fn drop(&mut self);
}
```

**This implicit invocation of drop is the only way to call that method**; if you try to invoke it explicitly yourself, Rust flags that as an error.

If a variable’s value gets moved elsewhere, so that the variable is uninitialized when it goes out of scope, then Rust will not try to drop that variable: there is no value in it to drop. Although a value may be moved from place to place, **Rust drops it only once**.

You usually won’t need to implement `std::ops::Drop` unless you’re defining **a type that owns resources Rust doesn’t already know about**.

**If a type implements `Drop`, it cannot implement the `Copy` trait**. If a type is Copy, that means that simple byte-for-byte duplication is sufficient to produce an independent copy of the value. But it is typically a mistake to call the same drop method more than once on the same data.

The standard prelude includes a function to drop a value, drop, but its definition is anything but magical:

```rust
fn drop<T>(_x: T) { }
```

Get ownership from the caller, and then do nothing. Rust will know the value of `_x` when you go beyond the field, the same as the value of the other variables.

### **Sized**

A *sized type* is one whose values all have the same size in memory. 

All sized types implement the `std::marker::Sized` trait, which has no methods or associated types. Rust implements it automatically for all types to which it applies; **you can’t implement it yourself**. The only use for `Sized` is as a bound for type variables: a bound like **`T: Sized`** requires T to be a type whose size is known at compile time. Traits of this sort are called ***marker traits***, because the Rust language itself uses them to mark certain types as having characteristics of interest.

**Rust can’t store unsized values in variables or pass them as arguments**. You can only deal with them through pointers like `&str` or `Box<dyn Write>`, which themselves are sized.

In fact, this is necessary so often that it is the implicit default in Rust: if you write struct `S<T> { ... }`, Rust understands you to mean struct `S<T: Sized> { ... }`. If you do not want to constrain T this way, you must explicitly opt out, writing `struct S<T: ?Sized> { ... }`. The `?Sized` syntax is specific to this case and means “**not necessarily Sized**.” For example, if you write struct `S<T: ?Sized> { b: Box<T> }`, then Rust will allow you to write `S<str>` and ` S<dyn Write>`, where the box becomes a fat pointer, as well as `S<i32>` and `S<String>`, where the box is an ordinary pointer.

Aside from slices and trait objects, there is one more kind of unsized type. **A struct type’s last field (but only its last) may be unsized, and such a struct is itself unsized**. 

```rust
#[cfg_attr(not(test), rustc_diagnostic_item = "Rc")]
#[stable(feature = "rust1", since = "1.0.0")]
#[rustc_insignificant_dtor]
pub struct Rc<T: ?Sized> {
    ptr: NonNull<RcBox<T>>,
    phantom: PhantomData<RcBox<T>>,
}

// This is repr(C) to future-proof against possible field-reordering, which
// would interfere with otherwise safe [into|from]_raw() of transmutable
// inner types.
#[repr(C)]
struct RcBox<T: ?Sized> {
    strong: Cell<usize>,
    weak: Cell<usize>,
    value: T,
}
```

### **Clone**

`std::clone::Clone`

```rust
pub trait Clone: Sized {
    /// Returns a copy of the value.
    ///
    /// # Examples
    ///
    /// ```
    /// # #![allow(noop_method_call)]
    /// let hello = "Hello"; // &str implements Clone
    ///
    /// assert_eq!("Hello", hello.clone());
    /// ```
    #[stable(feature = "rust1", since = "1.0.0")]
    #[must_use = "cloning is often expensive and is not expected to have side effects"]
    fn clone(&self) -> Self;

    /// Performs copy-assignment from `source`.
    ///
    /// `a.clone_from(&b)` is equivalent to `a = b.clone()` in functionality,
    /// but can be overridden to reuse the resources of `a` to avoid unnecessary
    /// allocations.
    #[inline]
    #[stable(feature = "rust1", since = "1.0.0")]
    #[default_method_body_is_const]
    #[cfg_attr(not(bootstrap), allow(drop_bounds))] // FIXME remove `~const Drop` and this attr when bumping
    fn clone_from(&mut self, source: &Self)
    where
        Self: ~const Drop + ~const Destruct,
    {
        *self = source.clone()
    }
}
```

The `clone_from` method changes `self` to a copy of `source`. The default definition of this method simply clones `source` and then transfers a copy to `*self`. Statement `s = t.clone();` must first clone `t`, clear the original value of `s` and then transfer the cloning value to `s`. This involves a stack of allocations and a stack of releases. In the generic code, `clone_from` should be used to the extent possible so that this optimization can be applied where possible.

Plus `#[derive(Clone)]` Achieved.

`Clone`: `std::sync::Mutex`, `stf::file::File` (but an `try_clone()` method is provided).

### **Copy**

A type is `Copy` if it implements the `std::marker::Copy` marker trait, which is defined as follows:

```rust
pub trait Copy: Clone {
    // Empty.
}
```

But because `Copy` is a marker trait with special meaning to the language, Rust permits a type to implement `Copy` only if **a shallow byte-for-byte copy** is all it needs. Types that own any other resources, like heap buffers or operating system handles, cannot implement `Copy`. **Any type that implements the `Drop` trait cannot be `Copy`**. Rust presumes that if a type needs special cleanup code, it must also require special copying code and thus can’t be `Copy`.

As with `Clone`, you can ask Rust to derive Copy for you, using `#[derive(Copy)]`. You will often see both derived at once, with `#[derive(Copy, Clone)]`.

### **Deref and DerefMut**

`std::ops::Deref`

```rust
#[lang = "deref"]
#[doc(alias = "*")]
#[doc(alias = "&*")]
#[stable(feature = "rust1", since = "1.0.0")]
#[rustc_diagnostic_item = "Deref"]
pub trait Deref {
    /// The resulting type after dereferencing.
    #[stable(feature = "rust1", since = "1.0.0")]
    #[rustc_diagnostic_item = "deref_target"]
    #[lang = "deref_target"]
    type Target: ?Sized;

    /// Dereferences the value.
    #[must_use]
    #[stable(feature = "rust1", since = "1.0.0")]
    #[rustc_diagnostic_item = "deref_method"]
    fn deref(&self) -> &Self::Target;
}
```

`std::ops::DerefMut`

```rust
#[lang = "deref_mut"]
#[doc(alias = "*")]
#[stable(feature = "rust1", since = "1.0.0")]
pub trait DerefMut: Deref {
    /// Mutably dereferences the value.
    #[stable(feature = "rust1", since = "1.0.0")]
    fn deref_mut(&mut self) -> &mut Self::Target;
}
```

Since the methods return a reference with the same lifetime as `&self`, **`self` remains borrowed for as long as the returned reference lives**.

Since `deref` accepts the `&self` reference and returns the `&Self::Target` reference, Rust automatically converts the former type of reference to the latter. In other words, **If you insert an `deref` call to prevent a type mismatch, Rust will insert it for you once.**. `DerefMut` enables the conversion of a modified type of reference. This type of conversion is referred to as the decitation of forced transition (deref coercion), where one type is “compulsory” to express another type of behaviour.

It is easy to use dequote mandatory type conversions:

* `Rc<T>` achieved `Deref<Target=T>`
* `String` achieved `Deref<Target=str>`
* `Vec<T>` achieved `Deref<Target=[T]>`

If necessary, **Rust will apply the dequotation of forced conversions repeatedly and repeatedly.**.

`Deref` and `DerefMut` trip were originally designed to achieve **Smart Pointer Type** (e. g. `Box`, `Rc` and `Arc`), as well as certain **Owner version of type frequently used by reference** (e.g. `Vec<T>` and `String` are the owner versions of `[T]` and `str`).

Rust resolves types of conflicts by applying a mandatory conversion by reference, but **It won't be applied to bind the type variable.**.

```rust
use std::fmt::Display;
fn show_it_generic<T: Display>(thing: T) { println!("{}", thing); } show_it_generic(&s); // error
```

Rust does not apply the de-quote mandatory type conversion when binding a type variable, so the check failed.

```rust
// 解决这个问题
show_it_generic(&s as &str);
// Or
show_it_generic(&*s);
```

### **Default**

`std::default::Default`

```rust
#[cfg_attr(not(test), rustc_diagnostic_item = "Default")]
#[stable(feature = "rust1", since = "1.0.0")]
pub trait Default: Sized {
    /// Returns the "default value" for a type.
    ///
    /// Default values are often some kind of initial value, identity value, or anything else that
    /// may make sense as a default.
    ///
    /// # Examples
    ///
    /// Using built-in default values:
    ///
    /// ```
    /// let i: i8 = Default::default();
    /// let (x, y): (Option<String>, f64) = Default::default();
    /// let (a, b, (c, d)): (i32, u32, (bool, bool)) = Default::default();
    /// ```
    ///
    /// Making your own:
    ///
    /// ```
    /// # #[allow(dead_code)]
    /// enum Kind {
    ///     A,
    ///     B,
    ///     C,
    /// }
    ///
    /// impl Default for Kind {
    ///     fn default() -> Self { Kind::A }
    /// }
    /// ```
    #[stable(feature = "rust1", since = "1.0.0")]
    fn default() -> Self;
}
```

```rust
use std::collections::HashSet;
let squares = [4, 9, 16, 25, 36, 49, 64];
let (powers_of_two, impure): (HashSet<i32>, HashSet<i32>)
      = squares.iter().partition(|&n| n & (n-1) == 0);

assert_eq!(powers_of_two.len(), 3);
assert_eq!(impure.len(), 4);
```

But of course, partition isn’t specific to `HashSets`; you can use it to produce any sort of collection you like, as long as the collection type implements `Default`, to produce an empty collection to start with, and `Extend<T>`, to add a T to the collection. `String` implements `Default` and `Extend<char>`, so you can write:

```rust
let (upper, lower): (String, String)
  = "Great Teacher Onizuka".chars().partition(|&c| c.is_uppercase());
assert_eq!(upper, "GTO");
assert_eq!(lower, "reat eacher nizuka");
```

Another common use of `Default` is to produce default values for structs that represent a large collection of parameters, most of which you won’t usually need to change. 

```rust
let params = glium::DrawParameters { 
  line_width: Some(0.02), 
  point_size: Some(0.02),
	.. Default::default()
};

target.draw(..., &params).unwrap();
```

If a type `T` implements Default, then the standard library implements Default automatically for `Rc<T>`, `Arc<T>`, `Box<T>`, `Cell<T>`, `RefCell<T>`, `Cow<T>`, `Mutex<T>`, and `RwLock<T>`. The default value for the type `Rc<T>`, for example, is an Rc pointing to the default value for type T.

If all types of metagroups achieve Default, and if this group type achieves Default, then the group defaults to hold the default value for each element.

Rust does not implicitly implement Default for **struct** types, but if all of a struct’s fields implement Default, you can implement Default for the struct automatically using `# [derive(Default)]`.

### **AsRef and AsMut**

`std::convert::AsRef`

```rust
#[stable(feature = "rust1", since = "1.0.0")]
#[cfg_attr(not(test), rustc_diagnostic_item = "AsRef")]
pub trait AsRef<T: ?Sized> {
    /// Converts this type into a shared reference of the (usually inferred) input type.
    #[stable(feature = "rust1", since = "1.0.0")]
    fn as_ref(&self) -> &T;
}
```

`std::convert::RefMut`

```rust
#[stable(feature = "rust1", since = "1.0.0")]
#[cfg_attr(not(test), rustc_diagnostic_item = "AsMut")]
pub trait AsMut<T: ?Sized> {
    /// Converts this type into a mutable reference of the (usually inferred) input type.
    #[stable(feature = "rust1", since = "1.0.0")]
    fn as_mut(&mut self) -> &mut T;
}
```

So, for example, `Vec<T>` implements `AsRef<[T]>`, and String implements `AsRef<str>`. You can also borrow a String’s contents as an array of bytes, so String implements AsRef<[u8]> as well.

But this can’t be the whole story. A string literal is a &str, but the type that implements `AsRef<Path>` is str, without an &. And as we explained in “Deref and DerefMut”, Rust doesn’t try deref coercions to satisfy type variable bounds, so they won’t help here either.

Fortunately, the standard library includes the blanket implementation:

```rust
impl<'a, T, U> AsRef<U> for &'a T 
	where T: AsRef<U>,
				T: ?Sized, U: ?Sized
{
	fn as_ref(&self) -> &U {
    (*self).as_ref()
  }
}
```

In other words, for any types T and U, if `T: AsRef<U>`, then `&T: AsRef<U>` as well: simply follow the reference and proceed as before. 

You might assume that if a type implements AsRef<T>, it should also implement AsMut<T>. However, there are cases where this isn’t appropriate.

### **Borrow and BorrowMut**
The std::borrow::Borrow trait is similar to AsRef: if a type implements `Borrow<T>`, then its borrow method efficiently borrows a &T from it. But Borrow imposes more restrictions: a type should implement Borrow<T> only when a &T hashes and compares the same way as the value it’s borrowed from. (Rust doesn’t enforce this; it’s just the documented intent of the trait.) This makes Borrow valuable in dealing with keys in hash tables and trees or when dealing with values that will be hashed or compared for some other reason.

```rust
#[stable(feature = "rust1", since = "1.0.0")]
#[rustc_diagnostic_item = "Borrow"]
pub trait Borrow<Borrowed: ?Sized> {
    #[stable(feature = "rust1", since = "1.0.0")]
    fn borrow(&self) -> &Borrowed;
}
```

Borrow is designed to address a specific situation with generic hash tables and other associative collection types.

```rust
impl<K, V> HashMap<K, V> where K: Eq + Hash 
{
	fn get<Q: ?Sized>(&self, key: &Q) -> Option<&V> 
  	where K: Borrow<Q>,
					Q: Eq + Hash
	{ ... } 
}
```

Vec<T> and [T: N] implement Borrow<[T]>. Every string-like type allows borrowing its corresponding slice type: String implements Borrow<str>, PathBuf implements Borrow<Path>, and so on. And all the standard library’s associative collection types use Borrow to decide which types can be passed to their lookup functions.

The standard library includes a blanket implementation so that every type T can be borrowed from itself: T: Borrow<T>. This ensures that &K is always an acceptable type for looking up entries in a HashMap<K, V>.

`std::borrow::BorrowMut`

```rust
trait BorrowMut<Borrowed: ?Sized>: Borrow<Borrowed> { 
  fn borrow_mut(&mut self) -> &mut Borrowed;
}
```

### **From and Into**

The `std::convert::From` and `std::convert::Into` traits represent conversions that consume a value of one type and return a value of another. 

```rust
trait Into<T>: Sized { 
  fn into(self) -> T;
}
trait From<T>: Sized {
	fn from(other: T) -> Self;
}
```

The standard library automatically implements the trivial conversion from each type to itself: every type T implements `From<T>` and `Into<T>`.

You generally use Into to make your functions more flexible in the arguments they accept.

The from method serves as a generic constructor for producing an instance of a type from some other single value.

Given an appropriate From implementation, the standard library automatically implements the corresponding Into trait.

However, cheap conversions are not part of Into and From’s contract. Whereas AsRef and AsMut conversions are expected to be cheap, From and Into conversions may allocate, copy, or otherwise process the value’s contents.

The `?` operator uses From and Into to help clean up code in functions that could fail in multiple ways by automatically converting from specific error types to general ones when needed.

```rust
type GenericError = Box<dyn std::error::Error + Send + Sync + 'static>; 
type GenericResult<T> = Result<T, GenericError>;

fn parse_i32_bytes(b: &[u8]) -> GenericResult<i32>
  Ok(std::str::from_utf8(b)?.parse::<i32>()?)
}	
```

```rust
impl<'a, E: Error + Send + Sync + 'a> From<E> 
  for Box<dyn Error + Send + Sync + 'a> {
    fn from(err: E) -> Box<dyn Error + Send + Sync + 'a> { 
      Box::new(err)
    } 
}
```

From and Into are infallible traits—their API requires that conversions will not fail.

### **TryFrom and TryInto**

Instead, i32 implements TryFrom<i64>. TryFrom and TryInto are the fallible cousins of From and Into and are similarly reciprocal; implementing TryFrom means that TryInto is implemented as well.

```rust
pub trait TryFrom<T>: Sized { 
  type Error;
	fn try_from(value: T) -> Result<Self, Self::Error>; 
}

pub trait TryInto<T>: Sized { 
  type Error;
	fn try_into(self) -> Result<T, Self::Error>; 
}
```

Where From and Into relate types with simple conversions, TryFrom and TryInto extend the simplicity of From and Into conversions with the expressive error handling afforded by Result. These four traits can be used together to relate many types in a single crate.

### **ToOwned**

The `std::borrow::ToOwned` trait provides a slightly looser way to convert a reference to an owned value:

```rust
trait ToOwned {
	type Owned: Borrow<Self>;
	fn to_owned(&self) -> Self::Owned;
}
```

### **Borrow and ToOwned at Work: The Humble Cow**

But in some cases you cannot decide whether to borrow or own until the program is running ; the std::borrow::Cow type (for “clone on write”) provides one way to do this.

```rust
enum Cow<'a, B: ?Sized> 
	where B: ToOwned
{
  Borrowed(&'a B),
  Owned(<B as ToOwned>::Owned),
}
```

A `Cow<B>` either borrows a shared reference to a B or owns a value from which we could borrow such a reference. Since Cow implements Deref, you can call methods on it as if it were a shared reference to a B: if it’s Owned, it borrows a shared reference to the owned value; and if it’s Borrowed, it just hands out the reference it’s holding.

You can also get a mutable reference to a Cow’s value by calling its to_mut method, which returns a &mut B. If the Cow happens to be Cow::Borrowed, to_mut simply calls the reference’s to_owned method to get its own copy of the referent, changes the Cow into a Cow::Owned, and borrows a mutable reference to the newly owned value. This is the “clone on write” behavior the type’s name refers to.

One common use for Cow is to return either a statically allocated string constant or a computed string.

```rust

use std::path::PathBuf;
use std::borrow::Cow;
fn describe(error: &Error) -> Cow<'static, str> {
	match *error {
		Error::OutOfMemory => "out of memory".into(), 
    Error::StackOverflow => "stack overflow".into(), 
    Error::MachineOnFire => "machine on fire".into(), 
    Error::Unfathomable => "machine bewildered".into(),
    Error::FileNotFound(ref path) => {
    	format!("file not found: {}", path.display()).into()
    }
	} 
}
```

## **Chapter 14. Closures**

It’s more concise to write the helper function as a *closure*, an anonymous function expression:

```rust
fn sort_cities(cities: &mut Vec<City>) { 
  cities.sort_by_key(|city| - city.population);
}
```

### **Capturing Variables**

A closure can use data that belongs to an enclosing function.

```rust
fn sort_cities(cities: &mut Vec<City>) { 
  cities.sort_by_key(|city| - city.population);
}
```

#### Closures That Borrow

In this case, when Rust creates the closure, it automatically borrows a reference to stat. It stands to reason: the closure refers to stat, so it must have a reference to it.

In short, Rust ensures safety by using lifetimes instead of garbage collection. Rust’s way is faster: even a fast GC allocation will be slower than storing stat on the stack, as Rust does in this case.

#### **Closures That Steal**

```rust
fn start_sorting_thread(mut cities: Vec<City>, stat: Statistic) 
	-> thread::JoinHandle<Vec<City>>
{
	let key_fn = move |city: &City| -> i64 { -city.get_statistic(stat) };
  
	thread::spawn(move || { 
    cities.sort_by_key(key_fn); 
    cities
  })
}
```

The only thing we’ve changed is to add the move keyword before each of the two closures. The move keyword tells Rust that a closure doesn’t borrow the variables it uses: it steals them.

Rust thus offers two ways for closures to get data from enclosing scopes: moves and borrowing.

We get something important by accepting Rust’s strict rules: thread safety. It is precisely because the vector is moved, rather than being shared across threads, that we know the old thread won’t free the vector while the new thread is modifying it.

### **Function and Closure Types**

```rust
/// Given a list of cities and a test function, 
/// return how many cities pass the test.
fn count_selected_cities(cities: &Vec<City>,
                          test_fn: fn(&City) -> bool) -> usize
{
  let mut count = 0; for city in cities {
    if test_fn(city) { 
      count += 1;
     } 
  }
  count
}

/// An example of a test function. Note that the type of 
/// this function is `fn(&City) -> bool`, the same as 
/// the `test_fn` argument to `count_selected_cities`. 
fn has_monster_attacks(city: &City) -> bool {
      city.monster_attack_risk > 0.0
}

// How many cities are at risk for monster attack?
let n = count_selected_cities(&my_cities, has_monster_attacks);
```

```rust
fn count_selected_cities<F>(cities: &Vec<City>, test_fn: F) -> usize 
	where F: Fn(&City) -> bool
{
  let mut count = 0; for city in cities {
    if test_fn(city) { 
      count += 1;
    } 
  }
  count
}
```

```rust
fn(&City) -> bool // fn type (functions only)
Fn(&City) -> bool // Fn trait (both functions and closures)
```

In fact, every closure you write has its own type, because a closure may contain data: values either borrowed or stolen from enclosing scopes. This could be any number of variables, in any combination of types. So every closure has an ad hoc type created by the compiler, large enough to hold that data. No two closures have exactly the same type. But every closure implements an Fn trait; the closure in our example implements `Fn(&City) -> i64`.

### **Closure Performance**

![image-20220719092655451](/img/2022-07-05-Programming-Rust/image-20220719092655451.png)

As the figure shows, these closures don’t take up much space. But even those few bytes are not always needed in practice. Often, the compiler can inline all calls to a closure, and then even the small structs shown in this figure are optimized away.

### **Closures and Safety**

#### **Closures That Kill**

```rust
let my_str = "hello".to_string(); 
let f = || drop(my_str);

f(); // ok
f(); // error: use of moved value
```

A closure that can be called only once may seem like a rather extraordinary thing, but we’ve been talking throughout this book about ownership and lifetimes. The idea of values being used up (that is, moved) is one of the core concepts in Rust. It works the same with closures as with everything else.

#### **FnOnce**

The first time you call a FnOnce closure, *the closure itself is used up.* It’s as though the two traits, Fn and FnOnce, were defined like this:

```rust
// Pseudocode for `Fn` and `FnOnce` traits with no arguments. 
trait Fn() -> R {
	fn call(&self) -> R; 
}

trait FnOnce() -> R {
	fn call_once(self) -> R;
}
```

Just as an arithmetic expression like a + b is shorthand for a method call, Add::add(a, b), Rust treats closure() as shorthand for one of the two trait methods shown in the preceding example. For an Fn closure, closure() expands to closure.call(). This method takes self by reference, so the closure is not moved. But if the closure is only safe to call once, then closure() expands to closure.call_once(). That method takes self by value, so the closure is used up.

#### FnMut

Therefore, Rust has one more category of closure, FnMut, the category of closures that write. FnMut closures are called by mut reference, as if they were defined like this:

```rust
// Pseudocode for `Fn`, `FnMut`, and `FnOnce` traits.
trait Fn() -> R {
  fn call(&self) -> R;
}

trait FnMut() -> R {
	fn call_mut(&mut self) -> R;
}

trait FnOnce() -> R {
  fn call_once(self) -> R;
}
```

Any closure that requires mut access to a value, but doesn’t drop any values, is an FnMut closure.

* Fn is the family of closures and functions that you can call multiple times without restriction. This highest category also includes all fn functions.
* FnMut is the family of closures that can be called multiple times if the closure itself is declared mut.
* FnOnce is the family of closures that can be called once, if the caller owns the closure.

![image-20220719095623728](/img/2022-07-05-Programming-Rust/image-20220719095623728.png)

#### **Copy and Clone for Closures**

Just as Rust automatically figures out which closures can be called only once, it can figure out which closures can implement Copy and Clone, and which cannot.

A non-move closure that doesn’t mutate variables holds only shared references, which are both Clone and Copy, so that closure is both Clone and Copy as well.

On the other hand, a non-move closure that *does* mutate values has mutable references within its internal representation. Mutable references are neither Clone nor Copy, so neither is a closure that uses them.

For a move closure, the rules are even simpler. If everything a move closure captures is Copy, it’s Copy. If everything it captures is Clone, it’s Clone. 

### **Callbacks**

Closures have unique types because each one captures different variables, so among other things, they’re each a different size. If they don’t capture anything, though, there’s nothing to store. By using fn pointers in functions that take callbacks, you can restrict a caller to use only these noncapturing closures, gaining some perfomance and flexibility within the code using callbacks at the cost of flexibility for the users of your API.

### **Using Closures Effectively**

MVC

![image-20220719103619045](/img/2022-07-05-Programming-Rust/image-20220719103619045.png)

Alternatives:

![image-20220719104801927](/img/2022-07-05-Programming-Rust/image-20220719104801927.png)

## **Chapter 15. Iterators**

```rust
fn triangle(n: i32) -> i32 {
  let mut sum = 0;
  for i in 1..=n {
    sum += i;
  }
  sum
}
```

Here the `1..=n` is an `RangeInclusive<i32>` value. A `RangeInclusive<i32>` is an iterator that produces the integers from its start value to its end value (both inclusive), so you can use it as the operand of the for loop to sum the values from 1 to n.

It can also be written in closure, more concise and elegant:

```rust
fn triangle(n: i32) -> i32 {
  (1..=n).fold(0, |sum, item| sum + item)
}
```

### **The Iterator and IntoIterator Traits**

`std::iter::Iterator`

```rust
trait Iterator { 
  type Item;
	fn next(&mut self) -> Option<Self::Item>;
	... // many default methods 
}
```

`std::iter::IntoIterator`

```rust
trait IntoIterator where Self::IntoIter: Iterator<Item=Self::Item> { 
  type Item;
	type IntoIter: Iterator;
	fn into_iter(self) -> Self::IntoIter; 
}
```

This means it's iterative and can be called `into_iter()` to create an iterative.

```rust
println!("There's:");
let v = vec!["antimony", "arsenic", "aluminum", "selenium"];
for element in &v { 
  println!("{}", element);
}
```

Equivalent

```rust
let mut iterator = (&v).into_iter();
while let Some(element) = iterator.next() {
  println!("{}", element);
}
```

Although a for loop always calls into_iter on its operand, you can also pass iterators to for loops directly; this occurs when you loop over a Range, for example. All iterators automatically implement IntoIterator, with an into_iter method that simply returns the iterator.

### **Creating Iterators**

#### **iter and iter_mut Methods**

Most collection types provide iter and iter_mut methods that return the natural iterators over the type, producing a shared or mutable reference to each item.

```rust
let v = vec![4, 20, 12, 8, 6];
let mut iterator = v.iter(); 
assert_eq!(iterator.next(), Some(&4)); 
assert_eq!(iterator.next(), Some(&20)); 
assert_eq!(iterator.next(), Some(&12)); 
assert_eq!(iterator.next(), Some(&8)); 
assert_eq!(iterator.next(), Some(&6)); 
assert_eq!(iterator.next(), None);
```

This iterator’s item type is &i32: each call to next produces a reference to the next element, until we reach the end of the vector.

For example, there is no iter method on the &str string slice type. Instead, if s is a &str, then s.bytes() returns an iterator that produces each byte of s, whereas s.chars() interprets the contents as UTF-8 and produces each Unicode character.

#### **IntoIterator Implementations**

Most collections actually provide several implementations of IntoIterator, for shared references (&T), mutable references (&mut T), and moves (T):

* Given a *shared reference* to the collection, into_iter returns an iterator that produces shared references to its items. For example, in the preceding code, (&favorites).into_iter() would return an iterator whose Item type is &String.
* Given a *mutable reference* to the collection, into_iter returns an iterator that produces mutable references to the items. For example, if vector is some Vec<String>, the call (&mut vector).into_iter() returns an iterator whose Item type is &mut String.
* When passed the collection *by value*, into_iter returns an iterator that takes ownership of the collection and returns items by value; the items’ ownership moves from the collection to the consumer, and the original collection is consumed in the process. For example, the call favorites.into_iter() in the preceding code returns an iterator that produces each string by value; the consumer receives ownership of each string. When the iterator is dropped, any elements remaining in the BTreeSet are dropped too, and the set’s now-empty husk is disposed of.

The general principle is that iteration should be efficient and predictable, so rather than providing implementations that are expensive or could exhibit surprising behavior (for example, rehashing modified HashSet entries and potentially encountering them again later in the iteration), Rust omits them entirely.

On a panorama:

```rust
use std::fmt::Debug;

fn dump<T, U>(t: T)
	where T: IntoIterator<Item=U>,
				U: Debug
{
  for u in t {
    println!("{:?}", u);
  }
}
```

#### **from_fn and successors**

`std::iter::from_fn`

```rust
pub fn from_fn<T, F>(f: F) -> FromFn<F>
where
    F: FnMut() -> Option<T>, 

impl<T, F> Iterator for FromFn<F> 
where
    F: FnMut() -> Option<T>, 
    type Item = T;
```

```rust
use rand::random; // In Cargo.toml dependencies: rand = "0.7" 
use std::iter::from_fn;

// Generate the lengths of 1000 random line segments whose endpoints 
// are uniformly distributed across the interval [0, 1]. (This isn't a 
// distribution you're going to find in the `rand_distr` crate, but 
// it's easy to make yourself.)
let lengths: Vec<f64> =
	from_fn(|| Some((random::<f64>() - random::<f64>()).abs())) 
	.take(1000)
	.collect();
```

If each item depends on the one before, `std::iter::successors`.

```rust
pub fn successors<T, F>(first: Option<T>, succ: F) -> Successors<T, F>ⓘ 
where
    F: FnMut(&T) -> Option<T>, 

impl<T, F> Iterator for Successors<T, F> 
where
    F: FnMut(&T) -> Option<T>, 
    type Item = T;
```

```rust
use num::Complex;
use std::iter::successors;

fn escape_time(c: Complex<f64>, limit: usize) -> Option<usize> { 
  let zero = Complex { re: 0.0, im: 0.0 }; 
  successors(Some(zero), |&z| { Some(z * z + c) })
    .take(limit)
    .enumerate()
    .find(|(_i, z)| z.norm_sqr() > 4.0)
    .map(|(i, _z)| i)
}
```

Fibonacci sequences

```rust
fn fibonacci() -> impl Iterator<Item=usize> { 
  let mut state = (0, 1); 
  std::iter::from_fn(move || {
    state = (state.1, state.0 + state.1);
    Some(state.0)
  })
}

assert_eq!(fibonacci().take(8).collect::<Vec<_>>(),
  					vec![1, 1, 2, 3, 5, 8, 13, 21]);
```

#### **drain Methods**

Many collection types provide a drain method that takes a mutable reference to the collection and returns an iterator that passes ownership of each element to the consumer. However, unlike the into_iter() method, which takes the collection by value and consumes it, drain merely borrows a mutable reference to the collection, and when the iterator is dropped, it removes any remaining elements from the collection and leaves it empty.

```rust
use std::iter::FromIterator;
let mut outer = "Earth".to_string();
let inner = String::from_iter(outer.drain(1..4)); assert_eq!(outer, "Eh");
assert_eq!(inner, "art");
```

#### **Other Iterator Sources**

Ignore

### **Iterator Adapters**

#### **map and filter**

The Iterator trait’s map adapter lets you transform an iterator by applying a closure to its items. The filter adapter lets you filter out items from an iterator, using a closure to decide which to keep and which to drop.

```rust
let text = " ponies \n giraffes\niguanas \nsquid".to_string(); 
let v: Vec<&str> = text.lines()
	.map(str::trim)
	.collect();
assert_eq!(v, ["ponies", "giraffes", "iguanas", "squid"]);
```

```rust
let text = " ponies \n giraffes\niguanas \nsquid".to_string(); 
let v: Vec<&str> = text.lines()
	.map(str::trim)
	.filter(|s| *s != "iguanas") .collect();
assert_eq!(v, ["ponies", "giraffes", "squid"]);
```

```rust
// 标准库中返回的是 std::iter::Map
fn map<B, F>(self, f: F) -> impl Iterator<Item=B> 
	where Self: Sized, F: FnMut(Self::Item) -> B;

// 标准库中返回的是 std::iter::Filter
fn filter<P>(self, predicate: P) -> impl Iterator<Item=Self::Item> 
	where Self: Sized, P: FnMut(&Self::Item) -> bool;
```

First, simply calling an adapter on an iterator doesn’t consume any items; it just returns a new iterator, ready to produce its own items by drawing from the first iterator as needed. In a chain of adapters, the only way to make any work actually get done is to call next on the final iterator.

**The term “lazy”** in the error message is not a disparaging term; it’s just jargon for any mechanism that puts off a computation until its value is needed. It is Rust’s convention that iterators should do the minimum work necessary to satisfy each call to next; in the example, there are no such calls at all, so no work takes place.

The second important point is that iterator adapters are a **zero-overhead abstraction**. 

#### **filter_map and flat_map**

```rust
fn filter_map<B, F>(self, f: F) -> impl Iterator<Item=B> 
	where Self: Sized, F: FnMut(Self::Item) -> Option<B>;
```

```rust
use std::str::FromStr;
let text = "1\nfrond .25 289\n3.1415 estuary\n"; 
for number in text
	.split_whitespace()
	.filter_map(|w| f64::from_str(w).ok()) {
      println!("{:4.2}", number.sqrt());
  }
```

```rust
fn flat_map<U, F>(self, f: F) -> impl Iterator<Item=U::Item>
	where F: FnMut(Self::Item) -> U, U: IntoIterator;
```

```rust
use std::collections::HashMap;
let mut major_cities = HashMap::new();
major_cities.insert("Japan", vec!["Tokyo", "Kyoto"]); major_cities.insert("The United States", vec!["Portland", "Nashville"]); major_cities.insert("Brazil", vec!["São Paulo", "Brasília"]); major_cities.insert("Kenya", vec!["Nairobi", "Mombasa"]); major_cities.insert("The Netherlands", vec!["Amsterdam", "Utrecht"]);

let countries = ["Japan", "Brazil", "Kenya"];

for &city in countries.iter().flat_map(|country| &major_cities[country]) { 		println!("{}", city);
}
```

Run result:

```
Tokyo
Kyoto
São Paulo
Brasília
Nairobi
Mombasa
```

#### **flatten**

```rust
use std::collections::BTreeMap;

// A table mapping cities to their parks: each value is a vector.
let mut parks = BTreeMap::new();
parks.insert("Portland", vec!["Mt. Tabor Park", "Forest Park"]); parks.insert("Kyoto", vec!["Tadasu-no-Mori Forest", "Maruyama Koen"]); parks.insert("Nashville", vec!["Percy Warner Park", "Dragon Park"]);

// Build a vector of all parks. `values` gives us an iterator producing 
// vectors, and then `flatten` produces each vector's elements in turn. 
let all_parks: Vec<_> = parks.values().flatten().cloned().collect();

assert_eq!(all_parks,
             vec!["Tadasu-no-Mori Forest", "Maruyama Koen", "Percy Warner Park", 
               "Dragon Park", "Mt. Tabor Park", "Forest Park"]);
```

```rust
fn flatten(self) -> impl Iterator<Item=Self::Item::Item>
	where Self::Item: IntoIterator;
```

#### **take and take_while**

The Iterator trait’s take and take_while adapters let you end an iteration after a certain number of items or when a closure decides to cut things off.

```rust
fn take(self, n: usize) -> impl Iterator<Item=Self::Item> 
	where Self: Sized;
fn take_while<P>(self, predicate: P) -> impl Iterator<Item=Self::Item> 
	where Self: Sized, P: FnMut(&Self::Item) -> bool;
```

```rust
let message = "To: jimb\r\n\
							 From: superego <editor@oreilly.com>\r\n\
							 \r\n\
							 Did you get any writing done today?\r\n\
							 When will you stop wasting time plotting fractals?\r\n";
for header in message.lines().take_while(|l| !l.is_empty()) { 
  println!("{}" , header);
}
```

Results:

```rust
To: jimb
From: superego <editor@oreilly.com>
```

#### **skip and skip_while**

The Iterator trait’s skip and skip_while methods are the complement of take and take_while: they drop a certain number of items from the beginning of an iteration, or drop items until a closure finds one acceptable, and then pass the remaining items through unchanged.

```rust
fn skip(self, n: usize) -> impl Iterator<Item=Self::Item>
	where Self: Sized;
fn skip_while<P>(self, predicate: P) -> impl Iterator<Item=Self::Item> 
	where Self: Sized, P: FnMut(&Self::Item) -> bool;
```

```rust
for body in message.lines() 
	.skip_while(|l| !l.is_empty()) 
	.skip(1) {
	println!("{}" , body);
}
```

Output results are:

```
Did you get any writing done today?
When will you stop wasting time plotting fractals?
```

#### **peekable**

A peekable iterator lets you peek at the next item that will be produced without actually consuming it. You can turn any iterator into a peekable iterator by calling the Iterator trait’s peekable method:

```rust
fn peekable(self) -> std::iter::Peekable<Self> 
	where Self: Sized;
```

Here, `Peekable<Self>` is a struct that implements `Iterator<Item=Self::Item>`, and Self is the type of the underlying iterator.

#### **fuse**

The `fuse` adaptor can convert any adaptor to an iterative that continues to return to `None` after the first return `None`.

```rust
struct Flaky(bool);
impl Iterator for Flaky {
	type Item = &'static str;
	fn next(&mut self) -> Option<Self::Item> {
    if self.0 {
      self.0 = false;
      Some("totally the last item") 
    } else {
      self.0 = true; // D'oh!
      None
    } 
  }
}

let mut flaky = Flaky(true);
assert_eq!(flaky.next(), Some("totally the last item")); 
assert_eq!(flaky.next(), None);
assert_eq!(flaky.next(), Some("totally the last item"));

let mut not_flaky = Flaky(true).fuse(); 
assert_eq!(not_flaky.next(), Some("totally the last item")); 
assert_eq!(not_flaky.next(), None); 
assert_eq!(not_flaky.next(), None);
```

#### **Reversible Iterators and rev**

Acquires from both ends of the sequence. `std::iter::DoubleEndedIterator` trait。

```rust
trait DoubleEndedIterator: Iterator {
	fn next_back(&mut self) -> Option<Self::Item>;
}
```

```rust
let bee_parts = ["head", "thorax", "abdomen"];

let mut iter = bee_parts.iter(); 
assert_eq!(iter.next(), Some(&"head")); 
assert_eq!(iter.next_back(), Some(&"abdomen")); 
assert_eq!(iter.next(), Some(&"thorax"));

assert_eq!(iter.next_back(), None);
assert_eq!(iter.next(),      None);
```

If an iterator is double-ended, you can reverse it with the rev adapter:

```rust
fn rev(self) -> impl Iterator<Item=Self>
	where Self: Sized + DoubleEndedIterator;
```

The returned iterator is also double-ended: its next and next_back methods are simply exchanged:

```rust
let meals = ["breakfast", "lunch", "dinner"];

let mut iter = meals.iter().rev(); 
assert_eq!(iter.next(), Some(&"dinner")); 
assert_eq!(iter.next(), Some(&"lunch")); 
assert_eq!(iter.next(), Some(&"breakfast")); 
assert_eq!(iter.next(), None);
```

#### **inspect**

```rust
let upper_case: String = "große".chars() 
	.inspect(|c| println!("before: {:?}", c)) 
	.flat_map(|c| c.to_uppercase())
	.inspect(|c| println!(" after: {:?}", c)) 
	.collect();
assert_eq!(upper_case, "GROSSE");
```

#### **chain**

Adds an iterative to the back of the other.

```rust
fn chain<U>(self, other: U) -> impl Iterator<Item=Self::Item>
	where Self: Sized, U: IntoIterator<Item=Self::Item>;
```

In other words, you can chain an iterator together with any iterable that produces the same item type.

```rust
let v: Vec<i32> = (1..4).chain(vec![20, 30, 40]).collect(); 
assert_eq!(v, [1, 2, 3, 20, 30, 40]);
```

#### **enumerate**

```rust
for (i, band) in bands.into_iter().enumerate() {
  let top = band_rows * i;
  // start a thread to render rows `top..top + band_rows` ...
}
```

You can think of the (index, item) pairs that enumerate produces as analogous to the (key, value) pairs that you get when iterating over a HashMap or other associative collection. If you’re iterating over a slice or vector, the index is the “key” under which the item appears.

#### **zip**

The zip adapter combines two iterators into a single iterator that produces pairs holding one value from each iterator, like a zipper joining its two sides into a single seam. The zipped iterator ends when either of the two underlying iterators ends.

```rust
let v: Vec<_> = (0..).zip("ABCD".chars()).collect(); 
assert_eq!(v, vec![(0, 'A'), (1, 'B'), (2, 'C'), (3, 'D')]);
```

The argument to zip doesn’t need to be an iterator itself; it can be any iterable:

```rust
use std::iter::repeat;

let endings = vec!["once", "twice", "chicken soup with rice"]; 
let rhyme: Vec<_> = repeat("going")
		.zip(endings)
    .collect();
assert_eq!(rhyme, vec![("going", "once"),
                       ("going", "twice"),
                       ("going", "chicken soup with rice")]);
```

#### **by_ref**

An iterator’s by_ref method borrows a mutable reference to the iterator so that you can apply adapters to the reference. When you’re done consuming items from these adapters, you drop them, the borrow ends, and you regain access to your original iterator.

```rust
let message = "To: jimb\r\n\ 
							From: id\r\n\
							\r\n\
							Oooooh, donuts!!\r\n";

let mut lines = message.lines();

println!("Headers:");
for header in lines.by_ref().take_while(|l| !l.is_empty()) {
  println!("{}" , header);
}

println!("\nBody:"); 
for body in lines {
  println!("{}" , body);
}
```

#### cloned, copied

The cloned adapter takes an iterator that produces references and returns an iterator that produces values cloned from those references, much like iter.map(|item| item.clone()). Naturally, the referent type must implement Clone. 

```rust
let a = ['1', '2', '3', '∞'];

assert_eq!(a.iter().next(),          Some(&'1'));
assert_eq!(a.iter().cloned().next(), Some('1'));
```

The copied adapter is the same idea, but more restrictive: the referent type must implement Copy. A call like iter.copied() is roughly the same as iter.map(|r| *r).

#### **cycle**

The cycle adapter returns an iterator that endlessly repeats the sequence produced by the underlying iterator. The underlying iterator must implement std::clone::Clone so that cycle can save its initial state and reuse it each time the cycle starts again.

```rust
let dirs = ["North", "East", "South", "West"]; 
let mut spin = dirs.iter().cycle(); 
assert_eq!(spin.next(), Some(&"North")); 
assert_eq!(spin.next(), Some(&"East")); 
assert_eq!(spin.next(), Some(&"South")); 
assert_eq!(spin.next(), Some(&"West")); 
assert_eq!(spin.next(), Some(&"North")); 
assert_eq!(spin.next(), Some(&"East"));
```

### **Consuming Iterators**

#### **Simple Accumulation: count, sum, product**

```rust
fn count(self) -> usize
  where
      Self: Sized,
  {
      self.fold(
          0,
          #[rustc_inherit_overflow_checks]
          |count, _| count + 1,
      )
  }
```

The count method draws items from an iterator until it returns None and tells you how many it got. 

The sum and product methods compute the sum or product of the iterator’s items, which must be integers or floating-point numbers.

#### **max, min**

`std::iter::Iterator`

```rust
fn max(self) -> Option<Self::Item>
where
    Self: Sized,
    Self::Item: Ord,
{
    self.max_by(Ord::cmp)
}
```

#### **max_by, min_by**

```rust
fn max_by<F>(self, compare: F) -> Option<Self::Item>
where
		Self: Sized,
    F: FnMut(&Self::Item, &Self::Item) -> Ordering, 
```

```rust
use std::cmp::Ordering;

// Compare two f64 values. Panic if given a NaN.
fn cmp(lhs: &f64, rhs: &f64) -> Ordering { 
  lhs.partial_cmp(rhs).unwrap()
}

let numbers = [1.0, 4.0, 2.0]; 
assert_eq!(numbers.iter().copied().max_by(cmp), Some(4.0)); 
assert_eq!(numbers.iter().copied().min_by(cmp), Some(1.0));

let numbers = [1.0, 4.0, std::f64::NAN, 2.0]; 
assert_eq!(numbers.iter().copied().max_by(cmp), Some(4.0)); // panics
```

#### **max_by_key, min_by_key**

```rust
fn max_by_key<B: Ord, F>(self, f: F) -> Option<Self::Item>
where
    Self: Sized,
    F: FnMut(&Self::Item) -> B,

fn min_by_key<B: Ord, F>(self, f: F) -> Option<Self::Item>
where
    Self: Sized,
    F: FnMut(&Self::Item) -> B,
```

```rust
use std::collections::HashMap;

let mut populations = HashMap::new(); 
populations.insert("Portland", 583_776);
populations.insert("Fossil",  449);
populations.insert("Greenhorn", 2);
populations.insert("Boring", 7_762);
populations.insert("The Dalles", 15_340);

assert_eq!(populations.iter().max_by_key(|&(_name, pop)| pop),
  					Some((&"Portland", &583_776)));
assert_eq!(populations.iter().min_by_key(|&(_name, pop)| pop),
  					Some((&"Greenhorn", &2)));
```

#### **Comparing Item Sequences**

Iterators provide the eq and ne methods for equality comparisons, and lt, le, gt, and ge methods for ordered comparisons. The cmp and partial_cmp methods behave like the corresponding methods of the Ord and PartialOrd traits.

#### **any and all**

```rust
fn any<F>(&mut self, f: F) -> bool
where
		Self: Sized,
    F: FnMut(Self::Item) -> bool, 

fn all<F>(&mut self, f: F) -> bool
where
		Self: Sized,
    F: FnMut(Self::Item) -> bool, 
```

#### **position, rposition, and ExactSizeIterator**

The position method applies a closure to each item from the iterator and returns the index of the first item for which the closure returns true.

The rposition method is the same, except that it searches from the right.

```rust
fn rposition<P>(&mut self, predicate: P) -> Option<usize>
where
    P: FnMut(Self::Item) -> bool,
    Self: ExactSizeIterator + DoubleEndedIterator, 
```

```rust
trait ExactSizeIterator: Iterator { 
  fn len(&self) -> usize { ... } 			// 返回剩余项数
	fn is_empty(&self) -> bool { ... }	// 在迭代完成时返回 true
}
```

#### **fold and rfold**

```rust
fn fold<B, F>(self, init: B, f: F) -> B
where
		Self: Sized,
    F: FnMut(B, Self::Item) -> B, 
```

The fold method is a common tool that allows certain cumulative operations to be performed on the entire sequence of items generated by an iterative device. This is the method for receiving the initial value of a unit called a pressurizer and one. closure, and then duplicate the next application of the current loader and an iterative device closure 。 The return value for each closure is a new value for the compactor, then the next piece of the iterative is passed to the closure. The final value of the compressor is also the value returned by the fold method. If the sequence is empty, fold returns the initial value of the compressor.

```rust
let a = [5, 6, 7, 8, 9, 10];
assert_eq!(a.iter().fold(0, |n, _| n+1), 6); 			// count
assert_eq!(a.iter().fold(0, |n, i| n+i), 45); 		// sum
assert_eq!(a.iter().fold(1, |n, i| n*i), 151200);	// product
assert_eq!(a.iter().cloned().fold(i32::min_value(), std::cmp::max), 10); // max
```

The value of the presser will be transferred to closure and then transferred, so that the non-Copy type of presser can be used to use the file:

```rust
let a = ["Pack", "my", "box", "with",
           "five", "dozen", "liquor", "jugs"];

// See also: the `join` method on slices, which won't 
// give you that extra space at the end.
let pangram = a.iter()
      .fold(String::new(), |s, w| s + w + " ");
assert_eq!(pangram, "Pack my box with five dozen liquor jugs ");
```

The rfold method is the same as fold, except that it requires a double-ended iterator, and processes its items from last to first.

#### **try_fold and try_rfold**

The try_fold method is the same as fold, except that the process of iteration can exit early, without consuming all the values from the iterator. The closure you pass to try_fold must return a Result: if it returns Err(e), try_fold returns immediately with Err(e) as its value. Otherwise, it continues folding with the success value. The closure can also return an Option: returning None exits early, and the result is an Option of the folded value.

```rust
fn try_fold<B, F, R>(&mut self, init: B, f: F) -> R
where
		Self: Sized,
    F: FnMut(B, Self::Item) -> R,
    R: Try<Output = B>, 
```

```rust
use std::error::Error; 
use std::io::prelude::*; 
use std::str::FromStr;

fn main() -> Result<(), Box<dyn Error>> { 
  let stdin = std::io::stdin();
  let sum = stdin.lock()
      .lines()
      .try_fold(0, |sum, line| -> Result<u64, Box<dyn Error>> {
        Ok(sum + u64::from_str(&line?.trim())?) 
      })?;
  println!("{}", sum);
  Ok(()) 
}

```

```rust
fn all<P>(&mut self, mut predicate: P) -> bool 
	where P: FnMut(Self::Item) -> bool,
		Self: Sized
{
  self.try_fold((), |_, item| {
		if predicate(item) { Some(()) } else { None } 
  }).is_some()
}
```

#### **nth, nth_back**

```rust
fn nth(&mut self, n: usize) -> Option<Self::Item>
```

#### **last**

```rust
fn last(self) -> Option<Self::Item>
```

This consumes all the iterator’s items starting from the front, even if the iterator is reversible. If you have a reversible iterator and don’t need to consume all its items, you should instead just write iter.next_back().

#### **find, rfind, and find_map**

```rust
fn find<P>(&mut self, predicate: P) -> Option<Self::Item>
	where
    Self: Sized,
    P: FnMut(&Self::Item) -> bool,
```

```rust
assert_eq!(populations.iter().find(|&(_name, &pop)| pop > 1_000_000),
           None);
assert_eq!(populations.iter().find(|&(_name, &pop)| pop > 500_000),
  			   Some((&"Portland", &583_776)));
```

```rust
fn find_map<B, F>(&mut self, f: F) -> Option<B>
	where
    Self: Sized,
    F: FnMut(Self::Item) -> Option<B>,
```

#### **Building Collections: collect and FromIterator**

```rust
fn collect<B: FromIterator<Self::Item>>(self) -> B
where
	Self: Sized,
{
  FromIterator::from_iter(self)
}
```

```rust
trait FromIterator<A>: Sized {
	fn from_iter<T: IntoIterator<Item=A>>(iter: T) -> Self;
}
```

Increased efficiency in allocation:

```rust
trait Iterator { 
  ...
	fn size_hint(&self) -> (usize, Option<usize>) { 
    (0, None)
	} 
}
```

This method returns a lower bound and optional upper bound on the number of items the iterator will produce. The default definition returns zero as the lower bound and declines to name an upper bound, saying, in effect, “I have no idea,” but many iterators can do better than this. An iterator over a Range, for example, knows exactly how many items it will produce, as does an iterator over a Vec or HashMap. Such iterators provide their own specialized definitions for size_hint.

#### **The Extend Trait**

If a type implements the std::iter::Extend trait, then its extend method adds an iterable’s items to the collection.

```rust
trait Extend<A> {
	fn extend<T>(&mut self, iter: T)
		where T: IntoIterator<Item=A>;
}
```

#### **partition**

The partition method divides an iterator’s items among two collections, using a closure to decide where each item belongs.

```rust
fn partition<B, F>(self, f: F) -> (B, B)
where
    Self: Sized,
    B: Default + Extend<Self::Item>,
    F: FnMut(&Self::Item) -> bool,
{
    #[inline]
    fn extend<'a, T, B: Extend<T>>(
        mut f: impl FnMut(&T) -> bool + 'a,
        left: &'a mut B,
        right: &'a mut B,
    ) -> impl FnMut((), T) + 'a {
        move |(), x| {
            if f(&x) {
                left.extend_one(x);
            } else {
                right.extend_one(x);
            }
        }
    }

    let mut left: B = Default::default();
    let mut right: B = Default::default();

    self.fold((), extend(f, &mut left, &mut right));

    (left, right)
}
```

Other languages offer partition operations that just split the iterator into two iterators, instead of building two collections. But this isn’t a good fit for Rust: items drawn from the underlying iterator but not yet drawn from the appropriate partitioned iterator would need to be buffered somewhere; you would end up building a collection of some sort internally, anyway.

#### **for_each and try_for_each**
The for_each method simply applies a closure to each item.
```rust
fn for_each<F>(self, f: F)
where
    Self: Sized,
    F: FnMut(Self::Item),
{
    #[inline]
    fn call<T>(mut f: impl FnMut(T)) -> impl FnMut((), T) {
        move |(), item| f(item)
    }

    self.fold((), call(f));
}
```
```rust
["doves", "hens", "birds"].iter()
      .zip(["turtle", "french", "calling"].iter())
      .zip(2..5)
      .rev()
      .map(|((item, kind), quantity)| {
          format!("{} {} {}", quantity, kind, item)
      })
      .for_each(|gift| {
          println!("You have received: {}", gift);
});
```
Print output:
```bash
You have received: 4 calling birds
You have received: 3 french hens
You have received: 2 turtle doves
```

If your closure needs to be fallible or exit early, you can use try_for_each.

```rust
...
    .try_for_each(|gift| {
      writeln!(&mut output_file, "You have received: {}", gift) 
    })?;
```

### Implementing Your Own Iterators
```rust
use std::iter::Iterator;

struct I32Range {
    start: i32, // 当前的值
    end: i32    // 迭代结束的值
}

impl Iterator for I32Range {
    type Item = i32;
    fn next(&mut self) -> Option<i32> {
        if self.start >= self.end {
            return None;
        }
        let result = Some(self.start);
        self.start += 1;
        result
    }
}


fn main() {
    let mut pi = 0.0;
    let mut numerator = 1.0;

    for k in (I32Range { start: 0, end: 14}) {
        pi += numerator / (2*k + 1) as f64;
        numerator /= -3.0;
    }
    pi *= f64::sqrt(12.0);

    // IEEE 754 specifies this result exactly
    assert_eq!(pi as f32, std::f32::consts::PI);
}
```

```rust
use crate::BinaryTree::NonEmpty;

enum BinaryTree<T> {
    Empty,
    NonEmpty(Box<TreeNode<T>>)
}

struct TreeNode<T> {
    element: T,
    left: BinaryTree<T>,
    right: BinaryTree<T>
}

impl<T: Ord>  BinaryTree<T> {
    fn add(&mut self, value: T) {
        match *self {
            BinaryTree::Empty =>
                *self = BinaryTree::NonEmpty(Box::new(TreeNode{
                    element: value,
                    left: BinaryTree::Empty,
                    right: BinaryTree::Empty,
                })),
            BinaryTree::NonEmpty(ref mut node) =>
                if value <= node.element {
                    node.left.add(value);
                } else {
                    node.right.add(value);
                }
        }
    }
}

struct TreeIter<'a, T> {
    // A stack of references to tree nodes. Since we use `Vec`'s
    // `push` and `pop` methods, the top of the stack in the end of the
    // vector.
    //
    // The node the iterator will visit next is at the top of the stack,
    // with those ancestors still unvisited below it. If the stack is empty,
    // the iteration is over.
    unvisited: Vec<&'a TreeNode<T>>
}

impl<'a, T: 'a> TreeIter<'a, T>  {
    fn push_left_edge(&mut self, mut tree: &'a BinaryTree<T>) {
        while let NonEmpty(ref node) = *tree {
            self.unvisited.push(node);
            tree = &node.left;
        }
    }
}

impl<T> BinaryTree<T> {
    fn iter(&self) -> TreeIter<T> {
        let mut iter = TreeIter{ unvisited: Vec::new() };
        iter.push_left_edge(self);
        iter
    }
}

impl<'a, T: 'a> IntoIterator for &'a BinaryTree<T> {
    type Item = &'a T;
    type IntoIter = TreeIter<'a, T>;

    fn into_iter(self) -> Self::IntoIter {
        self.iter()
    }
}

impl<'a, T> Iterator for TreeIter<'a, T> {
    type Item = &'a T;

    fn next(&mut self) -> Option<&'a T> {
        // Find the node this iteration must produce,
        // or finish the iteration. (Use the `?` operator
        // to return immediately if it's `None`.)
        let node = self.unvisited.pop()?;

        // After `node`, the next thing we produce must be the leftmost
        // child in `node`'s right subtree, so push the path from here
        // down. Our helper method turns out to be just what we need.
        self.push_left_edge(&node.right);

        // Produce a reference to this node's value.
        Some(&node.element)
    }
}
fn main() {
    // Build a small tree.
    let mut tree = BinaryTree::Empty;
    tree.add("jaeger");
    tree.add("robot");
    tree.add("droid");
    tree.add("mecha");

    // Iterate over it.
    let mut v = Vec::new();
    for kind in &tree {
        v.push(*kind);
    }
    assert_eq!(v, ["droid", "jaeger", "mecha", "robot"]);

    assert_eq!(tree.iter()
                .map(|name| format!("mega-{}", name))
                .collect::<Vec<_>>(),
                vec!["mega-droid", "mega-jaeger",
                     "mega-mecha", "mega-robot"]);
}
```
![image-20220721130532202](/img/2022-07-05-Programming-Rust/image-20220721130532202.png)

## Chapter 19. Concurrency

Common multiple threads spelling:

* An **Backstage thread** is responsible for only one thing and cyclically "woke up" to do it.
* Universal **thread pool** communicates with the client via **Task Queue**.
* **Pipes** Imports data from one thread to another thread with only a fraction of each thread job.
* **Data Parallel** Assuming that the entire computer (whether correct or not) is used mainly for a large calculation, which in turn splits into n small missions, in n. thread It is to be implemented, and it is to be hoped that the core of all the n machines will work simultaneously.
* More than one of the **Sync Object Sea** threads has the same data permission to use temporary locks based on low-level original language such as mutex to avoid competition.
* **Atomic Integer Operation** allows multiple cores to communicate through a machine word size field. (This method is more difficult to ensure than other means, unless the data to be exchanged is integer. This usually means passing the pointer.)

### Fork-Join Parallelism

![image-20220806202715909](/img/2022-07-05-Programming-Rust/image-20220806202715909.png)

Fork-join parallelism has the following advantages:

* Very simple.
* Avoid bottlenecks.
* Performance counts intuitive.
* It is easy to deduce whether the procedure is correct.

The main disadvantage of Fork-join is the requirement of segregation of work units.

#### spawn and join

`std::thread::spawn` Create a new thread:

```rust
use std::thread;

thread::spawn(|| {
  println!("hello from a child thread");
});
```

It receives a parameter, a FnOnce closure or a function.

Use `spawn` to achieve a parallel version of the preceding `process_file` function:

```rust
use std::{thread, io};

fn process_file_in_parallel(filename: Vec<String>) -> io::Result<()> {
  // Divide the work into several chunks.
  const NTHREADS: usize = 8;
  let worklists = split_vec_into_chunks(filename, NTHREADS);
  
  // Fork: Spawn a thread to handle each chunck.
  let mut thread_handles = vec![];
  for worklist in worklists {
    thread_handles.push(
      // worklist move 进闭包中。
      // spawn move 闭包到子线程中，当然也包括 worklist vec。
      thread::spawn(move || process_files(worklist))
    );
  }
  
  // Join: Wait for all threads to finish.
  // 每一个 handle 是一个 JoinHandle。
  for handle in thread_handles {
    handle.join().unwrap()?;
  }
  
  // 循环结束，8个子线程都已经成功完成。
  Ok(())
}
```

`spawn` function definition:

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T> where
    F: FnOnce() -> T,
    F: Send + 'static,
    T: Send + 'static, 
```

`thread::spawn(move || process_files(worklist))` will therefore return `JoinHandle` and place them in a vector.

#### Error Handling Across Threads

```rust
handle.join().unwrap()?;
```

This `.join()` method did two things.

First, `handle.join()` returns an `std::thread::Result`.

Second, `handle.join()` returns the value of the child thread to the parent thread. The complete type of `handle.join()` returns is `std::thread::Result<std::io::Result<()>>`. Of these, `thread::Result` is part of the `spawn/join` API, and `io::Result` is the relevant type of application.

In Rust, the error is a result value (data) rather than an anomaly (control stream). You can pass them over thread as much as any value.

#### Sharing Immutable Data Across Threads

```rust
// before
fn process_files(filename: Vec<String>)

// after
fn process_files(filename: Vec<String>, glossary: &GigabyteMap)
```

If it goes through thread, as it was before, it'll be a mistake.

```rust
fn process_file_in_parallel(filename: Vec<String>, glossary: &GigabyteMap) -> io::Result<()> {
  ...
  for worklist in worklists {
    thread_handles.push(
      thread::spawn(move || process_files(worklist, glossary)) // error
    );
  }
  ...
}
```

lifetime of closure in `spawn` is not `'static`. `spawn` will start a separate thread. Rust cannot know how long a child thread will be allowed, so it assumes that the worst case scenario is that the son thread may continue after the father thread has completed and all values in the father thread have disappeared.

`Arc` can be used to solve this problem:

```rust
use std::sync::Arc;

fn process_file_in_parallel(filename: Vec<String>, glossary: Arc<GigabyteMap>) -> io::Result<()> {
  ...
  for worklist in worklists {
    // This call to .clone() only clones the Arc and bumps the
    // reference count. It does not clone the GigabyteMap.
    let glossary_for_child = glossary.clone();
    thread_handles.push(
      thread::spawn(move || process_files(worklist, &glossary_for_child))
    );
  }
  ...
}
```

When `glossary.clone()` is called, a smart `Arc` pointer is created instead of a copy of the whole `GigabyteMap`. This is equivalent to an additional reference count.

This changes the program can be compiled and run. It no longer relies on the quoted lifetime. As long as any thread owns the `Arc<GigabyteMap>`, the map will not be released, even if the parent thread has quit. Because the data in `Arc` is unmodifiable, there will be no data contest.

#### Rayon

Rayon Library:

```rust
use rayon::prelude::*;

// "do 2 things in parallel"
let (v1, v2) = rayon::join(fn1, fn2);

// "do N things in parallel"
giant_vector.par_iter().for_each(|value| {
  do_thing_with_value(value);
});
```

`rayon::join(fn1, fn2)` is the call of two functions and the return of two results. The `.par_iter()` method creates an `ParallelIterator` value of Map, Filter and other methods, very similar to Rust's Iterator.

The figure below shows two ways to understand the `giant_vector.par_iter().for_each(...)` call. (a) On the surface, Rayon will initiate a thread for each element of the vector. (b) In the backstage, Rayon will be more efficient by matching each job thread to a CPU core. This task thread pool is shared by all threads applications. Rayon automatically split jobs when thousands of missions were undertaken simultaneously.

![image-20220807082831278](/img/2022-07-05-Programming-Rust/image-20220807082831278.png)

Write `process_files_in_parallel` in Rayon.

```rust
use rayon::prelude::*;

fn process_files_in_parallel(filenames: Vec<String>, glossary: &GiabyteMap) -> io::Result<()>
{
  filenames.par_iter()
  	.map(|filename| process_file(filename, glossary))
  	.reduce_with(|r1, r2| {
      if r1.is_err() { r1 } else { r2 } 
  	})
  	.unwrap_or(Ok(()))
}
```

* First, we use filenames.par_iter() to create a parallel iterator.

* `.map()` Calls `process_file` for each filename. This results in an `io::Result<()>` value for a ParallelInterator.

* And then we combine the results with .reduce_with(). Here, we keep the first error, if any, and then we discard the others.

  The .reduce_with() method is also handy when you pass a .map() closure that returns a useful value on success. Then you can pass .reduce_with() a closure that knows how to combine two success results. 

* reduce_with returns an Option that is None only if filenames was empty. We use the Option’s .unwrap_or() method to make the result Ok(()) in that case.

### Channels

A *channel* is a one-way conduit for sending values from one thread to another. In other words, it’s a thread-safe queue.

![image-20220807090828202](/img/2022-07-05-Programming-Rust/image-20220807090828202.png)

There should be a mistake in the picture. The next thread should be the thread 2.

Rust channels are faster than Unix pipes. Sending a value moves it rather than copying it, and moves are fast even when you’re moving data structures that contain many megabytes of data.

#### Sending Values

![image-20220807092647679](/img/2022-07-05-Programming-Rust/image-20220807092647679.png)

The code to start our file-reading thread looks like this:

```rust
use std::{fs, thread};
use std::sync::mpsc;

let (sender, receiver) = mpsc::channel();

let handle = thread::spawn(move || {
  for filename in documents {
    let text = fs::read_to_string(filename)?;
    
    // 将 text 值 move 进 channel，
    // 最终，它会再次 move 到接收到这个值的地方。
    if sender.send(text).is_err() {
      break;
    }
  }
  Ok(())
});
```

Whether text contains 10 lines of text or 10 megabytes, this operation copies three machine words (the size of a String struct), and t**he corresponding receiver.recv() call will also copy three machine words**.

**The send and recv methods both return Results, but these methods fail only if the other end of the channel has been dropped.** 

In our code, sender.send(text) will fail only if the receiver’s thread has exited early. This is typical for code that uses channels. Whether that happened deliberately or due to an error, it’s OK for our reader thread to quietly shut itself down.

```rust
fn start_file_reader_thread(documents: Vec<PathBuf>)
	-> (mpsc::Receiver<String>, thread::JoinHandle<io::Result>)
{
  let (sender, receiver) = mpsc::channel();
  
  let handle = thread::spawn(move || {
    ...
  });
  
  (receiver, handle)
}
```

#### Receiving Values

```rust
while let Ok(text) = receiver.recv() {
  do_something_with(text);
}
```

Equivalent

```rust
for text in receiver {
  do_something_with(text);
}
```

The loop will exit normally when the channel is empty and the Sender has been dropped. 

```rust
fn start_file_indexing_thread(texts: mpsc::Receiver<String>)
	-> (mpsc::Receiver<InMemoryIndex>, thread::JoinHandle<()>)
{
  let (sender, receiver) = mpsc::channel();
  
  let handle = thread::spawn(move || {
    for (doc_id, text) in texts.into_iter().enumerate() {
      let index = InMemoryIndex::from_single_document(doc_id, text);
      if sender.send(index).is_err() {
        break;
      }
    }
  });
  
  (receiver, handle)
}
```

#### Running the Pipeline

Stage3:

```rust
fn start_in_memory_merge_thread(file_indexs: mpsc::Receiver<InMemoryIndex>)
	-> (mpsc::Receiver<InMemoryIndex>, thread::JoinHandle<()>)
```

Stage 4:

```rust
fn start_index_writer_thread(big_indexs: mpsc::Receiver<InMemoryIndex>, output_dir: &Path)
	-> (mpsc::Receiver<PathBuf>, thread::JoinHandle<io::Result<()>>)
```

Stage 5:

```rust
fn merge_index_files(files: mpsc::Receiver<PathBuf>, output_dir: &Path)
	-> io::Result<()>
```

Final running code:

```rust 
fn run_pipeline(documents: Vec<PathBuf>, output_dir: PathBuf)
	-> io::Result<()>
{
  // Launch all five stages of the pipeline.
  let (texts, h1) = start_file_reader_thread(documents);
  let (pints, h2) = start_file_indexing_thread(texts);
  let (gallons, h3) = start_in_memory_merge_thread(pints);
  let (files, h4) = start_index_writer_thread(gallons, &output_dir); 
  let result = merge_index_files(files, &output_dir);
 
  // Wait for threads to finish, holding on to any errors that they encounter.
  let r1 = h1.join().unwrap(); 
  h2.join().unwrap(); 
  h3.join().unwrap();
  let r4 = h4.join().unwrap();
  
  // Return the first error encountered, if any.
  // (As it happens, h2 and h3 can't fail: those threads 
  // are pure in-memory data processing.)
  r1?;
  r4?;
  result
}
```

#### Channel Features and Performance

`std::sync::mpsc` is "multiproducer, single-consumer".

![image-20220807101845246](/img/2022-07-05-Programming-Rust/image-20220807101845246.png)

`Sender<T>` implements the Clone trait. To get a channel with multiple senders, simply create a regular channel and clone the sender as many times as you like. You can move each Sender value to a different thread.

A `Receiver<T>` can’t be cloned, so if you need to have multiple threads receiving values from the same channel, you need a `Mutex`. 

Rust Passage has been carefully optimized. When the channel was created, Rust used the one-time queue. If an object is sent only through this channel, the minimal cost is guaranteed. If you send a second value, Rust will switch to a different queue to achieve it. This will be achieved in the long term, with the intention of allowing the channel to transfer many values while keeping the allocation costs to a minimum. If you choose to clone Sender, Rust must retreat to another achievement that will guarantee the safety of multiple threads at the same time. However, even the slowest achievement of the three was an unlocked queue, so the sending and receiving values were at most a few atomic operations involving a stacking of memory allocations plus a transfer to themselves. System calls are required only when teams are empty and thread is required to be dormant. Of course, the traffic through the corridors at this point is not by any means the largest.

Sends faster than the receiving and processing values. This could lead to a build-up of values within the channel. Rust borrowing Unix Pipe. Unix uses *backpressure* to force the fast-transmission end to slow down. Each one of the Unix systems has a fixed size, and if a process attempts to write data to a pipe that is likely to be full at any time, the system will block the process directly until there is space in the pipe. ♪ Rust's Equivalent Mechanism ♪

```rust
use std::sync::mpsc;

let (sender, receiver) = mpsc::sync_channel(1000);
```

Synchronization channels, like conventional channels, need to be created to specify what value it can save. `sender.send(value)` is a potential blocking operation for synchronized channels.

#### Thread Safety: Send and Sync

This is mostly true, but Rust’s full thread safety story hinges on two built-in traits, `std::marker::Send` and `std::marker::Sync`.

* Types that implement `Send` are safe to pass by value to another thread. **They can be moved across threads**.
* Types that implement `Sync` are safe to pass by **non-mut reference to another thread**. They can be shared across threads.

By *safe* here, we mean the same thing we always mean: free from data races and other undefined behavior.

![image-20220807104741772](/img/2022-07-05-Programming-Rust/image-20220807104741772.png)

The few types that are neither Send nor Sync are mostly those that use mutability in a way that isn’t thread-safe. For example, consider `std::rc::Rc<T>`, the type of reference-counting smart pointers.

#### Piping Almost Any Iterator to a Channel

Unified iterative and thread conduits.

```rust
documents.into_iter()
  .map(read_whole_file)
  .errors_to(error_sender) // filter out error results
  .off_thread()            // spawn a thread for the above work
  .map(make_single_file_index)
  .off_thread()             // spawn another thread for stage 2 
  ...
```

You can define a trip.

```rust
use std::sync::mpsc;

pub trait OffThreadExt: Iterator {
  /// Transform this iterator into an off-thread iterator: the
  /// `next()` calls happen to a separate worker thread, so the
  /// iterator and the body of your loop run concurrently.
  fn off_thread(self) -> mpsc::IntoIter<Self::Item>;
}
```

Then achieve this tripit for this iterative.

```rust
use std::thread;

impl<T> OffThreadExt for T
where T: Iterator + Send + 'static,
      T::Item: Send + 'static
{
  fn off_thread(self) -> mpsc::IntoIter<Self::Item> {
    // Create a channel to transfer items from the worker thread.
    let (sender, receiver) = mpsc::sync_channel(1024);

    // Move this iterator to a new worker thread and run it there.
    thread::spawn(move || { 
      for item in self {
        if sender.send(item).is_err() { 
          break;
        } 
      }
    });
    // Return an iterator that pulls values from the channel.
    receiver.into_iter()
  }
}
```

#### Beyond Pipelines
Channels are not only useful in pipelines, they are also a fast and simple way to provide walk-in services for other threads in the same processes.

The channel also applies where one thread sends a request to another thread and looks forward to receiving some kind of response.

### Shared Mutable State
#### What Is a Mutex?
**Mutex** (or lock) is used to compel multiple threads to access specific data in turn.

mutex Protects data. mutex works in the following areas.

* Prevents data races, i.e., avoids multiple threads and reads and writes the same memory.
* Even if there is no data contest, even if all reading and writing are carried out sequentially in the program, if there is no mutex, different threads operations may overlap in an arbitrary manner.
* Mutex supports the rule that is maintained through invariant programming, i.e. you are responsible for initializing the protected data but each critical section.

#### `Mutex<T>`

Because the waiting list is both shared and modified, an `Mutex` must protect:

```rust
use std::sync::Mutex;

/// All threads have shared access to this big contex struct.
struct FernEmpireApp {
  ...
  waiting_list: Mutex<WaitingList>,
  ...
}
```

Create `Mutex` code:

```rust
use std::sync::Arc;

let app = Arc::new(FernEmpireApp {
  ...
  waiting_list: Mutex::new(vec![]),
  ...
});
```

Create a new `Mutex` like create a new `Box` or `Arc`, but both `Box` and `Arc` mean stack distribution, and `Mutex` is a simple lock. If you want to assign `Mutex` to a stack, it must be clearly indicated, just like here, using `Arc::new` to create the whole application, and using `Mutex::new` to protect data. These two types are often used together, `Arc` allows data to be shared across thread, while `Mutex` facilitates data can be modified across thread.

Use `Mutex`:

```rust
impl FernEmpireApp {
  /// Add a player to the waiting list for the next game.
  /// Start a new game immediately if enough players are waiting.
  fn join_waiting_list(&self, player: PlayerId) {
    // Lock the mutex and gain access to the data inside.
    // The scope of `guard` is a critical section.
    let mut guard = self.waiting_list.lock().unwrap();
    
    // Now do the game logic.
    guard.push(player);
    if guard.len() == GAME_SIZE {
      let players = guard.split_off(0);
      self.start_game(players);
    }
  }
}
```

The only way to obtain data is to call the `.lock()` method:

```rust
let mut guard = self.waiting_list.lock().unwrap();
```

`self.waiting_list.lock()` It'll be blocked to the point where it can be obtained again. mutex 。 This method calls for the returned `MutexGuard<WaitingList>` value as a simple envelope for `&mut WaitingList`. With the Deref type conversion, the waitinglist method can be called directly on this board:

```rust
guard.push(player);
```

This guard even allows us to refer directly to the bottom data. Rust's lifetime system ensures that these references do not exceed the lifetime of the guard itself. Without the lock, it is impossible to access the data in Mutex.

The lock will also be released after the guard has been removed.

```rust
if guard.len() == GAME_SIZE {
  let players = guard.split_off(0);
  drop(guard); // don't keep the list locked while starting a game
  self.start_game(players);
}
```

#### mut and Mutex

In Rust, `&mut` means *exclusive access*.

But Mutex does have a way: the lock. In fact, a mutex is little more than a way to do exactly this, to provide *exclusive* (mut) access to the data inside, even though many threads may have *shared* (non-mut) access to the Mutex itself.

Rust’s type system is telling us what Mutex does. It dynamically enforces exclusive access, something that’s usually done statically, at compile time, by the Rust compiler.

(You may recall that `std::cell::RefCell` does the same, except without trying to support multiple threads. `Mutex` and `RefCell` are both flavors of **interior mutability**, which we covered .)

#### Why Mutexes Are Not Always a Good Idea

However, threads that use mutexes are subject to some other problems that Rust doesn’t fix for you:

* Valid Rust programs can’t have data races, but they can still have other *race conditions*— situations where a program’s behavior depends on timing among threads and may therefore vary from run to run. Some race conditions are benign. Some manifest as general flakiness and incredibly hard-to-fix bugs. Using mutexes in an unstructured way invites race conditions. It’s up to you to make sure they’re benign.
* Shared mutable state also affects program design. Where channels serve as an abstraction boundary in your code, making it easy to separate isolated components for testing, mutexes encourage a “just-add-a-method” way of working that can lead to a monolithic blob of interrelated code.
* Lastly, mutexes are just not as simple as they seem at first, as the next two sections will show.

All of these problems are inherent in the tools. Use a more structured approach when you can; use a Mutex when you must.

#### Deadlock

```rust
let mut guard1 = self.waiting_list.lock().unwrap();
let mut guard2 = self.waiting_list.lock().unwrap(); // deadlock
```

Suppose the first call to self.waiting_list.lock() succeeds, taking the lock. The second call sees that the lock is held, so it blocks, waiting for it to be released. It will be waiting forever. The waiting thread is the one that’s holding the lock.

To put it another way, the lock in a Mutex is not a recursive lock.

Rust’s borrow system can’t protect you from deadlock. The best protection is to keep critical sections small: get in, do your work, and get out.

It’s also possible to get deadlock with channels. 

#### Poisoned Mutexes

If a thread panics while holding a Mutex, Rust marks the Mutex as *poisoned.* Any subsequent attempt to lock the poisoned Mutex will get an error result. Our `.unwrap()` call tells Rust to panic if that happens, propagating panic from the other thread to this one.

#### **Multiconsumer Channels Using Mutexes**
```rust
pub mod shared_channel {
  use std::sync::{Arc, Mutex};
  use std::sync::mpsc::{channel, Sender, Receiver};
  
  /// A thread-safe wrapper around a `Receiver`.
  #[derive(Clone)]
  pub struct SharedReceiver<T>(Arc<Mutex<Receiver<T>>>); 
  
  impl<T> Iterator for SharedReceiver<T> {
    type Item = T;
    
    /// Get the next item from the wrapped receiver.
    fn next(&mut self) -> Option<T> {
      let guard = self.0.lock().unwrap(); 
      guard.recv().ok()
    } 
  }

  /// Create a new channel whose receiver can be shared across threads. 
  /// This returns a sender and a receiver, just like the stdlib's
  /// `channel()`, and sometimes works as a drop-in replacement.
  pub fn shared_channel<T>() -> (Sender<T>, SharedReceiver<T>) {
    let (sender, receiver) = channel();
    (sender, SharedReceiver(Arc::new(Mutex::new(receiver))))
  }
}
```

![image-20220807141745840](/img/2022-07-05-Programming-Rust/image-20220807141745840.png)

#### Read/Write Locks(`RwLock<T>`)

Whereas a mutex has a single lock method, a read/write lock has two locking methods, read and write. The RwLock::write method is like Mutex::lock. It waits for exclusive, mut access to the protected data. The RwLock::read method provides non-mut access, with the advantage that it is less likely to have to wait, because many threads can safely read at once. With a mutex, at any given moment, the protected data has only one reader or writer (or none). With a read/write lock, it can have either one writer or many readers, much like Rust references generally.

#### Condition Variables (Condvar)

In Rust, the std::sync::Condvar type implements condition variables. A Condvar has methods .wait() and .notify_all(); .wait() blocks until some other thread calls .notify_all().

#### **Atomics**

The std::sync::atomic module contains atomic types for lock-free concurrent programming. These types are basically the same as Standard C++ atomics, with some extras:

AtomicIsize and AtomicUsize are shared integer types corresponding to the single- threaded isize and usize types.

AtomicI8, AtomicI16, AtomicI32, AtomicI64, and their unsigned variants like AtomicU8 are shared integer types that correspond to the single-threaded types i8, i16, etc.

An AtomicBool is a shared bool value.

An `AtomicPtr<T>` is a shared value of the unsafe pointer type *mut T.

#### **Global Variables**

The simplest way to support incrementing PACKETS_SERVED, while keeping it thread-safe, is to make it an atomic integer:

```rust
use std::sync::atomic::AtomicUsize;

static PACKETS_SERVED: AtomicUsize = AtomicUsize::new(0);
```

Once this static is declared, incrementing the packet count is straightforward:

```rust
use std::sync::atomic::Ordering; 

PACKETS_SERVED.fetch_add(1, Ordering::SeqCst);
```

Atomic globals are limited to simple integers and Booleans. Still, creating a global variable of any other type amounts to solving two problems.

First, the variable must be made thread-safe somehow, because otherwise it can’t be global: for safety, static variables must be both Sync and non-mut. Fortunately, we’ve already seen the solution for this problem. Rust has types for safely sharing values that change: Mutex, RwLock, and the atomic types. These types can be modified even when declared as non-mut. It’s what they do. (See “mut and Mutex”.)

Second, static initializers can only call functions specifically marked as const, which the compiler can evaluate during compile time. Put another way, their output is deterministic; it depends only on their arguments, not any other state or I/O. That way, the compiler can embed the results of that computation as a compile-time constant. This is similar to C++ constexpr.

 Rust limits what const functions can do to a small set of operations, which are enough to be useful while still not allowing any nondeterministic results. const functions can’t take types as generic arguments, only lifetimes, and it’s not possible to allocate memory or operate on raw pointers, even in unsafe blocks. We can, however, use arithmetic operations (including wrapping and saturating arithmetic), logical operations that don’t short-circuit, and other const functions. For example, we can create convenience functions to make defining statics and consts easier and reduce code duplication:

```rust
const fn mono_to_rgba(level: u8) -> Color { 
  Color {
    red: level, 
    green: level, 
    blue: level, 
    alpha: 0xFF
  } 
}
const WHITE: Color = mono_to_rgba(255); 
const BLACK: Color = mono_to_rgba(000);
```

Combining these techniques, we might be tempted to write:

```rust
static HOSTNAME: Mutex<String> =
  Mutex::new(String::new());  // error: calls in statics are limited to
                              // constant functions, tuple structs, and
                              // tuple variants
```

Unfortunately, while AtomicUsize::new() and String::new() are const fn, Mutex::new() is not. In order to get around these limitations, we need to use the lazy_static crate.

We can declare a global Mutex-controlled HashMap with lazy_static like this:

```rust
use lazy_static::lazy_static;
use std::sync::Mutex;

lazy_static! {
	static ref HOSTNAME: Mutex<String> = Mutex::new(String::new());
}
```

Using lazy_static! imposes a tiny performance cost on each access to the static data. The implementation uses std::sync::Once, a low-level synchronization primitive designed for one-time initialization. Behind the scenes, each time a lazy static is accessed, the program executes an atomic load instruction to check that initialization has already occurred. (Once is rather special purpose, so we will not cover it in detail here. It is usually more convenient to use lazy_static! instead. However, it is handy for initializing non-Rust libraries; for an example, see “A Safe Interface to libgit2”.)

### **What Hacking Concurrent Code in Rust Is Like**

Rust insists on safety, so from the moment you decide to write a multithreaded program, the focus is on building safe, structured communication. Keeping threads mostly isolated is a good way to convince Rust that what you’re doing is safe. It happens that isolation is also a good way to make sure what you’re doing is correct and maintainable. Again, Rust guides you toward good programs.

## **Chapter 20. Asynchronous Programming**

Asynchronous tasks are similar to threads, but are much quicker to create, pass control amongst themselves more efficiently, and have memory overhead an order of magnitude less than that of a thread. 

### **From Synchronous to Asynchronous**

![image-20220817164154643](/img/2022-07-05-Programming-Rust/image-20220817164154643.png)

The text provides examples of synchronized requests for HTTP to return, and it can be seen that most of the time has been spent waiting.

#### **Futures**

`std::future::Future`

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

```rust
pub enum Poll<T> {
    /// Represents that a value is immediately ready.
    #[lang = "Ready"]
    #[stable(feature = "futures_api", since = "1.36.0")]
    Ready(#[stable(feature = "futures_api", since = "1.36.0")] T),

    /// Represents that a value is not ready yet.
    ///
    /// When a function returns `Pending`, the function *must* also
    /// ensure that the current task is scheduled to be awoken when
    /// progress can be made.
    #[lang = "Pending"]
    #[stable(feature = "futures_api", since = "1.36.0")]
    Pending,
}
```

A Future represents an operation that you can test for completion. A future’s poll method never waits for the operation to finish: it always returns immediately. If the operation is complete, poll returns Poll::Ready(output), where output is its final result. Otherwise, it returns Pending. If and when the future is worth polling again, it promises to let us know by invoking a *waker*, a callback function supplied in the Context. We call this the “piñata model” of asynchronous programming: the only thing you can do with a future is whack it with a poll until a value falls out.



## Chapter 21. Macros

During the compilation period, macros will be developed before type checks and machine code generation.

### Macro Basics

* Working with a declared macro as defined in `macro_rules!`, by matching the pattern.
* In pattern or template, the brackets can be replaced by square brackets or brackets. They make no difference.

```rust
assert_eq!(gcd(6, 10), 2);
assert_eq![gcd(6, 10), 2)];
assert_eq!{gcd(6, 10), 2}			// 注意结尾这里分号是可选的，也可以加上
```

* The same is true for calls of macros. As is customary, calls for `assert_eq!` are in round brackets, calls for `vec!` are in square brackets, and brackets are used for `macro_rules!`.

#### Basics of Macro Expansion

* During the compilation period, Rust has developed macros very early. It cannot be called before the macro is defined, because Rust will open every macro call, which occurs before the remaining code of the program is viewed.
* Regular expression operates on a character set, while pattern operates on a token. Another important difference between regular expression and macro mode is that round brackets and blocks always appear in Rust. Checks are made before macros expand.
* Notes and spaces are not token, so they do not affect mode matching.
* There may normally be errors in the argument part using `$left:expr` instead of `$left`. Rust will not immediately find this error, and it will replace `$left` as a replacement until an error occurs when this macro is called.

#### Unintended Consenquences

The correct definition of the `assert_eq!` macro is:

```rust
// 标准库中的定义
macro_rules! assert_eq {
    ($left:expr, $right:expr $(,)?) => {
        match (&$left, &$right) {				// 这里用的是引用
            (left_val, right_val) => {
                if !(*left_val == *right_val) {
                    let kind = $crate::panicking::AssertKind::Eq;
                    // The reborrows below are intentional. Without them, the stack slot for the
                    // borrow is initialized even before the values are compared, leading to a
                    // noticeable slow down.
                    $crate::panicking::assert_failed(kind, &*left_val, &*right_val, $crate::option::Option::None);
                }
            }
        }
    };
}
```

Why don't you write that?

```rust
if !($left == $right) {
  panic!("assertion failed: `(left == right)` \
    				(left: `{:?}`, right: `{:?}`)", $left, $right)
}
```

If `assert_eq!(letters.pop(), Some('z'))` calls this way, because `letters.pop()` removes a value from a vector, a different value arises when a second call is made, which is why `$left` and `$right` in the actual macros only save their values once.



Then why does it have to be quoted? Can't it be written like that?

```rust
macro_rules! bad_assert_eq {
    ($left:expr, $right:expr) => {
        match ($left, $right) {		// 这里不用引用
            (left_val, right_val) => {
                if !(left_val == right_val) {
                    panic!("assertion failed" /* ... */);
                }
            }
        }
    };
}
```

If the input parameter is `String`, then the ownership will be moved to the variable. Therefore, a reference is used here.

> In short, macros can do surprising things.

#### Repetition

`vec!` Macro in Standard Library

```rust
macro_rules! vec {
    () => (
        $crate::__rust_force_expr!($crate::vec::Vec::new())
    );
    ($elem:expr; $n:expr) => (
        $crate::__rust_force_expr!($crate::vec::from_elem($elem, $n))
    );
    ($($x:expr),+ $(,)?) => (
        $crate::__rust_force_expr!(<[_]>::into_vec(box [$($x),+]))
    );
}
```

* `$( PATTERN ), *` will match any `,`-separated markers, each of which will match an `PATTERN` in the list.

| Pattern    | Meaning                                        |
| ---------- | ---------------------------------------------- |
| $( ... )*  | Match 0 or more times with no separator        |
| $( ... ),* | Match 0 or more times, separated by commas     |
| $( ... );* | Match 0 or more times, separated by semicolons |
| $( ... )+  | Match 1 or more times with no separator        |
| $( ... ),+ | Match 1 or more times, separated by commas     |
| $( ... );+ | Match 1 or more times, separated by semicolons |
| $( ... )?  | Match 0 or 1 times with no separator           |
| $( ... ),? | Match 0 or 1 times, separated by commas        |
| $( ... );? | Match 0 or 1 times, separated by semicolons    |

Let's wrap this up:

* `*` matches 0 or more times
* `+` matches at least once.
* `?` match up to one.

Getting to understand this complicated shit.

```rust
<[_]>::into_vec(box [$($x),+])
```

* Creates a boxed array and converts the boxed array to a vector using `[T]::into_vec` method.
* `<[_]>` is an unconventional writing expression for some types of slices (“slace of something”). Like `fn()`, `&str`, or `[_]`, there is no clear type, and must be wrapped in a pointy brackets `<>`.

### Built-In Macros

The following macros are built-in and are coded hard in `rustc`.

* `file!()`, `line!()`, `column!()`
* `stringingfy!(...tokens...)`
* `concat!(str0, str1, ...)`

## Chapter 22. Unsafe Code
