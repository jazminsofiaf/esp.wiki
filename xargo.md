Xargo builds and manages sysroots (a directory which is considered to be the root directory for the purpose of locating headers and libraries) `rustc --print sysroot`.

### compiler-builtins
compiler-builtins is a usefull crate when you are building the core crate yourself and need compiler-rt intrinsics (low-level routines). You can use this crate to get those intrinsics and solve the linker errors.