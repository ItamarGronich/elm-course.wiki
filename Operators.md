## Pipe Operator - `|>`
the pipe operator is a way to chain functions together and pass each return value down the function chain.<br>
first comes the argument to be processed through the chain and then the functions in order as such:

``` Elm
"This is a String Value"
  |> String.toUpper -- the string value gets passed as an argument to the toUpper function
-- the specified number 3 is forced to be first argument and the returned value of the last function gets passed as second argument.
  |> String.repeat 3
  |> String.reverse
```