# Definitions
Definitions allow you to create underlined text in dialogues, giving extra information on hover just like the "INHERITED CONTEXT" blocks in the base game

Definitions are structured as so: `word:NOTE::'definition'`

every subsequent definition must be inserted on a new line

<img width="500" alt="image" src="https://github.com/user-attachments/assets/93052e76-49f1-428b-9f36-2bcf18ac71bb" />

***
 
# Custom Actors

Custom actors allow you to create new characters that can be used in dialogues. They can be used in the same way as the base game actors, but with custom names and images. You can also override existing actors. Input must be a JSON object.

```
"calli":{
        "name":"calli",
        "image":"https://corru.observer/img/sprites/randobesk/signatures/rainbowcutieo3o/bonusgenericeyes8.png",
        "voice": () => {calli.rate(1);calli.play()}
}
```

note: the actor's howl must be defined on **custom howls**. if you wish for the actor to have no set howl, just set "voice":false

***

# Custom Howls


