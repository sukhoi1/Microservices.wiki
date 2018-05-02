### How functional a language is C#
https://hackernoon.com/is-c-7-starting-to-look-like-a-functional-language-d4326b427aaa

1. emphasizes the use of functions, and
2. avoids state mutation (what about memory leaks?)

* 
* The functional nature of LINQ: Enumerable.Range(1, 100).Select(i => $”{i}%”);
* an expression-bodied property:  public double Circumference => PI * 2 * Radius;


### C# closures and memory leaks