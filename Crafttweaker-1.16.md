# Getting started
Obviously, first set up your zenscript text. 
The main classes you need to import are:

`mods.talktome.CTDialogueTrainBuilder;` - builds dialogue

`mods.talktome.Dialogue;` - plays dialogue and other stuff

Dialogue is created via 'trains.' A train is a set of dialogues that play in order.
Let's create a train:

`new CTDialogueTrainBuilder().save("", "");`

Those two last parameters are critical! They are what defines a train. They are written in the format of a resourcelocation ("modid:text"). The first parameter is a train ID, and the second one is a Storyline Identifier.

Here's a visual example of what they are:

![](https://i.imgur.com/mfdREHg.png)

In short: train ids are individual, storyline identifiers are the whole. 

Train IDs differentiate trains from each other, and allow them to be linked up, while storyline identifiers are used for distinguishing sets when played (mostly used for allowing different mobs to say different things, or the same mob with different topics)

## Alright, I get you, but get to the point. How do I make dialogue?

Here's your code right now:

`new CTDialogueTrainBuilder().save("modid:root", "modid:mymob");`

Now put `.addDialogue(string)` between em

`new CTDialogueTrainBuilder().addDialogue(string).save("modid:root", "modid:mymob");` - the parameters are self-explanatory. You can a second param, a float, if you want to manually set a talk speed. **Note that the string must be a resourcelocation, as it will turn into a translation textcomponent. You will need to use Open Loader or something to edit the langfile. Perhaps in the future the mod will generate a text file or something in the scripts folder for ease of access.**

You link text by just dropping another. `.addDialogue().addDialogue().addDialogue()`

**Okay! This is your code right now:**

`new CTDialogueTrainBuilder().addDialogue("modid:wassup").addDialogue("modid:howudoin").save("modid:root", "modid:mymob");`

If you were to play this, "modid:wassup" would show up, then "modid:howyoudoin" would show up, and then it would end.

### But how i do progression?

Progression is basically playing one train, then it ends, then you right click your entity again, and it plays another train, then ends.

But not everything is as simple as that! There's a whole bunch of features you can implement.

