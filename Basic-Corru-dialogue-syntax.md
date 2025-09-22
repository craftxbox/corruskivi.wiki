## Introduction

Dialogue is written with a tree-like structure, each level of indentation used for a specific type of syntax:

* No indentation: [Dialogue start](https://github.com/craftxbox/corruskivi/wiki/Basic-Corru-dialogue-syntax#start), [annotations](https://github.com/craftxbox/corruskivi/wiki/Commands-and-Annotations#annotations) and RESPOBJs

* 1 indentation: [Actors](https://github.com/craftxbox/corruskivi/wiki/Basic-Corru-dialogue-syntax#actors) and [Responses](https://github.com/craftxbox/corruskivi/wiki/Basic-Corru-dialogue-syntax#responses)

* 2 indentations: Dialogue text, what will be shown in the final memoryhole

* 3 indentations: [Commands](https://github.com/craftxbox/corruskivi/wiki/Commands-and-Annotations#commands)

Every dialogue **must begin with the `start` indicator**. There's no set `end` indicator, end dialogue however you like.

An example of a basic formatted dialogue:
<p><img width="300" src="https://github.com/user-attachments/assets/24b07fc0-aca5-4f31-8d9b-6cf89a0b9eaa" /></p>
<img width="300" src="https://github.com/user-attachments/assets/6ad9e0e6-2a0d-4147-9c23-2089783a3e72"/>

***
***

## Start
indicates the start of that specific dialogue chain. Must be added after each `@Name` annotation
<p><img width="300" src="https://github.com/user-attachments/assets/f8b64938-62c3-4f9e-863b-629455b00971" /></p>




## Actors
Entities that can speak in a dialogue. Each actor can have: 
* A `Name`
> What it's reffered to in the right-click readout. Can be omitted.

* An `ID`
> What the actor is referred as in corruskivi

* An`Image`
> Portrait which appears in the actor's text

* A specific `Type`
> Adds CSS class to the actor for styling

* A `Voice`.
> The howl that'll play when the actor speaks

* A `player` tag
> Decides if the actor is on the left (false) or right (true) side of the dialogue.

* A `noProcess` tag
> Removes any hover definitions from the actor's text. Moth and Interloper are the only actors with the `noProcess` tag set to true.

A list of all the actors can be found [here](https://github.com/craftxbox/corruskivi/wiki/Misc#actor-list)

You can also make [custom actors.](https://github.com/craftxbox/corruskivi/wiki/Advanced#custom-actors)

<p><img width="300" src="https://github.com/user-attachments/assets/f7b93208-fc35-46cf-91f8-9217d796693d" /></p>




## Responses
Options that the reader can choose from. Used for branching paths, changing chains and keeping streams organized.

Usage: 

`RESPONSES::(ACTORNAME)`
* at the same indentation level as actors (1 indentation), where (ACTORNAME) is a valid actor whose portrait will be used for the Response box. 

 `(CHOICE)<+>(BRANCH)`
* Add another level of indentation - this one will hold the options the reader can choose from. CHOICE has the text which will appear, DESTINATION points to the desired branch that that response will lead to.

Usage example:
<p>
<img width="400" src="https://github.com/user-attachments/assets/ae6b8555-4c1c-4d66-b422-b14bf35db415"/>
<p/>
<img width="400" src="https://github.com/user-attachments/assets/4d10b139-191b-4848-a382-323519e1d3a2" />
<img width="400" src="https://github.com/user-attachments/assets/d4901092-bc74-4a51-9ada-368cb5e1b196" />

### FAKEEND::
On a new line, after a choice, with a third level of indentation, you can add the FAKEEND:: command to make that choice box look like the game's 'end dialogue' choice box, functionally the same.

Text added after the double colons will show up below the main text
<p>
<img width="400" src="https://github.com/user-attachments/assets/0706a3d9-776f-4eac-bd17-7a0aadc420c1" />
</p>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/ae85642a-6e7d-40a2-9766-0beb3ed3307a" />
