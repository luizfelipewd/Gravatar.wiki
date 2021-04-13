# How to Use

#### Add Package

```
dotnet add package Gravatar
````

#### Code

```csharp
using LFWDGravatar;

public class MyClass
{
    public void myMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
````