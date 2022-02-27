# Getting started
Obviously, first set up your zenscript text. 
The main classes you need to import are:

`mods.talktome.CTDialogueTrainBuilder;` - builds dialogue

`mods.talktome.Dialogue;` - plays dialogue and other stuff

Dialogue is created via 'trains,' aka a number of texts strung together when played.
Let's create a train:

`new CTDialogueTrainBuilder()
     .save("", "");`