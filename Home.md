# Overview

A cooperative hacking game, in the style of "Keep Talking and Nobody Explodes". One person is sitting at the terminal attempting to gain access, but without enough information to do so. Another person (or group of people) has a manual with the rest of the information required to gain access (such as passwords, commands to run etc).

The main interface to the terminal is text-based. Commands are entered in order to start the various hacking tasks which must be completed to gain access. These tasks may be text-based (e.g. enter the correct password), or graphical (e.g. click on the right picture).

Tasks may be dependent on other tasks being completed first - attempting to start a task will tell the user if other tasks must be completed first. Expect that to complete each level, the "login" command needs to be run, but this may tell the player they need to complete other tasks first.

An example task might be guessing a password: the player with the manual has access to a list of passwords. The players guess passwords, and are told how many characters are correct, the player with the manual must work out which password is the right one.

Once the player starts hacking (i.e. enters a command on the terminal), they have a limited amount of time to gain access before they are 'locked out' and lose.

# Miscellaneous ideas
* Interruptions - eg the screen goes off/flickers. 
* Timer tasks - eg the player has to enter a particular command, click on a button etc every 30s to avoid being locked out.
* Lives: the player can make a number of mistakes before

# Task ideas
TBD

# Design
- GameStates: A gamestate manager manages what state the game is in (e.g. in the main menu, selecting a level, playing a level etc). Each state has its own gamestate class, implementing the behaviour for that gamestate and responsible for rendering it. Gamestates are maintained in a stack, and can be pushed and popped to switch between them.