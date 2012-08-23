# Grappa Syntax
Notes and ideas related to the enhanced C++ syntax that we'd like to have to write Grappa programs easier (and better). Most likely these will consist of uses of C++11 features such as lambdas, GCC (or C++11-style) attributes (on types or code blocks), and good old-fashioned compiler pragmas.

## Global pointers
Use GCC-style attributes to annotate pointers that should be considered global.

```cpp
#define global __attribute__(grappa_global)
int global * xs;
```

In the absence of any analyses or hints otherwise, dereference of a global pointer get turned into the appropriate calls to delegate operations. This re-writing should be done by a simple LLVM pass.

```python
int x = xs[i]; // => int x = SoftXMT_delegate_read(xs+i);
xs[i] = 1; // => SoftXMT_delegate_write(xs+i, 1);
```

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

