# The Zwyx Programming Language

Zwyx is a compiled, imperative, statically-typed programming language. Its syntax is most similar to C, and also draws some inspiration from Ruby, however it is overall very different from either of these languages.

## Zwyx Basics
A Zwyx program is made up of **statements**. A statement is any number of **names**, which are joined together by **operators**. Unlike in C, semicolons are not used to mark the end of a statements. Instead, a name that is not followed by an operator marks the end of a statement.

The characters allowed in names are upper and lower case letters, digits and underscores, and the first character cannot be a digit.

Like C, Zwyx is a **free-format** language. Whitespace (spaces, tabs and newlines) is used to separate statements and is otherwise ignored.

## Comments
Single-line comments are indicated with a starting # symbol.

## The Main Method
The **main method** indicates the start of execution for the compiled code. It is indicated as follows.

```
;~{
    # compiled code goes here
}
```

## Variable Declaration
The **define** operator (:) is used to declare variables.

Declaring an integer variable named "x":

`x:int`

## Assignment
The **assignment** operator (=) is used for assignment.

Assigning the value 5 to x:

`x = 5`

Declaration and assignment can occur in the same statement:

`x:int = 5`

## String literals and printing output
The **print** unit is used to print to the console. To print a line of text with **print**, you can use **print.line** with the **insertion** operator (::) and a **string literal**, which is text inside " symbols:

`print.line::"Hello, World!"`

To print an integer, you can use **print.d**. This uses the same insertion operator:

`print.d::x`

The insertion operator is actually interchangeable with the assignment operator, with one difference that will be discussed soon.

## Methods
**Methods** are indicated with braces {}. They are similar to **functions** in other languages. However, they behave a little differently. In particular, methods in Zwyx do not take an explicit list of *arguments* like they do in most other languages. We will deal with how to pass data into methods a little later. For now, the thing to note is that an **anonymous method**, which is created using braces {} and nothing else, has access to all the variables in the surrounding scope. Additionally, the **return** value of a method is the value of the last statement in the method.

Declare an integer named "y" and assign it the value of x plus 2:

`y:int = { x + 2 }`

Note that since any pair of braces on its own is considered a method, any pair of braces can contain more than one statement. The following is perfectly valid:

`y:int = {z:int=2 x+z}`

This declares an integer named "z" within the method, sets its value to 2, and then returns the sum of x and z, and sets the value of y to that sum.

Like in C, braces also define **scope**. This means that z only has meaning within this anonymous method, and any reference to it elsewhere will give a compiler error.

Resolution of the operators follows standard order of operations, so the following:

`y:int = 2 + 4 * 6`

will set y to 26.

Also regarding operator precedence, this is the difference between the assignment and insertion operators: The assignment operator binds *low*, while the insertion operator binds *high*. So these two statements are the same, with the braces being necessary in the second one:

`y:int = x + 2`
`y:int::{x+2}`

## Structs
A **struct** is a compound unit containing any number of other data units. The following defines a struct named "Point" containing two members named "x" and "y":

```
Point:{
    x:int
    y:int
}
```

This is the one special construction where braces do not indicate a method. This construction merely defines a **type**. To actually use this struct an **instance** of it must be created. The following creates an instance of the struct Point named "p":

`p:Point`

You can use the **subunit** operator (.) to access a struct instance's members:

```
p.x = 1
p.y = 4
```

However, there is another way to do this: you can use this operator to create an anonymous method which takes a struct as its **context**:

```
p.{
    x = 1
    y = 4
}
```

**Context** is the way to pass data into a method in Zwyx. When an anonymous method has a context, the compiler searches inside the context when it's trying to resolve variable names.

You can access variables names this way in the same statement that a struct instance is defined:

```
p:Point.{
    x = 1
    y = 4
}
```

You might be wondering what happens if there is already a separate variable outside the anonymous method with the same name as one inside the context. There is a strict algorithm for resolving variable names in order to handle name collisions. The algorithm is as follows. first, search inside the current scope, then the surrounding scope, then the scope surrounding that scope, etc., *then*, return to the current scope and traverse each surrounding scope again, this time searching inside the *context* of each scope if it has one. Here is an illustration:

```
a:int
b.{
    c:int
    d:int
    e.{
        f:int
        g:int
    }
}
```

When resolving a variable name inside the innermost method, here is order in which methods and contexts will be searched:
1. The method itself, containing f and g
2. The method containing c and d
3. The method containing a
4. The struct e
5. The struct b

