# Welcome to the isbn-validator wiki!

### 1. About

There's only the ISBN class to be used (and no perspective of more coming for now).
This class comes with simple ISBN handle and verification in Java. With it you can:
* [Format the ISBN code, ignoring every non-meaningful character like letters (except 'x'), space and symbols. This let you with only the important part of ISBN.](https://github.com/Wojcikiewicz/isbn-validator/wiki/toNumeric)
* [Verify if an code is a valid ISBN by its check digit.](https://github.com/Wojcikiewicz/isbn-validator/wiki/isValid)
* [Validate (throw an error) if it's not valid.](https://github.com/Wojcikiewicz/isbn-validator/wiki/validate)

It works both with ISBN-10 and ISBN-13

***

### 2. Use

ISBN contains both the code to be edited, studied or analyzed and the Jar to Use as a library in your code.
Every method is static, so you don't need to instantiate an object, just need to call `ISBN.method(parameter)`.