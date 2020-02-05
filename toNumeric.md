# toNumeric

This method filters the input to a ISBN code, filtering it's numbers and verifying if the check digit is an x.

> Obs: This method doesn't have a compromise that the ISBN code is a valid one. For this we have methods to verify a valid ISBN code. It just filter it to an easy-to-handle form.

Example:

 `ISBN.toNumeric("12ab34-56/78 9x")`

Will get the output:

`123456789x`