# Pre-define compiler macros
* `#ifdef`, `#else`, `#endif`
* `#ifndef`, `#else`, `#endif`
* `#if`, `#else`, `#endif`

# Method
`#ifdef`, `#ifndef` and `#if` must be used in a pair with `#endif`, and `#else` is optional. `#ifdef` can be expressed as `#if defined()`. Here is an example.
```C++
#if defined(__STDC__) || defined(__cplusplus) || defined(_MSC_EXTENSIONS)
typedef void * t_pointer;
#else
typedef char * t_pointer;
#endif
```
The above codes mean that the type of variable `t_pointer` is a void pointer if one of `__`STDC`__`, __cplusplus and _MSC_EXTENSIONS is defined as macro using `#defined`, otherwise `t_pointer` is a char pointer. And we can use another way to achieve the same result.
```C++
#ifdef __cplusplus
typedef void * t_pointer;
#else
typedef char * t_pointer;
#endif
```
The difference between `#if` and `#ifdef` is that `#if` can be followed an expression while `#ifdef` can followed by only a macro. And `ifndef` is the opposite of `ifdef`.
In the development, the pre-defined compiler macros can be used in the test instead of commenting the codes you don't want to compile. Here is an example.
```C++
#ifdef TEST_FLAG
SOME CODE YOU WANT TO COMPILE
#else
SOME CODE YOU DO NOT WANT TO COMPILE
#endif
```
In the .h file, you should `#define TEST_FLAG`, and include this .h file in your codes.> 
***

