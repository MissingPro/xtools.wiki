Put this after the } of an If then wrapper to execute your code ONLY IF one set of conditions are met. If they are NOT met, another set of instructions will run. You can put as many Else wrapper extensions as you want.
Example: If my variables are called "D" and "E" and I wanted to set "D" to whatever A+C is ONLY IF Y=5, I'd write this. Then, if Y DOESN'T equal 5, I want "E" to be whatever Y+Z is. Thus, I'd finish by writing this:
if <"Y"="5"> then {
set var "D" = A+C
} else <"X"="Test"> {
set var "E" = Y+Z
}
See also: [If then (wrapper)](https://github.com/MissingPro/xtools/wiki/If-then-(wrapper)), [Set (command)](https://github.com/MissingPro/xtools/wiki/Set-(command))