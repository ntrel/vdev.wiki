Generic function argument deduction
===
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
I have other use-cases for the `identifier!` inference syntax, but I think that's enough for now!
