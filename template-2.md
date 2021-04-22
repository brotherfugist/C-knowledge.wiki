Declaring non-type template parameters with auto
This is another part of the strategy to use auto everywhere. With C++11 and C++14 you can use it to automatically deduce variables or even return types, plus there are also generic lambdas. Now you can also use it for deducing non-type template parameters.

https://www.codingame.com/playgrounds/2205/7-features-of-c17-that-will-simplify-your-code/declaring-non-type-template-parameters-with-auto

For example:

```
template <auto value> void f() { }

f<10>();               // deduces int
```