This means that, similar to many other languages like C, a variable defined in an inner scope will "shadow" a variable with the same name defined in an outer scope. However, there is an additional rule that a variable defined in an outer scope will "shadow" a variable with the same name in an inner scope's *context*. So, how do you refer to that same-named variable in the context? You can use the $ symbol, which is a shorthand way to refer to the context:

```
p:Point
x:int = 7
p.{
    $.x = x
}
```

There are two variables named "x" here: One in the outer scope, and the other inside the struct p. On the fourth line, the variable name on the right will resolve to the x in the outer scope. However, to find the variable name on the left, p will be searched immediately, since the name here is a subunit of $, the context, which is p. Therefore, this name will resolve to the one in p instead.

You can refer to outer contexts by suffixing $ with . and an integer. This:

```
a.{
    b.{
        $.2.x = x
    }
}
```

is the same as this:

`a.x = b.x`

*$.1* refers to the innermost context that can be found (so it's exactly the same as $), *$.2* refers to the *second* innermost context, etc.

One final thing to note is something called **anonymous instantiation**. This happens when a struct type name is used without the define operator or an instance name:

```
Point.{
    x = 1
    y = 5
}
```

When this happens, the struct's lifetime only lasts as long as the anonymous method that has it as a context. The struct and its members cannot be referred to outside of this. Here, nothing useful is occurring; x and y are set and then the struct is immediately deallocated. However, there are a number of important uses for this. One of these uses is with **print** for more convenient formatting of output. In this example I will introduce **print.s**, which prints a string without adding a newline, and **print.endl**, which prints only a newline.

```
x~int = 5
print.{s::"The value of x is " d::x s::"." endl}
```

## Default Methods
The **default method** is a special method that can be defined in a struct, whose context is that struct. It is represented using the ; character.

```
print_sum:{
    a:int
    b:int
    ;:{
        print.d::{a+b}
    }
}
```

This is how functions with arguments can be defined. To call this function, create an anonymous instance of print_sum, and then, in the associated anonymous method, set the arguments to the correct values and call the default method.

`print_sum.{a=1 b=4 ;}`

Note that the ; character is necessary. Without it, the arguments will be set but then nothing will actually happen.

This can be thought of as similar to the named argument syntax used in other languages. However, it offers a great deal of flexibility in how the arguments are used.

`print_sum.{a=1 b=1 ; b=2 ; b=3 ; b=4 ;}`

This will print the numbers 2, 3, 4 and 5. The argument a only needs to be set to 1 once, and then that value will be used in every call to the method. This is because the method always uses the same struct. The argument b is the only one that needs to be changed. 

Also, as you might have guessed, the main method is also defined with a ; because it is the default method of the main file.

When you use the name of a function without an associated anonymous method, the default method is called automatically.

```
print_some_stuff:{;:{print.line::"some stuff"}}
print_some_stuff
```

Since methods can return values, structs with default methods (hereafter referred to as "functions") can return values. Like in anonymous methods, the return value is always indicated by the last statement.

```
double_sum:{ a:int b:int ;~{
    sum:int = a + b
    sum * 2
}}
print.d::double_sum.{a=4 b=9 ;}
```

Since methods can only return one value, functions can also only return one value. However, the fact that functions are also *structs* gives us a way to *indirectly* return multiple values, and handle errors.

```
div_mod:{ dd:int dv:int r:int q:int err:int=0 ;:{
    {dv == 0}?{
        err = 1
    }^{
        q = dd / dv
        r = dd % dv
    }
}}
```

Since functions are structs, they can be instantiated *non-anonymously*, giving us a name to get the return values and error from.

```
result~div_mod.{dd=13 dv=2 ;}
{result.err != 0}?{
    print.line::"Cannot divide by 0!"
}^{
    print.{s::"result is: " d::result.q s::", remainder is: " d::result.r endl}
}
```

However, there is another place where we can handle the return values and error: inside the same anonymous method where we set the arguments, *after* we call the default method.

```
div_mod.{dd=13 dv=2 ;
    {err.count != 0}?{
        print.line::"Cannot divide by 0!"
    }^{
        print.{s::"result is: " d::q s::", remainder is: " d::r endl}
    }
}
```

## Insertion directly into structs
The insertion operator can be used to insert something directly into a struct, rather than one of its members. When this happens, the value will be inserted into the first element of the struct.

```
p:Point
p::2
```

Here, the element x in struct p is set to 2.

Among other things, this allows you to pass a single argument into a function. When this happens, the default method of the struct is called automatically.

```
print_plus_2:{
    arg:int
    ;:{
        print.d::{arg+2}
    }
}

print_plus_2::5
```

And now you know how print.line and print.d work: they are functions taking a single argument.

## Commas
Commas can be used as a shorthand for setting a struct's members in the order in which they were declared. Each comma indicates an insertion, so a final comma on the end is always needed.

`p:Point.{1,4,}`

This can also be done with functions. When you call the default method, the member counter in the compiler is automatically reset to the first member, allowing you to use the same syntax again for another call.

`print_sum.{1,4,; 2,5,;}`

## Control Flow
Control flow is obtained with the use of operators. These are ? (branch), ^ (else) and ?* (while).

This executes c if a evaluates to 0, otherwise it executes b:

`a ? b ^ c`

This repeatedly executes b until a evaluates to 0:

`a ?* b`

In contrast with many other languages, a single = sign is used for equality checking. The other comparison operators are as expected: <, >, <=, >=.

The only *and* and *or* operators currently implemented are the bitwise & and |. Short-circuiting optimization for conditionals is not implemented yet, so doing this can cause a crash:

```
{ob & ob.el}?{
}
```

There is no built-in switch statement, but the use of context can create something similar.

```
write_number_as_word:{ number:int ;:{
    print.{
        number.{
            {$==0}?{s::"zero"}
            ^{$==1}?{s::"one"}
            ^{$==2}?{s::"two"}
            ^{$==3}?{s::"three"}
            ^{$==4}?{s::"four"}
            ^{s::"unknown"}
        }
        endl
    }
}}
```

This construction allows more flexibility than the typical switch statement.

```
react_to_temperature:{ temperature:int ;:{
    print.{
        s::"The temperature is "
        temperature.{
            {$<30}?{s::"freezing!"}
            ^{$<55}?{s::"cold."}
            ^{$<70}?{s::"cool."}
            ^{$<75}?{s::"fine."}
            ^{$<90}?{s::"hot."}
            ^{s::"scorching!"}
        }
        endl
    }
}}
```

## Pointers

A **pointer** is a variable that stores the memory address of a struct. Pointers are declared with the @ symbol, followed by the type of the struct being pointed to:

`pt_ptr:@Point`

The @ symbol is also used to assign the address of a struct to a pointer:

`pt_ptr = @p`

To access the members of the struct being pointed to, you can use the same . operator that you use on the struct itself:

```
pt_ptr.x = 1
pt_ptr.y = 5
```

The same anonymous method construct that can be used on structs can also be used on pointers:

```
pt_ptr.{
    x = 1
    y = 5
}
```

## Method Pointers

A **method pointer** is a variable that stores the memory address of a method (that is, memory address where the method's instructions are.) Method pointers are declared with the type of struct that the pointed-to method should use as its context, followed by . and ; like so:

`method_ptr:Point.;`

To assign a value to a method pointer, you can prefix an anonymous method with @:

`method_ptr = @{print.d::{x+y}}`

To call the method that a method pointer is pointing to, use the method's name in the proper context. Note that type checking has not yet been implemented for this feature, so be careful that the context is the right type!

```
p:Point.{x=1 y=4}
p.{method_ptr}
```

If it is declared inside a struct, a method pointer can also be declared using a bare ; character; when this happens, the method pointer's context is set to the struct it was declared in. Among other things, this can be useful for easily injecting behavior into a function.

```
func_with_cust_behav:{ n:int cust_behav:; ;:{n={n+1} cust_behav}}
func_with_cust_behav.{n=4 cust_behav=@{print.{s::"The value is now " d::n s::"." endl}} ;}
```

## Default Values

A member of a struct can have a **default value**, which will be the value that the member will is set to when the struct is first instantiated. This can be assigned simply by using the insertion operator inside the definition of a struct:

```
Point:{
    x:int=1
    y:int
}
```

If the struct has a default method, this construct can act the way default function arguments work in other languages:

```
print_sum:{
    a:int=1
    b:int
    ;:{
        print.d::{a+b}
    }
}
```

Now, if this method is called, but only b is set, a will automatically be set to 1.

## Bytes
The **bytes** type indicates a typeless chunk of data, of any size. The size in bytes is indicated by a . followed by an integer constant.

`ten_byte_chunk:bytes.10`

If bytes is used without a size, then it indicates a *pointer* to a bytes type.

`bytes_ptr:bytes`

This can be set using the @ symbol on a previously-defined bytes.

`bytes_ptr = @ten_byte_chunk`

This is a "fat pointer" that stores both the memory address and the size of the bytes. The size can be obtained using the built-in "count" member.

`bytes_size:int = bytes_ptr.count`

String literals can also be passed into bytes:

`str:bytes = "7 bytes."`

Note that a bytes or bytes pointer has no built-in way to access individual bytes. Currently, the best way to do this is with the **String** structure defined in the utilities library.

`str:String = "7 bytes."`

## Inheritance
**Single inheritance** is supported through use of a : character at the very beginning of a struct definition, followed by the name of another struct type. This causes the defined struct to inherit all of the members of that struct type, known as the parent.

```
Point3d:{
    :Point
    z:int
}
point3d:Point3d.{x=0 y=1 z=5}
```

The struct will also inherit the parent's type in addition to receiving its own type. This allows you to pass the struct as a pointer to a pointer of the parent's type.

```
pt_pointer:@Point
pt_pointer = @point3d
```

Because functions are structs, functions can also be inherited. This can be used for argument currying, by setting some of the arguments to default values.

```
print_plus_1:{:print_sum b=1}
print_plus_1::4
```

Currently, when you inherit anything, the default values of the parent are *not* inherited. So you have to rewrite all of the default values if you want to use them.

## Nested Structs
Structs can be defined inside of other structs. Object orientation can be attained by defining default methods for inner structs, thus letting them serve as methods for outer struct objects.

```
Greeter:{
    name:String
    greet:{;:{
        print.{s::"Hello, " s::name s::"!" endl}
    }}
}

greeter:Greeter

greeter.name = "Fred"
greeter.greet
```

Note that, like all other structs, these object structs can be instantiated anonymously. This allows you to instantiate an object, use it, and then dispose of it, without ever having to name it.

```
Greeter.{
    name = "Fred"
    greet
}
```

In the context of a substruct, $.$ is a pointer to the superstruct. You can use this to change the superstruct, thus allowing you to use the substruct in a purely functional way.

```
greeter:Greeter.{name = "Fred"}
Greeter.greet.{$.$=@greeter ;}
```

Additional layers of nesting beyond just two are also allowed. The definition for an enumerated type in the utilities library uses three layers of nesting.

```
Enum:{
    val:int
    op~{
        op_val:int
        is:{
            ;:{val==op_val}
        }
        set:{
            ;:{val= op_val}
        }
    }
}
```

To make a new enumerated type, define a struct that inherits from *Enum*, then define options inside that inherit from *op*.

```
Color:{
    :Enum
    RED:{:op op_val=0}
    GREEN:{:op op_val=1}
    ORANGE:{:op op_val=2}
    YELLOW:{:op op_val=3}
    BLUE:{:op op_val=4}
}
```

Note that in the current implementation you have to set the value of each option manually; otherwise it will be undefined.

Now with this new type defined, you can apply *set* and *is* to set and check the value of an instance of the type.

```
myColor:Color
myColor.BLUE.set
myColor.BLUE.is ? {print.line::"Blue!"}
myColor.GREEN.is ? {print.line::"Green!"}
```

When you use multiple uninstantiated structs in a chain like this, all of them are instantiated anonymously. So, in *myColor.BLUE.set*, *BLUE* and *set* are both instantiated anonymously, and the default method of *set* is called.

Note that when you use such a chain with the define operator, the *last* struct in the chain is what receives the name. This means that you cannot define a struct and then chain directly off of it to initialize it.

`myColor:Color.BLUE.set`

If you do this, the name *myColor* will actually be assigned to an instance of *set*, not *Color*. If you want to name a *Color* and then set it to *BLUE* in the same statement, do this:

`myColor:Color.{BLUE.set}`

## Metamethods
Metamethods are methods that are executed during *compilation* rather than *runtime*. They are defined with ` characters. Like regular methods, metamethods are invoked simply by using their name. Unlike regular methods, though, defining and calling metamethods does not create a new scope. Instead, metamethods simply add their code directly to the scope in which they are called.

```
inserted_stuff:`s::"Hello, World!"`
print.{s::"The inserted code prints out the string: " inserted_stuff endl}
```

Currently, metamethods can take a single argument as input, using the insertion operator. They can also return a single output. The input and output are accessed through the _io keyword, which behaves like a struct. The input is stored as _io.0. Additional units can be added to _io inside the metamethod, with the final unit added to _io used as the output. One important use for this is generic programming; it allows the ability to create something similar to C++ templates. Here is the definition for the "Boxed" template from the utilities library:

```
Boxed:`
    _io.return:{
        el:@_io.0
    }
`
```

This creates a struct with a single member, which is a pointer to whatever struct type was passed in.

```
p:Point
boxedPoint:Boxed::Point
boxedPoint = @p
boxedPoint.el.x = 1
boxedPoint.el.y = 5
```

## Arrays
Currently, there are two generic array types defined in the utilities library; **List** and **MasterList**.

List is an array of pointers to elements that were allocated somewhere else. Elements can be added with the *add* method.

```
pList:List::Point
p:Point
p.{x=1 y=5}
pList.add::@p
```

MasterList, by contrast, *owns* the data of its elements. It does not have an add method, instead it has an *emplace* method, which both creates a new element and adds it to the array, and takes as an argument a method pointer which allows you to set the data of the element.

```
pList:MasterList::Point
pList.emplace::@{x=1 y=5}
```

Both of these lists are heap-allocated, however, neither of them has any automatic garbage collection. They both have a **destroy** method which deallocates their memory and resets their count and capacity to zero.

There are also two additional structures defined; **BufferList** and **BufferMasterList**. These behave the same as the ones above, but they have a fixed capacity; the **setBuffer** method is used to set the **bytes** for the list to use as memory.

## Polymorphism
Polymorphism can be attained using the *virtual* metamethod in the utilities library, defined as:

```
virtual:`
        _io_data:_io.0.;
        _io.0.;:{_io_data}
        
        _io.return:_io_data
`
```

To use this, declare the outer struct of a function in a class, leaving out the default method, and then declare a method pointer as an instance of *virtual* with the aforementioned function as input.

```
Shape:{
    area:{}
    areaFn:virtual::area
}
```

Now, any derived classes can populate the method pointer with an anonymous method.

```
Rectangle:{
    :Shape
    height:int
    length:int
    areaFn=@{height*length}
}

Triangle:{
    :Shape
    height:int
    length:int
    areaFn=@{height*length/2}
}

Circle:{
    :Shape
    radius:int
    areaFn=@{radius*radius*3}
}
```

## Interfaces
An *interface* is simply a *nested* struct that inherits from another struct with virtual functions.

```
SwitchNF:{
    turnOn:{;:{}}
    turnOnFn:virtual::turnOn
    turnOff:{;:{}}
    turnOffFn:virtual::turnOff
}

Light:{
    switch:{
        :SwitchNF
        turnOnFn=@{print.line::"The light is on."}
        turnOffFn=@{print.line::"The light is off."}
    }
}

Fan:{
    switch:{
        :SwitchNF
        turnOnFn=@{print.line::"The fan is on."}
        turnOffFn=@{print.line::"The fan is off."}
    }
}

l:Light
l.switch.turnOn
l.switch.turnOff

f:Fan
f.switch.turnOn
f.switch.turnOff
```

There is a special type of interface called a *single-function interface*, which you can create by inheriting from the utility *SingleFnNF*.

```
SingleFnNF:{
    fn:;
    ;:{fn}
}
```

As the name implies, this creates an interface with only one function, or to be more precise, an interface that *is* a function. To implement it, inherit again from the new interface you created, and override the function by assigning to *fn*.

We have, in fact, already encountered one of these: *WriteNF*. The utilities *print* and *String.write* inherit from this interface. *WriteNF* contains the built-in subfunctions *s*, *d*, *line* and *endl*. These are not virtual and instead call the default method of *WriteNF*, which calls *nf*; *nf* is the only thing that changes between implementations. This provides a convenient way for functions to *write out* strings without caring how the strings will be handled. Let's go back to that *react_to_temperature* function.

```
react_to_temperature:{ temperature:int ;:{
    print.{
        s::"The temperature is "
        temperature.{
            {$<30}?{s::"freezing!"}
            ^{$<55}?{s::"cold."}
            ^{$<70}?{s::"cool."}
            ^{$<75}?{s::"fine."}
            ^{$<90}?{s::"hot."}
            ^{s::"scorching!"}
        }
        endl
    }
}}
```

What if we want to write the result to a buffer rather than the console? We can generalize this function by passing in a pointer to *WriteNF* as another parameter.

```
react_to_temperature:{ temperature:int wrput:@WriteNF ;:{
    wrput.{
        s::"The temperature is "
        temperature.{
            {$<30}?{s::"freezing!"}
            ^{$<55}?{s::"cold."}
            ^{$<70}?{s::"cool."}
            ^{$<75}?{s::"fine."}
            ^{$<90}?{s::"hot."}
            ^{s::"scorching!"}
        }
        endl
    }
}}
```

Now we can choose to write to either a buffer or the console.

```
temp:int
temp = 71
print.{react_to_temperature.{temperature=temp wrput=@$.2 ;}}
buff:bytes.100
str:BufferString.{
    setBuffer::@buff
    write.{
        react_to_temperature.{temperature=temp wrput=@$.2 ;}
    }
}
```

