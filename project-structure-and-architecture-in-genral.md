
I will try to explain how I designed all the project pieces to work together.

from a top view in general, I wanted a console menu system to handle all the input and output.
the menu manager(gmenu_manger) holds all the menus(gconsole_menu classes), runs the current menu and responsible for changing the current menu.

a single menu does two things, show menu items, and handle user input (get user input and respond to it).
a menu shod be only the view without any logic done, but you can add methods that use other class methods todo "things".

for logic or non-view related operations, there's the game manager with its static attributes and methods that can be used all over the game program.

might not sound flexible but it is (I know, I wrote the thing).

## program flow from the users prespective:

![java text based game](https://github.com/yoel123/java-text-based-space-station-manger-sim/blob/master/imgs/program%20flow.png?raw=true)

**the user sees the menu and enters input(the number of the menu item usually) if it's unknown show the menu again if it is a valid command do the command and go back to the menu system (either the previous menu or change menu depends on the user input/command).**

## program flow logical view

![java text based game flow](https://github.com/yoel123/java-text-based-space-station-manger-sim/blob/master/imgs/program%20flow2.png?raw=true)

**the same as before showing the current menu, get input, if its inside menu_user_input method of this menu, and do something, usually game logic method called from the game manager object. or it can just be a call to change the current menu (it's part of the menu system) then the menu will be changed and a new menu will be displayed to the user.**

there are also helper classes to help with things like reading files or casting datatypes.
IndexableMap is a custom and very flexible collection that can act like a hashmap but also has features of other collections. mainly used to hold data.

the database is basically IndexableMaps holding data, the data itself is a string separated by a comma when it's processed, split is used to
turn it to an array. I might change this in the future.

the window that holds the console is a big swing based console window class I found online(free to use and distribute).

the big idea is separation of concerns and make stuff easy to handle, easy to edit, easy to add stuff, and easy to fix.

for example: you want to add an item list and there's an error/bug, it's (the problem) location is either in screens on 
the screen you were working with or the game object that generates the list (but in reality, it can be worse maybe its a problem with how we use the database etc from my experience anything can break).

another example: you want to change how the prices change each turn (aka "supply and demand"), you will not find it on the market_screen, its in the market class under game_objects folder/package as its logic and not view.

you want to change the taxes? that's inside the player class (its a mini-feature so I didn't give it its own class and it mainly works with the player class).

### file structure:

folders/packges

***db:** holds all database related objects/class

***game_objects:** holds all game logic related class, like the game manager, player, event manager, market etc.

also holds "modal" class like item so we can manipulate data easily.

***helpers:** holds all the helper class that are not related to view or game logic, it contains useful class that help development.

***main:** holds ymain.java, that holds the main method of the project.

***screens**: holds all the "game screens" (like start screen and main game screen) which are basically class extending the console menu class.