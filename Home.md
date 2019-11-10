Welcome to the ModernCPPNotes wiki!
# Introduction
## rvalues and lvalues
lvalues are values that have an address, for example declared values
```
int x = 69;
```
rvalues are values that don't have an address
example: values returned by functions

> a useful heuristic codetermine whether an expression is an lvalue is to dk if you can take its address. If you can it typically is an lvalue. if you can't then it is likely an rvalue

```C++
class Widget{
public:
    Widget(Widget&& rhs);//rhs is an lvalue, though it has an rvalue reference type
}
```

