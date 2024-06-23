Welcome to the Introduction-to-Java-Script wiki!

## Data Types in JavaScript
### Primitive types 
include Undefined, Null, Boolean, Number, String, and Symbol. When you assign a variable with a primitive data type to another variable, JavaScript stores the value directly and any changes to one variable do not affect the other.
> let firstPrimitive = 10;
> let secondPrimitive = firstPrimitive;

> firstPrimitive = 20;

> console.log(firstPrimitive); // 20

> console.log(secondPrimitive); // 10

### Reference types
include Object, Array, and Function. When you assign a variable with a reference data type to another variable, JavaScript stores not the value itself, but a reference to that value. Any changes made through this reference will affect the original value because they both refer to the same place in memory.
> //Modifying Object Through a Different Reference

> const person1 = { name: "Alice", age: 20 };

> const person2 = person1;

> //modify age

> person2.age = 30;

> person1.name = "Marta";

> console.log("person2", person2); // person2 {name: "Marta", age:30}

> console.log("person1", person1); // person1 {name: "Marta", age:30}

## Array of objects in JavaScript

An array of objects in JavasScript is a collection of elements that individually hold a number of properties and values. For example, lets define students with id, name and grade 

> students = [{id:1, name: "student1", grade: 80}, {id:2, name: "student2", grade: 90}, {id:3, name: "student3", grade: 70}]

Approaches used to modify or access array elements are

### Add student using push(): 

> students.push({id, name, grade})

### Accessing using Bracket notation

> students[0]

### forEach

modern readable alternative to "for" loop. It iterates through an array and executes a provided function. It runs a callback function for each array item. The callback function takes a current value, index and entire array element as parameter.

> students.forEach(function callback(currentValue, index, students){

> // code logic here ...

> })

### map()

### filter()

### splice()

### Object.assign()

### find()

### some()

### every()