the user opens the program, he sees a menu, he writes a menus items number and press enter the menu changes or new text is shown,
all that is the menu system.

the game logic goes through the game manager and the "game objects" class that are connected to the game manager

## game manger

starts the game, pass turns , saves the game.

it holds the player, market. calls the event manager etc etc.

every menu and game object can access the game manager as it's in global scope (java calls it "static").

you may argue its bad design or whatever, but it works and it helps separate concerns and very ordered. 

turn count is held in the game manager too.

it's the mediator that pass data between objects as it holds the player object.

it also allowes menues to acsess player methods.