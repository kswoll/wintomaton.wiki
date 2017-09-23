Sometimes you want to be able to easily type, say, emoji or textmoji given a particular sequence of characters.  For example, suppose you want to easily type the shrug textmoji, `¯\_(ツ)_/¯`.  Myself, I map the keystroke `$shrug` to be replaced with that textmoji so that whenever I type that keystroke it's immediately replaced by a shrug.  To achieve this, add this line to your script:

```
KeySequence.FromString("$shrug").Substitute("¯\\_(ツ)_/¯");
```

In the call to `Substitute` we pass in the replacement string.  You'll notice two backslashes, of course, since it needs to be escaped in a C# string.