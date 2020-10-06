![api do you speak it](https://memegenerator.net/img/instances/65615050.jpg)

the big idea is: make everything easy to use, accessible using one or two methods to manipulate the feature you want.

let's say you want to add a structure (just a hypothetical example), you add it to the structure database, and if it has a special event add it at the method "stractures_spacial_events" at stracture_manger.java in:game objects package.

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

its methods are mainly on `market.java` and` player.java` in game_objects package.

in market, we have methods that deal with the market's supply and demand (`supply_and_demend_gen `method),`display_all `method displays all markets items , and a method that just gets the items price by items position in the items ArrayList `get_item_price`.

`pupulate_items `fills the items array list inside market with all the items inside item db.

the player also has an ArrayList of items why? simple the player has items he owns and thers the items available for trade in market, both are different things.

the markets `supply_and_demend_gen `changes the prices and amount of items in the market, for now it does this randomly for each item in the items ArrayList in the market.

the players item prices change to the market items using markets `update_player_item_price `method its called when the player wants to sell items in `market_screen` under the method `do_sell` like tis:

`game_manger.m.update_player_item_price(game_manger.p);`

player has `buy `and `sell `methods to manipulate his own items, `get_item` method will get an item modal by name from players items, `items_list `method will return a string with all the players items.

`buy `method gets an item and the amount of the item you want to buy, it calculates the price and all the rest inside.

`sell` method is the opposite of buy, it adds credits and reduces an item amount, it gets a price (price per item) after the amount because some events let you sell items at different prices than its attribute price\cost.
it also calculates the tax you owe from the sell and adds it to tax owed, so if you want to sell on "black market" dont use sell.

for both sell and buy return a boolean, if a buy or sell item succeeds it will return true.

example use in smuglers_sell event in `do_event `in `event_manger.java`:
```

				//check if can buy
				if(game_manger.p.buy(goods_to_sell, goods_amount)) 
				{
					cio.println("done deal");
					messge = "done deal";
				}else 
				{
					cio.println("deal failed (you dont have enough credits");
					messge = "deal failed";
				}

```

that's how players buy method is used, can be used like this all over the project. it could have been sell method, with minor changes.

## event system

there are 3 types, for now, events you activate in events screen, immediate events that happen as soon as they appear (you see their results on event screen the same turn they happen, and long term events to handle events that happen after a few turns.

all possible none long term event that can happen are stored on the `event_db` from this pool events are generated.

regular events and immediate events that happen or can be activated are stored on the players events ArrayList attributes.
 
those events are added using `random_events `method of `event_manger` class (random_events also clears all previous none long term events).

`random_events ` runs inside `game_manger` inside `pass_turn` method once the players selects the pass turn option in the games main menu.

inside `game_main` screen `show_events` shows all the activatable events and immediate events that happened this turn. it asks the player to select an event, and then the event runs in `do_event` method of `event_manger`.

inside `do_event` thers all of the activatble events logic like:
```
if(action.equals("smuglers_sell")) 
		{
```
will run if its a smuglers_sell event (there can be a couple of events that have the same action in the database).

each event logic is special as it meant to change the games pace a little.

**immediate events** are run as soon as `random_events` methods pick one.

the logic of immediate events is inside `do_immidiate `method like:
```
                //events that cause you to loss money
		if(action.equals("money_reduce")) 
		{
```
as you can see its the same as `do_event `the difference is that you don't ask for user input, immediate events resolve automatically.

like activatable events, the action logic can be used with multiple events in the database, "money_reduce" action can be a "meteor shower" or "armed robbery"(this event type can be negated by buying insurance we don't want an event that breaks the game).

and it can have any type of logic you can imagine.

**long term events** are a bit different they work with counters,as they are events that happen after a few turns, the counter collection and the current counter list are attributes of player class:

`counters_list` is an ArrayList and attribute of `player.java` it holds the names of all long term events currently waiting to happen.

`counters` is a IndexableMap and attribute of `player.java` it holds the counter count and the max value it will count to (done behind the scenes using methods (inside the player class):

`add_counter` is a method that adds a counter, it gets the name and the duration example: `add_counter("bla bla",3)` this means bla bla will happen in 3 turns.

`add_counter_once` is the same as `add_counter` but it won't add the counter if its already exists in counter ,useful if you want one instance of a certain long-term event.

`remove_counter` does exactly what it says, removes a counter by name lets say we want to remove "bla bla" we will call `remove_counter("bla bla")`.

`reset_counter` resets a counter by name, in case you want the long term event to run from the start again.

each `pass_turn ` the counters will be updated using `long_term_events_update` of the `event_manger `class. once a counter is finished `do_long_term_events` will run (also inside  `event_manger `).

`do_long_term_events` is where the event happens, like immediate and activate events each event has its own unique logic :
```
if(name.equals("worker_union_fine")) 
		{
```
for example inside this if is the logic that will happen once the timer for worker_union_fine ends, the player will get a fine for not paying his employees.

and thats how the event system works, the code itself is not complicated to read once you know what it does.

## tax system

this one is a smaller system

## station personal system





