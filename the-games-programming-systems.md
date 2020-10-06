![api do you speak it](https://memegenerator.net/img/instances/65615050.jpg)

the big idea is: make everything easy to use, accessible using one or two methods to manipulate the feature you want.

let's say you want to add a structure (just a hypothetical example), you add it to the structure database, and if it has a special event add it at the method "stractures_spacial_events" at stracture_manger.java in-game objects package.

now you can add 10 of these with their own stats and events, by just adding to the database and a method in some class. no need to reinvent the wheel or think about what to do where etc.

lets start  

## item system:

add an item:

go to db packge, then open item db, inside the method gen_items() after all the item add:

db.put("item name","item name",5,0,2,1,30");

the first string is the handle that will be used to call the item using db.get("item name").

the second string is the data separated by a comma here is the data table columns:
//name,amount,paid,cost,min_price,max_price

so in "item name" the 5 is the amount then 0 is how much was paid for the item of this type,2 is the current cost , 1,30 is the price range from 1-30.

all items will be added to the market items attribute, items data is stored on the item class that acts as a modal for the data (item.java is inside game_object package).

the items owned by the player are stored on the player class on items ArrayList (its an arraylist in market too).

player class has a few methods to manipulate its items. buy,sell,get_item(by name), and items_list(returns a string list of players items).

let's say we want to make an event that requires the player to have 3 engines for some reason.

to get the engine item handle (from player) we will write:

```
item e = game_manger.p.get_item("engine");

```
this can be done from any object in the game.

if the player never got an engine e will be null check it like that:

```
if(e==null){/*do somthing*/}

```
now lets check if he has 3 of these (if e is not null):

```

if(e.amount>3){/*do somthing*/}

```

need to remove 3 engines?
```

e.amount-=3;

```

## market system

obviously, it heavily uses and relies on the item system.

what it does is handle buying selling and displaying items.

its methods are mainly on market.java and player.java in game game_objects packge.

in market, we have methods that deal with the market's supply and demand (`supply_and_demend_gen `method),`display_all `markets items method, and a method that just gets the items price by items position in the items arraylist `get_item_price`.

`pupulate_items `fills the items array list inside market.

player also has an ArrayList of items why? simple the player has items he owns and thers the items available for trade in market, both are different things.

the markets `supply_and_demend_gen `changes the prices and amount of items in the market, for now it does this randomly for each item in the items ArrayList in the market.

the players item prices change to the market items using markets `update_player_item_price `method its called when the player wants to sell items in `market_screen` under the method `do_sell` like tis:

`game_manger.m.update_player_item_price(game_manger.p);`






