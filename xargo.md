Xargo builds and manages sysroots (a directory which is considered to be the root directory for the purpose of locating headers and libraries) `rustc --print sysroot`.
<br>
By default, xargo will only compile the core crate for the target. If you need a bigger subset of the standard crates, specify the dependencies in a Xargo.toml at the root of your Cargo project (right next to Cargo.toml).
<br>
`xargo check` will perform a normal sysroot build, followed by a 'check' build of your application

### compiler-builtins
compiler-builtins is a usefull crate when you are building the core crate yourself and need compiler-rt intrinsics (low-level routines). You can use this crate to get those intrinsics and solve the linker errors.