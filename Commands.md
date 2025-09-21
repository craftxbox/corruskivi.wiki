Commands are lines that start with three levels of indentation which define special actions in the dialogue

### WAIT::
Waits for an amount of milliseconds before letting the dialogue continue 

### AUTOADVANCE::
Will make the dialogue automatically advance to the next line without waiting for the reader to click 

### CLASS::
Adds an HTML class to the dialogue line, which can be used for styling if you're making a mod. 

### SHOWONCE::
Makes the dialogue line or response only show once. once the reader has seen it, it won't show up again 

### FAKEEND:: 
[(spoken more in-depth about here)](https://github.com/craftxbox/corruskivi/wiki/Basic-Corru-dialogue-syntax#fakeend)

Only works on responses, it makes the response button look like an end button. it takes a string of text after it, which is what shows underneath the primary text 

### HIDEREAD::
Only works in responses, it will hide if the response has been used before. It'll show up with a yellow underline like 'dynamic' responses 

### SHOWIF::
Shows specific dialogue if condition is met.

### NESTIF::
Like SHOWIF::, but nests multiple of those inside eachother

### RESPOBJ::
Pairs with a @respobj annotation, used for recurring or repeating responses that the reader can come back to


***

***



# Safety-disabled commands
The rest of these commands are normally blocked for safety concerns, you can use them if you `Enable EXEC:: based dialogue commands` in the advanced menu 

### EXEC::
Runs whatever javascript code you put after it 

### THEN::
Like EXEC::, but runs after a WAIT:: instead of immediately 

### END::
Like EXEC::, but runs when the dialogue ends. 

### SKIP::
Shows a button to allow skipping some or all of the dialogue, and runs like EXEC:: when pressed.

### SKIPNOTICE::
Changes the text of the skip button, so you can make it say something else.

### SKIPTIME::
Changes how long the 'skipping dialogue' screen gets shown for, in milliseconds.

### UNREADCHECK::
Runs javascript to see if a response shows as unread or not