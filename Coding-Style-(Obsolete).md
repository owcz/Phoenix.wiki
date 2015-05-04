#Phoenix Coding Style (Obsolete)

## TODO: Change to athairus's .astylerc settings

Phoenix, for the most part, follows the [Qt Coding Style](http://qt-project.org/wiki/Qt_Coding_Style).

The exeptions are as followed:

###If Statements

"else if" and "else" statements should be on a newline.

```c++
// Right!
if () {

}
else if () {

}
else {

}
```

```c++
// Wrong!

if () {

} else if () {

} else {

}
```

###Switches

In ```switch``` statements, ```case``` and ```default``` statements should be indented 4 spaces from the ```switch``` declaration.

```c++
// Right!

switch(a) {
    case 1:
        break;
    case 2:
        break;
    default
        break;
        
```
```c++
// Wrong!

switch(a) {
case 1:
    break;
case 2:
    break;
default:
    break;
}
```

###Variables

All variables should have underscores in place of spaces and should not be camel cased.

```c++
// Right!
int loop_counter = 0;
```
```c++
// Wrong!
int loopCounter = 0;

```
