C++98 had a single set of rules for type deduction: for templates
C++ extends it to auto and decltype
C++ 14 further adds more context for auto and decltype

# Item 1: Understand template type deduction

A typical function looks like this:
```C++
template<typename T>
void f(ParamType param);

//and a call looks like this

f(expr); // call f with some expression
```
During compilation, compilers use expr to deduce 2 types: one for T and one or _ParamType_. These types are frequently different because of adornments like const or reference qualifiers

```C++
template<typename T>
void f(const T& param); //ParamType is const T&
int x = 0;
f(x); //call f with an int
```
In the above example T is deduced as int, but ParamType is deduced to be const int&
The type deduced for T is dependent not just on the type of expr, but also on the form of _ParamType_.

There are 3 cases based on _ParamType_
1. _ParamType_ is a pointer or a reference type, but not a universal reference
2. _ParamType_ is a universal reference
3. _ParamType_ is neither a pointer nor a reference