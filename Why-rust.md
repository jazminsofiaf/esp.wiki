What is so great about rust? and which are the reasons I want to try rust for embedded system?

Well the first answer to this questions is that I have been inspired by my concurrent programming teacher that now is also my tutor and we can considered him a huge fan.

I have been working with rust before and I really love it syntax, but it wasn’t always like that, I remember hate the compiler the first time I read: What is so great about rust? and which are the reasons I want to try rust for embedded system?

But clearly it was because I hadn’t read enough about the wonderful concept of ownership. At that time I was at Lyon, for academic exchange, and I was trying to learn really fast to finish a project before the semester ends. At the end I find my self reading a lot more that I was expected. I understand that in fact it was not safe what I was trying to do and the compiler was worming me about a potential runtime error!

The ownership is a concept created to avoid bugs such as the famous null pointer exception on java or doble free in C. This bugs frequently appears when there is more than one pointer that points to the same memory space.

Based on RAII pattern, when a variable goes out of scope, the value will be dropped, so to avoid problems it should be only one variable that owns each value. A value could change owner throw life program but there can only be one owner at a time.

Let me explain it with a little example

```
fn use_and_drop(x: Box<i32>) {
    println!("Using {}", x);
}//end of scope...drop x


fn main() {
    //Create a boxed i32
    let x = Box::new(5);
    let ref_x: &i32 = &x;

    // Error! Can't destroy x while the value is used later in scope.
   // use_and_drop(x); 
    
    println!("Using {}",  ref_x);
    use_and_drop(x);
}
```
When fun ends, x is no longer reachable. While other languages crash on runtime with a null rust would give a compiler exception.