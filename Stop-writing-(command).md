Prevents the user from writing. When this is called, anything the user typed is erased.
Compiler note: The compiler is intended to remove this command if it is not found in an if-then wrapper (else wrapper extensions are allowed).
Example: If I was continuing the scripting of my game in X (in the Write command page) and I didn't want people to write swear words as their name, I'd write this:
if <"G"="f***"> then {
say "Woah woah woah! We don't allow swear words in this fantasy world. Try that again, chap!"
stopwriting
}
See also: [Write (command)](https://github.com/MissingPro/xtools/wiki/Write-(command))