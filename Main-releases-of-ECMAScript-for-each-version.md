### ECMAScript2009, also called **ES5**, main features:
* the first major revison of Javascript
* "use strict" - literal expression, only work with browser that support it. In strict mode, **not allowed to**:
  * assignment to a non-declared, non-writable, get-only variable 
  * delete variable or function
  * eval, with and octal numbers
  * declare variable with reserve keyword is not allowed

### * String property and methods
  * length
  * index() can accept a second parameter of start. search() can pass in a expression
  * slice(start, end) return new string [+start, +end), or [+start, -end], or (-start, -end] or (-start, +end). If start is after end, then return empty string.
  * substring() do the same thing as slice but can't accept negative parameters, substr() is also same as slice but the second parameter is length - (start, length)# 
  * replace(string or expression, new_string), the first parameter is case sensitive, with /string/i (without quote) to make it non-case sensitive. return a new string, exist spring hasn't been changed.
  * toLowerCase(), toUpperCase(), concat(), padStart(), padEnd()
  * **trim()** remove whitespace from both side of string
  * charAt(), charCodeAt() will always return string or an empty string. str[0] is a const value, or undefined.
  * split("") to get an array of all the charactors
  * for all the string methods [Javascript String Methods](https://www.w3schools.com/jsref/jsref_obj_string.asp)

### * Array methods
  * most array method functions take 3 parameters (value, index, array_itself)
  * reduce and reduceRight takes 4 parameters (iniital value, value, index, array_itself)

### * Json methods
  * JSON.parse() parse json ojbect string from server to a javascript object.
  * 