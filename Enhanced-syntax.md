# Grappa Syntax
Notes and ideas related to the enhanced C++ syntax that we'd like to have to write Grappa programs easier (and better). Most likely these will consist of uses of C++11 features such as lambdas, GCC (or C++11-style) attributes (on types or code blocks), and good old-fashioned compiler pragmas.

## TODO
* Nail down a list of global * analyses and try to decide which ones are implementable
* See if it looks like DragonEgg would carry attributes through to LLVM IR, and look into how Cilk constructs would appear in LLVM IR (probably have to do that ourselves?)
* Come up with syntax for if we did `grappa_spawn` and `grappa_for` as hijacked function calls

## Global pointers
- Use GCC-style variable attributes to annotate pointers that should be considered global.
```cpp
#define global __attribute__(grappa_global)
int global * xs;
```

### Compiler passes
- Straightforward transformation of dereferences to delegate ops
```cpp
int x = xs[i]; // => int x = SoftXMT_delegate_read(xs+i);
xs[i] = 1; // => SoftXMT_delegate_write(xs+i, 1);
```
- Cache adjacent dereferences
```cpp
int vstart = xoff[2*v];
int vend = xoff[2*v+1];
// generates:
int _buf[2];
Incoherent<int>::RO cxoff(xoff+2*v, 2, _buf);
int vstart = cxoff[0];
int vend = cxoff[1];
```
- Make compiler 'aware' of these global pointers and allow it to do caching around them as long as it knows it can hold onto the value.
    - If this pass is done after the compiler has determined which loads/stores it can keep in registers, then this might just happen automatically
    - LLVM passes can determine where things could be kept in registers to eliminate redundant loads, etc. 
        * Trick would be making sure it uses normal loads/stores to put temp values on the task's own stack (if not done right, could issue delegate ops for *all* loads/stores)
    - For instance, compiler can issue a single delegate read each for `xs[j]` & `xs[i]` in: `int distance = (xs[j]-xs[i])*(xs[j]-xs[i])`.

## Tasks
- Use lambdas to get a closure which 'captures' the stuff we'd need to package with the task
### Cilk-like  `spawn`
- Cilk uses a special keyword, we don't want to hack the frontend ourselves, so options are:
    - Use Cilk-Plus GCC branch, with DragonEgg plugin to do LLVM optimization and codegen passes.
    - *Not* GCC-style attributes can't go on statements (specifically function calls)
    - C++11 attributes can go on statements, but neither GCC or Clang supports these yet
- Do we want Cilk semantics as well?
    - Implicit `sync` when the `spawn` goes out of scope
- Example:
```cpp
int pair[2];
int x = 13;
grappa_spawn [=]() {
    pair[0] = compute1(x);
}();
auto t2 = [=](int n) { pair[1] = compute2(n); };
// creates public task by default
grappa_spawn t2(n);
```
    - Private spawn with optional location
```cpp
Node target = 2;
extern int global * xs;
// when 'target' node is specified, task *must* execute on that node, so spawn private task there
grappa_spawn(target) [=]() {
    xs[SoftXMT_mynode()] = 1;
}();
```

- *Or* Hijack a function call in the compiler (this could work for )

- Implementation Challenges:
    - Variable size tasks: We currently assume tasks are a fixed size, but the size/type of a lambda is determined by the implicit/explicit captures. We'd need to either:
        - Support variable-sized tasks
        - Implicitly cache global * to lambda on execution of task
        - Hack the compiler to give us an efficient compromise (like see if it can fit it into a 4-arg task directly or whether it has to generate RO/RW cache calls)
    - Determine what's local/remote (maybe we can get away with just assuming everything's remote and counting on cache/delegate short-circuiting to take care of things).
    - Do pass to find minimal set of captures (I doubt the default implementation does this), so if `x` and `y` or only ever accessed as `x+y` then we should be able to just pass `x+y` in the capture.
    - `sync`: what do we want it to do? We would need to implement a slightly smarter 'GlobalTaskJoiner' that implicitly waits at the end of the scope, but this should be doable.

## For loops
We've discussed using Cilk-style semantics in for loops. In particular, it would be useful to us to delay consistency on writes until after the loop is completed. This shouldn't affect syntax, though, so maybe we can worry about that later.

### Traditional loops
- Too general? We can only directly call `async_parallel_for` if it's doing `i++` and no funny business.
- Are there ways we could support generalized for loops? How does Cilk do it? Do they just create loop instances serially?
- Example:
```cpp
extern int global * xs;
int total = 0;
forall ( int i=0; i < N; i++ ) {
    fetch_add(&total, xs[i]);
}
```

### New C++11 for-each loops.
- Use attribute to mark the extents of the global array accesses.
- I have to say, I'm not actually very happy with this approach--seems to force a particular way of programming (one that I think not many C/C++ programmers are used to). And it's not a general solution because it doesn't allow you to index into multiple caches.
- Example:
```cpp
#define cache(addr, start, end) __attribute__(incoherent_cache(addr, start, end));
int total = 0;
forall (int& x : cache(xs, 0, N)) {
    fetch_add(&total, x);
}
```

- How to extend this kind of for-each loop to support multiple caches? Something like Chapel's zipper loop syntax? I'd rather just give indexes and let the compiler figure it out, it at all possible, but it may be that the analysis is too hairy.
- An alternate approach: use for-each syntax with 'range' construct to restrict to disallow weird for-loop trickery.
```cpp
forall (int i : range(0, N)) {
    fetch_add(&total, xs[i]);
}
```

### Lambda-based loops
- Lambdas have 'captures' which would let us determine what 

### Caching in for loops
- We can explicitly say what should be cached in a for loop with another GCC-style varible attribute
- `cached([induction expr = <induction variable>][, num elements = 1])`
    - `induction expression` lets it know which elements will be accessed in this iteration (*on second thought, what does this really give us beyond what can be implicitly determined?*)
```cpp
forall (int i = 0; i < N; i++) {
    // explicitly cache with offset
    int cached(i+offset) * cxs = xs;
    int cached(2*i,2) * cxoff = xoff;
}
```
