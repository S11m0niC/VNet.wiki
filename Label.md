Labels are the primary way of navigating around your scripts. They can be used to separate parts of your story, jump to other parts of your script, trigger certain actions when certain requirements are met, make ingame choices matter and so on.

Labels are also used for connecting your scripts - you can jump to labels in other scripts just as you would to a label in the current script.

See the [label](https://github.com/S11m0niC/VNet/wiki/Setup-Commands#label) page and the [jump](https://github.com/S11m0niC/VNet/wiki/Game-Commands#jump) page for more info on using labels.

The following is an example of using labels and choices to create an interactive experience:

    Character "Did you want to ask something?"
    
    label ChoiceLabel
    choice create Choice_1
    choice Choice_1 set text "I say..."
    choice Choice_1 add "Yes, can you explain the last part?" ExplainMoreLabel
    choice Choice_1 add "*nothing*" SayNothingLabel
    
    label ExplainMoreLabel
    Character "Of course. blah blah ..."
    PC "Thank you! Makes sense now!"
    Character "No problem. Now, let's continue."
    jump ContinueLabel
    
    label SayNothingLabel
    PC "No, it was nothing."
    Character "Okay then, let's continue."

    label ContinueLabel
    ...