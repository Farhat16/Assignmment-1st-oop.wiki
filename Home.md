## Types of Modifier

  Types of Modifier
 there are two types of modifier 
  

 1 ACCESS Modifier
   

2 Non Access Modifier------

 
###  ACCESS MODIFIER IN JAVA 
 the
    there are 4 types of JAVA ACCESS MODIFIER
 1 = private
 
2=  public

 3= protected 

 4=default

### PRIVATE ACCESS MODIFIER
.

Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.
Private access  modifier is the most restrictive  access level. Class and interfaces cannot be private.
Variables that  are declared private can  be  accessed outside the class if public getter  methods are  present in the  class.
Using the private  modifier is the  main way that  an object encapsulates  itself and hide data  from  the  outside world.


### Public access Modifier  
"visible to the world".

A class, method,  constructor, interface etc  declared  public can be accessed  from  any other class. Therefore  fields, methods, blocks  declared inside a public class can be  accessed from any  class  belonging to the  Java  Universe.
However if  the public  class we are trying  to access  is in a       different  package, then the public  class  still need to be imported.
Because of class inheritance, all public  methods  and variables of a class are inherited  by  its subclasses.


### protected

visible in  package and all sub classes .


........................

## CONSTRUCTOR
  ONE of the most important sub topics would b constructor .
Every class has constructor .IF we do not explicitly write a constructor for a class the java compiler builds a default constructor for the class.

## Getter and setter in java;

 

The basic   "private field with public getter and setter that do nothing but return or set the field"   
pattern is indeed  completely pointless  when it comes to encapsulation,  except that it gives you a  chance to change  it later without changing the API.
Carefully consider what operations you actually need.

The real point of getters and setters is that you should only use  them  where  they are appropriate,  and  that  they can  do  more than just  get  and set fields.
You can have only a getter.
 Then the property is read only. This should actually be the most common case.
You can have only a setter,

 making the property configurable, 
but communicating that nothing else should depend on its value

A getter can compute a value from several fields rather than return one field.
A getter can make a defensive copy
A getter can perform an expensive fetch operation lazily and use a field to cache the value
A setter can do sanity checks and throw
illegal argument exception
A setter can notify listeners of changes to the value
You can have a setter that sets multiple fields together because they belong together conceptually. 
 Otherwise, it's a useful option.
All of these things are implementation 
details that are  hidden behind the simple "getter and setter" interface. 

### local variable 

   variable define inside methods ,constructor or blocks are called local variables. The  variable will b declared and initialize with it  

 
### class variable
 


 variables are declare with in class , outside any methods with the static keyword .
 
 


what is class
????

A class is a group of objects that has common properties. It is a template or blueprint.



or


 Collection of objects is called class. It is a logical entity.


