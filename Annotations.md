Special comment inserted on 0 indentations, and start with an `@`.
They work as code comments, but certain identifiers change how dialogue proceeds.

### @name
Determines the name of the specified chain

### @background
Sets background for chain

### @foreground
Sets foreground (overlaid on top of background) for chain

### @testpath
On dialogues with multiple choices, you can use @testpath to automatically select a specific dialogue choice.
Takes two arguments: the index of the choice (starting at 0) and what choice to take (starting at 0, left to right)

### @respobj
Determines a special chain that contains a questions/answers-type dialogue stream, which you want the reader to refer back to after a set dialogue.
Used in tandem with the command ::RESPOBJ