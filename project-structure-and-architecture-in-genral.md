
I will try to explain how I designed all the project prices to work together.

from a top view in general, I wanted a console menu system to handle all the input and output.
the menu manager holds all the menus, runs the current menu and responsible for changing the current menu.

a single menu does two things, show menu items, and handle user input (get user input and respond to it).
a menu shod be only the view without any logic done, but you can add methods that use other class methods todo "things".

for logic or non-view related operation there's the game manager with its static attributes and methods that can be used all over the game program.

might not sound flexible but it is (i know, I wrote the thing).

there are also helper classes to help with things like reading files or casting datatypes.
IndexableMap is a custom and very flexible collection that can act like a map but also has features of other collections. mainly used to hold date.

the database is basically IndexableMaps holding data, the data itself is a string separated by a comma when it's processed split is used to
turn it to an array. I might change this in the future.

the window that holds the console is a big swing based console window class I found online(free to use and distribute).

### file structure:

folders/packges

*db: holds all database related objects/class

*game_objects: holds all game logic related class, like the game manager, player, event manager, market etc.

also holds "modal" class like item so we can manipulate data easily.

*helpers: holds all the helper class that are not related to view or game logic, it contains useful class that help development.

*main: holds ymain.java, that holds the main method of the project.

*screens: holds all the "game screens" (like start screen and main game screen) which are basically class extending the console menu class.