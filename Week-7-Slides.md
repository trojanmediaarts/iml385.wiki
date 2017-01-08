<!-- $theme: gaia -->

<!-- page_number: true -->
<!-- *page_number: false -->
<!-- *template: invert -->

IML 300 Reading and Writing the Web
====
## Programming Logic 
### Meeting 7:    10.06.16

---

## Agenda
1. Lecture  
  * Logic  
  * Review flow charts  
  * Looping  

2. Workshop
     * Our first javascript 😈 

---

## Programming and Logic

In order to turn the computer from being a very fast and sharp pencil into a machine that can "think" we have to learn to teach the computer how to think.  

Thinking in programming is akin to learning logic.  So, our challenge is to learn the logic of what we want to accomplish and then impart this logic to the computer.

---

## Basics of Logic

**predicates** are statements that can be evaluated as true or false. 

---

## Basics of Logic

**logical (boolean) operators** are actions that we can perform on predicates. 

---

## Basics of Logic
Just like you can '+' add to numbers and get another number you can combine logical statements.  e.g:

**is it hot outside?**
**is it autumn?**  
**is it hot outside AND is it autumn?**  

---

## Basics of Logic
### logical operators
1. not 
2. and
3. or  

we can use truth tables to figure out how these operators work

---

## Truth Tables
#### Not

| statement (A) | result: not (A) | 
| :-: | :-: | :-:
| T | F 
| F | T 

---
## Truth Tables
#### AND

| statement (A) | statement (B) | A and B  | 
| :-: | :-: | :-:
| T | T | T
| T | F | F
| F | T | F
| F | F | F

---
## Truth Tables
#### OR

| statement (A) | statement (B) | A or B  | 
| :-: | :-: | :-:
| T | T | T
| T | F | T
| F | T | T
| F | F | F

---
## Truth Tables
#### A and NOT B

| statement (A) | statement (B) | A and NOT B  | 
| :-: | :-: | :-:
| T | T | ?
| T | F | ?
| F | T | ?
| F | F | ?

---

## Truth Tables
#### A or  B and not C

|  (A) |  (B) |  (C) |A or B and NOT C  | 
| :-: | :-: | :-: | :-:
| T | T | T | ?
| T | T | F | ?
| T | F | T | ?
| T | F | F | ?
| F | T | T | ?
| F | T | F | ?
| F | F | T | ?
| F | F | F | ?


---

## Boolean Comparisons

```javascript
//Greater than
4 > 2 //true
//Less than
4 < 3 // false
//Greater than or equal to
4 >= 4; //true
//Less than or equal to
4 <= 3; // false
// Is equal BE CAREFUL TO USE == !!!
4 == 4; // true
// Not equal
4 != 6; // true

```


---


<!-- *template:invert -->

## Logic in Flow Diagrams

---

#  ```if else```


---

## Flow Diagram Patterns
#### ```if --> else```

![70% center](images/if_conditional.png)

---

#### ```if --> else```

![70% center](images/if_else_code.png)

---

#### ```if,  else```
![60% center](images/if_conditional.png)
``` Javascript
if( /* a boolean statement or expression */ ){ 
// some code if the boolean is true  
} else {
  // some code if the boolean is false
}
```

---


#  ```if elseif else```

---

## Flow Diagram Patterns
#### ```if --> else if --> else```

![70% center](images/if_elseif.png)

---

#### ```if --> else if --> else```

![70% center](images/if_elseif_code.png)

---
#### ```if --> else if --> else```

```javascript
if( /* a boolean statement or expression */ ){
  // some code if the boolean is true 
} else if(/* a boolean statement or expression */) {
  // some code if this boolean is true 
} else if (.... {
} else {
  // execute if none of the other conditions are met
}

```
---

#  ```while```

---

## Flow Diagram Patterns
#### ```while```

![70% center](images/while.png)

---

#### ```while```

![70% center](images/while_code.png)


---

#### ```while```
![60% center](images/while.png)
``` Javascript
while( /* a boolean statement or expression */ ) { 
// some code if the boolean is true  
} 

//pick up here when the boolean is false
```

---

#  ```for```

---
## Flow Diagram Patterns
#### ```for```

![70% center](images/for.png)

---

#### ```for```

![70% center](images/for_code.png)

---


#### ```for```
![60% center](images/while.png)
``` Javascript
for( var counter; counter <=> limit; counter change){ 
// code to execute while counter is within limits
// javascript will take care of changing the counter
} 
//pick up here when the counter is done
```

---

#  ```do while```

---


## Flow Diagram Patterns
#### ```do --> while```

![70% center](images/do-while.png)

---
#### ```do --> while```

![70% center](images/do-while_code.png)

---

#### ```do --> while```
![60% center](images/do-while.png)
``` Javascript
do {
	// run this once and then check boolean  
	// keep running if boolean is true
 } while( /* a boolean statement or expression */ ) 
//pick up here when the boolean is false
```

---


## Data Types

---

## Data Types

* Boolean
* Null  *(var does not exist)*
* Undefined *(var exists but does not have a value)*
* Number
* String
* Symbol ( new )
* Object

