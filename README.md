[![Crates.io](https://img.shields.io/crates/v/const-util.svg)](https://crates.io/crates/const-util)
[![Documentation](https://docs.rs/const-util/badge.svg)](https://docs.rs/const-util)
[![Rust](https://img.shields.io/badge/rust-1.83.0%2B-blue.svg?maxAge=3600)](https://github.com/rust-lang/rust)

<!-- cargo-reedme: start -->

<!-- cargo-reedme: info-start

    Do not edit this region by hand
    ===============================

    This region was generated from Rust documentation comments by `cargo-reedme` using this command:

        cargo +nightly reedme

    for more info: https://github.com/nik-rev/cargo-reedme

cargo-reedme: info-end -->

Provides stable const implementations for some things missing from the standard library.

Currently implemented are
- Functions in [`result`](https://docs.rs/const-util/latest/const_util/result/) to unwrap [`Result`](https://doc.rust-lang.org/stable/core/result/enum.Result.html)s with generics or drop glue
- Functions in the [`concat`](https://docs.rs/const-util/latest/const_util/concat/) module to concat const strings and byte slices (even of generic length!).
- Functions in [`promote`](https://docs.rs/const-util/latest/const_util/promote/) to unsafely static promote arbitrary data
- [`destruct_tuple`](https://docs.rs/const-util/latest/const_util/macro.destruct_tuple.html) to destructure tuples with generic types or types with drop glue in them
- [`nonnull_from`](https://docs.rs/const-util/latest/const_util/mem/fn.nonnull_from.html) to create [`NonNull`](https://doc.rust-lang.org/stable/core/ptr/non_null/struct.NonNull.html)s from mutable and regular references
  conveniently
- [`man_drop_ref`](https://docs.rs/const-util/latest/const_util/mem/fn.man_drop_ref.html)/[`man_drop_mut`](https://docs.rs/const-util/latest/const_util/mem/fn.man_drop_mut.html) as a workaround for the lack of const
  [`Deref`](https://doc.rust-lang.org/stable/core/ops/deref/trait.Deref.html) implementations
- Functions in [`slice`](https://docs.rs/const-util/latest/const_util/slice/) to take subslices using ranges

<!-- cargo-reedme: end -->
