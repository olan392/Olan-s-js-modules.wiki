# Everything you need to know
1. Type lets you make custom datatype
2. Theres built ins like `Type.String`
# Make our first Type
To make a datatype import it first
Lets make our first datatype
```JavaScript
let newType = new Type(name, validator)
```
Heres an example
```JavaScript
let oneOnly = new Type("one", value => value == 1
```
Lets use it
```JavaScript
let myOne = oneOnly.create(1)
```
Lets alert it
```JavaScript
alert(myOne)
```
# checking/asserting
To check use
```JavaScript
alert(oneOnly.check(myOne))
```
To assert use
```JavaScript
if (oneOnly.assert(myOne)) {
  alert("yes!")
}
```
# more soon tutorial not done yet