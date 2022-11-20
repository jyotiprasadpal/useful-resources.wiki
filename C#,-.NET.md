   - ### Threading
     - [Threading in C# - Joseph Albahari](http://www.albahari.com/threading/)
     - [Parallel Programming in .NET Framework 4: Getting Started -  Alexandra Rusina](https://blogs.msdn.microsoft.com/csharpfaq/2010/06/01/parallel-programming-in-net-framework-4-getting-started/)
     - [Parallel Programming in .NET](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/)

   - ### Books
     - [CLR via C# (Developer Reference)](https://www.amazon.in/CLR-via-C-Developer-Reference-ebook/dp/B00JDMQJKQ/ref=sr_1_1?crid=374BYDP0ZC92O&keywords=clr+via+c%23+4th+edition&qid=1668274348&qu=eyJxc2MiOiIxLjI4IiwicXNhIjoiMC4wMCIsInFzcCI6IjAuMDAifQ%3D%3D&sprefix=CLR+via+%2Caps%2C310&sr=8-1)
     - [C# 11 and .NET 7 – Modern Cross-Platform Development Fundamentals - Seventh Edition: Start building websites and services with ASP.NET Core 7, Blazor, and EF Core 7 | Mark J. Price](https://www.amazon.in/gp/product/1803237805/ref=sw_img_1?smid=A1B3QCSGQH41YA&psc=1)
     - [markjprice/cs10dotnet6](https://github.com/markjprice/cs10dotnet6/blob/main/book-links.md#signalr)
     - [Programming ASP.NET Core | Dino Esposito](https://www.amazon.in/Dino-Esposito/e/B001ILIFJ8/ref=dp_byline_cont_book_1)  
     - [Professional C# and .NET | Christian Nagel](https://www.amazon.in/Christian-Nagel/e/B001HD1WLA?ref=sr_ntt_srch_lnk_1&qid=1668962278&sr=8-1)

   - ### Tools
     - [Visual Studio](https://visualstudio.microsoft.com/)
     - [Regex](http://regexstorm.net/) 

# Questions

### CLR Basics
#### What is the difference between HashTable and dictionary? 
#### Why you should override GetHashCode when you override Equals? 

### Types
#### Is static good? if yes when? Explain use of static from thread safety and unit test-ability perspective? 
#### Give examples of immutable types in C#? 
#### What are the pros and cons of immutable types? 
#### Design immutable type. 
#### Explain how memory will be allocated in below code?
```
     class A {
        int a = 10;
        string s;

        public A() {
            s = "hello";
        }
        
        method() {
            int b = 20;
        }
     }

     A a = new A();
     a.method();
```

#### A customer type has id and name. How to sort customer based on id/name?

### Collections
#### How hash table works? 
#### Design a type Employee to be used as key in dictionary? 
#### Implement LinkedList type. How to make LinkedList iterable so that you can use foreach loop? 

### Events and Delegates
#### Why events exist? What are the advantages of events over delegates? 

### Threading
#### When can race conditions happen? 
#### Give an example code when deadlocks can happen? 
#### Why lock on value types and lock on this not advisable? 
#### Can we access UI control from non UI thread in WinForms/WPF? if so, how? 
#### update Thread 1 from Thread 2 when file download is completed? What are the signalling constructs? 



