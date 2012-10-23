Clang supports adding attributes now (I think) and emitting them in LLVM IR.

In Doug Gregor's [Extending Clang](http://llvm.org/devmtg/2011-11/Gregor_ExtendingClang.pdf) presentation, he talks about two different ways to do attributes.

## Built-in `annotate` attribute
Your annotation is just a string argument passed to `annotate`:
```cpp
int foo __attribute__((annotate("grappa_global")));
```
* In LLVM IR, these annotations show up as "calls" to `@llvm.var.annotation`: https://gist.github.com/3615160
* Some instructions on how to parse these in an LLVM Pass: [Stack Overflow: AnnotationManager](http://stackoverflow.com/questions/4976298/modern-equivalent-of-llvm-annotationmanager)

## Build your own
It seems fairly supported to hack a new attribute into Clang. This is a bit more work, but more robust since I think it should allow you to restrict what kinds of things it can be put on (i.e. only declarations of pointers).
* Problem with this approach is you do have to make changes to Clang source code, but hopefully in a limited number of places. 
* As far as I can tell, it should **not** require the changes that Adrian and Joe had to make. There have been some efforts to improve how this is handled since 2.9 which they hacked. Will have to implement it to be sure.
* See: [Clang Internals - Adding Attributes](http://clang.llvm.org/docs/InternalsManual.html#AddingAttributes)

## Implementing enhanced syntax
* See [[Enhanced syntax]] (or [Enhanced syntax](Enhanced-syntax)).

## Existing support
| Compiler | Plugin support        |
|----------|-----------------------|
| GCC      | 4.7 has good support. |
| Clang    | Next to none.         |
| LLVM     | Highly extensible.    |

### Math support?

$$ \frac{1}{2} $$
