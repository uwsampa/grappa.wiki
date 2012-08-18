Notes and ideas related to the enhanced C++ syntax that we'd like to have to write Grappa programs easier (and better). Most likely these will consist of uses of C++11 features such as lambdas, GCC (or C++11-style) attributes (on types or code blocks), and good old-fashioned compiler pragmas.

# For loops
Cilk-style
```cpp
cilk_for( int x=0; x < 2; x++ ) {
  // do stuff
}
```
