# Definitions
Definitions allow you to create underlined text in dialogues, giving extra information on hover just like the "INHERITED CONTEXT" blocks in the base game

Definitions are structured as so: `word:NOTE::'definition'`

every subsequent definition must be inserted on a new line

<img width="500" alt="image" src="https://github.com/user-attachments/assets/93052e76-49f1-428b-9f36-2bcf18ac71bb" />

***

# Howls and Custom Howls

Howls are sound effects that play when called using the EXEC::play("howlname").

A list of all the howls can be found [here](https://github.com/craftxbox/corruskivi/wiki/Misc#howl-list)

Custom howls are called a little differently: EXEC::howlname.play()

Example of a custom howl:
```
connectStrike = new Howl({
    src: ["https://corru.observer/audio/connect_strike.ogg"],
    rate: 1,
    volume: 1,
    loop: false,
});
```

***
 
# Custom Actors

Custom actors allow you to create new characters that can be used in dialogues. They can be used in the same way as the base game actors, but with custom names and images. You can also override existing actors. Input must be a JSON object.

Example of an actor:
```
"calli":{
        "name":"calli",
        "image":"https://corru.observer/img/sprites/randobesk/signatures/rainbowcutieo3o/bonusgenericeyes8.png",
        "voice": () => {calli.rate(1);calli.play()}
}
```

Note that the actor's howl must be defined on **custom howls**. if you wish for the actor to have no set howl, just set "voice":false

Refer to the [actors](https://github.com/craftxbox/corruskivi/wiki/Basic-Corru-dialogue-syntax#actors) page for more information on the available arguments