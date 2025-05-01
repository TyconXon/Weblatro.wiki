1. Create your own joker card image, and put it into the jokers folder. (remember, 71*95) (or you can use one of the ones already available)
2. The image must be prefixed with "joker_", you can have anything after that though.
3. Take a look at "Rulebook.js"'s `Jokers` object
4. Add your own entry by copying another joker and renaming the object's entry name.
5. Edit the properties to your liking
6. Change the id property to whatever you put at the end of the image's filename
7. Edit the functions to how you want the joker to work. 

I recommend taking a look at the other jokers to get a feel on how they usually work.
Here is a breakdown of the arguments:
* `givenInformation.handType.hand` = The plaintext name of the hand played. 
* `givenInformation.handType.scoringCards` = An array of the cards that are relevant to the hand played.
* `givenInformation.gameObject` = the game object found in "balatro.js" is passed here
* `givenInformation.deck` = All cards in the game that have been created. Tip: you can see this by clicking on the numbers by the controls in-game!
* `givenInformation.stationaryHand` = The cards held in hand that are NOT being played.
* `givenInformation.currentMultiplier` = The current multiplier when the joker is executed
* `givenInformation.currentChips` = the current chips when the joker is executed

When you return in a joker's function, you should be returning a _modified_ version of the givenInformation object. **Remember, this is a SETTING procedure, so all givenInformation properties will be set to whatever properties you define in the hooks.**

Breakdown of hooks: the "hooks" array should contain objects which contain an "in" string property and an "out" array property.
The "in" string should be the name of your joker's function. This string is checked for to see if the joker should be executed on certain specific steps of the game.

The "in" hooks check for:
* onIndependent - Executed after cards are scored
* onScored - Executed for each card while scoring. givenInformation will have the `card` property - supplying the card that's executing the joker.
* onPlayed - Executed first, before scoring.
* onAssignRetriggers - Executed when cards are being assigned retriggers. Takes in 2 arguments: upperCards and "ts". "ts" is essentially "this", used for getting the joker's html element. See `sockAndBuskinJoker` for an example.


The "out" array is filled with strings that define which properties are going to be modified and returned. This is checked when the game is finding jokers that modify chips or mult, mostly. The strings can be any of the properties that givenInformation contains, but it's currently only checked for "currentMultiplier" and "currentChips", I believe.

Take a look at cards.js for information on how the card objects work. Here's my summary:
Cards are objects, and when called without context will just return it's suit+rank like "H10".
Important properties:
* card.rank
* card.suit
* card.enhancement
* card.el[1] (  returns the DOM element of the card :)   )

And if you want, you can just make a special type joker that doesn't have any functions, like Splash and Four Fingers. These are checked for directly in the code, and you can make your own too, but be warned that since these jokers are dependent on modifying the "Balatro.js" file, it won't be easily transferable to later updates as that requires merging the code. These are easy to make, just check the player's jokers specifically for a joker in relevant functions and act upon it.
See the function "detectPokerHand"'s "flushStraightMinimum" variable in "Balatro.js" for an example.

Jokers are automatically registered by the shop and everything, so after you add the joker's object into the list of jokers in the rulebook, it'll immediately be in effect.

Take a look at the cheats page for helpful commands for debugging!