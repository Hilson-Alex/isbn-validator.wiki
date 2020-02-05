This method verifies if an ISBN code is a valid one. 

It works both to ISBN-13 and ISBN-10 and check the size of the numeric part (So **the input doesn't need to be formatted**) and the check digit with some calculation.

The method returns true if it's a valid ISBN and false if it's not.
> Note that it doesn't check if the ISBN code *exists* (used by a book) but if it is *valid* (the check digit is right).

#### Example:

For:

`ISBN.isValid("1234")`

The output is:

`false`

For:

`ISBN.isValid("978-85 99296_55/4")`

The output is:

`true`