Wrap this around your code to make a command you can easily call from wherever the moment your program loads in this wrapper.
Example: If I want to make a command called "dofvariable" where, whenever I call it, it sets my variable "F" to "10", I'd write this:
sumc "dofvariable" {
set "F" = "10"
}
See also: [My command](https://github.com/MissingPro/xtools/wiki/My-command)