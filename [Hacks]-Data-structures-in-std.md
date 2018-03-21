These are the list of hacks for the data structures exposed in the standard library.

## `std::collections::HashMap`

> Cannot use `f32` and `f64` as keys (or) `f32` and `f64` cannot be hashed.

To avoid [floating point errors](http://floating-point-gui.de/), the floating types in Rust can't be hashed (i.e., they don't implement `Hash` trait). Hence, they can't be used in `HashMap`. An alternative way is to use the **now deprecated** [integer decoding](https://github.com/rust-lang/rust/blob/5c674a11471ec0569f616854d715941757a48a0a/src/libcore/num/f64.rs#L203-L216) method to represent the float as `({integer}, i16, i8)` tuple. Or, even better, you can unsafely `mem::transmute` the floating types to their equivalent sized integer types (`u32` for `f32`) and use them instead.