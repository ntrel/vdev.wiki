Generic function argument deduction syntax
---
I'll start with quite a complex example, after this section it gets easier ;-)

https://vlang.io/docs#generics has:
```rust
fn (r Repo<T>) find_by_id(id int) T?
```
Which means:
```rust
fn (r Repo<T>) find_by_id<T>(id int) T?
```
This can basically be called:
```rust
repo := Repo<User>{}
opt := repo.find_by_id(5)
```
Notice that `find_by_id<User>` is inferred, because `repo` is of type `Repo<User>`.
The problem with inferring `find_by_id<T>` from `r Repo<T>` is that T might already be a valid type name. So how does someone reading the signature know if the author meant T to be an existing type or an inferred generic type argument? Instead, if we had syntax to mean 'infer the type of this argument' then it would be clear. I suggest `TypeName!`:
```rust
fn (r Repo<T!>) find_by_id(id int) T?
```
Now the reader knows it is a generic function with an inferred argument T, not a normal function signature using an existing type T.

Inferred arguments
---
It's useful to easily see when an argument can be inferred, and the `T!` syntax makes this obvious.
Inferring the type of an argument is very common in generic code. Imagine `write` was implemented as a generic function:
```rust
fn write(v T!) {...}
...
write(5) // calls write<int>
write('hi') // calls write<string>
```
As the function doesn't need to refer to `T`, it could be allowed to infer the type just from the argument name:
```rust
fn write(v!) {...} // same
```
Functions as arguments
---
Consider this generic function declaration:
```rust
fn add(x!, y!) {return x + y}
```
Argument type inference is also useful when passing a function as a function argument. Below, `add`'s argument types can be inferred from the `op` function parameter type it is passed to:
```rust
fn calculate(int a, int b, op fn(int, int)int)
{
  return op(a, b);
}
...
x := calculate(2, 3, add) // passes add<int>
assert x == 5
```
For a more practical example, see the `find` example at the end.

Function literals
---
Function literal syntax is useful when a function will only be used in one place. Here, inference can also help:
```rust
fn (x, y) {return x + y} // function literal
```
For the above literal, argument type inference is implied - no need to write `(x!, y!)`. Note that these literals are actually implemented as generic functions. Function literals can also specify the argument types so they are not generic. Then one can be assigned to a variable.

Lambdas
---
*Lambda* functions imply `return`:
```rust
fn x! + y! // same as above function literal
```
The lambda argument list is deduced from the order of use of x! and y!. If the order must be different (which is unusual), then a function literal can be used instead.

Here's a practical example to find the portion of an array that starts with a certain value. We pass a function `pred` that returns true if the value was found. It returns a slice of the array starting with the found value.
(For simplicity, I'm not using a generic function for `find`):
```rust
fn (arr []int) find(pred fn(int)bool) []int {...}
...
a := [1,2,3]
b := a.find(fn e! == 2) // [2,3]
c := a.find(fn e! * e > 5) // [3]
```
Notice that for `c`, the second time `e` is used in the lambda expression, it does not use inference, as only the first use can have inference.

I have other potential ideas for the `identifier!` inference syntax, but I think that's enough for now!
