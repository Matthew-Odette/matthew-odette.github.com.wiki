## Puzzling Naming

If you do not immediately understand the intention or purpose or a class, function, or variable -- what is the "Aha!" moment when you do (finally) understand the code after studying it? Save future you and others like you some time, translate that "Aha!" moment into a new name.

## Duplicate Code

Are the same statements or code structures being repeated nearby in the codebase, both physically nearby or within N layers of abstraction? You only see this duplicate code in your brain, and when you have to make edits to all the instances of that duplicate code you'll need to find them all again. Give that code a single home to prevent repeating this duplicate code scavenger hunt in the future.

## Long Functions

A long function takes more time to understand and reason about than a shorter function. Better to spend the time understanding an erroneously long function once, then refactor it down to a reasonable size, to prevent spending time in the future studying the function body.

Fowler suggests comments in a function should become code (that is then extracted into a function of it's own) so that the long function becomes a series of calls to helper functions that better describe the intent of our (hopefully) previously monolithic function. Also, conditionals and loops may present opportunities to refactor further.

## Long Parameter List

Each parameter required by a function requires our own separate understanding of that parameter to safely use that function.  Therefore, it is in our best interested to trim parameters to the bare necessities.

## Mutable Data

Data mutations cause all manner of unexpected behavior, especially when the data being acted on is used elsewhere in the program, which is itself a code smell. This is a reason I love functional programming, immutable data as a language or paradigm feature.

## Divergent Change

An example is: if you often go into a class and need to make changes for different reasons (I have to change these functions every time the database changes or change these functions every time the product meta data changes). These two different requirements are different contexts, and so should be extracted into their own modules.

## Shotgun Surgery

The opposite of divergent changes; when you make a change, you need to make small updates in a lot of different classes to avoid breaking the program. It's probably time to rope in the code from these fractional changes to their own class.

