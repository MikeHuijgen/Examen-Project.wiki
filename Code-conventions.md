## Variables 

### [SerializedField] private
For this field we use normal `camelCase`.

```c#
[SerializedField] private float variable;
```

### Private 
For the private field we use `camelCase` and the name starts with `_`.

```c#
private float _variable;
``` 

### Public 
For the public field we use `PascalCase`.

```c#
public float Variable;
```  

### Protected
For the protected field we use `_` between every word.  

```c#
protected float my_variable;
```  

***

## Classes & structs

### Classes
Classes are always writen in `PascalCase`. Also the name need to explain the class and what it does.

```c#
private class MyClass()
{

}
```

### Structs
Structs just like classes they are always writen in `PascalCase`. 

```c#
private struct MyStruct()
{

}
```

***

## Methods
All methods always use `PascalCase`. 

```c#
private void MyMethod()
{

}
```

For methods with arguments we write the arguments in `camelCase`.

```c#
private void MyMethod(float myArgument)
{

}
```

***

## Events
All types of events are always writen with `PascalCase` and always starts with `On`.

The only exception is the `Action` if you dont use the `event` keyword before it. We use the action sometimes for storing an method to call later on in a different script.

```c#
public event Action OnAction;
```

```c#
public eventHandler OnEventHandler;
```

```c#
public UnityEvent OnUnityEvent;
```

***

## Scopes
Scopes are defined by using the [Allman brace](https://en.wikipedia.org/wiki/Indentation_style#Allman_style). If a scope only has one line we don't use the brace, but we put the line of code after the scope.

Normal scope with allman brace:

```c#
if (true)
{
   DoSomething();
}
else
{
   DoSomethingElse();
}
```

Scope without the allman brace:

```c#
if(true) DoSomethingElse();
```

***

## lambda
You can use a lambda if your method has only one line of logic or a variable reference to a different variable. 

```c#
private void SomeMethod() => DoSomething();
```

```c#
public float Speed => _speed;
```

***

## Enums
We Always start with `E` and `PascalCase`.

```c#
public enum EMyEnumType
{

}
```

***

## Interfaces
With an interface we always start with `I`.

```c#
public interface IMyInterface
{

}
```

