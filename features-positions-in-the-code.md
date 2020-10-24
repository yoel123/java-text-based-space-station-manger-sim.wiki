![thanos long code](https://www.meme-arsenal.com/memes/2e70d3117a45cdfa766ee654cadce0cd.jpg)

incase you want to explore the code yourself, this is a map of sorts.

no explanation of what it does it just tells you where the code is.

I use it as a brain map (of sorts) when I want to find where something is.


click to expand hidden content.

<details>
  <summary>market system</summary>
  
mostly inside `market.java` in `game_objects`:

-`pupulate_items` method used in `market.java`

-`supply_and_demend_gen` is called inside `game_manger.java` in `game_objects` in `start_game` method and `pass_turn `method

-`display_all`(market items) is used in `market_screen.java` in `screens` inside `do_buy `method.

-`update_player_item_price` is used inside `market_screen.java` in `screens` inside `do_sell`method.

-`get_item` is used inside `update_player_item_price` and inside `market_screen.java` in `screens` inside `do_sell`method.

there are also a few market methods inside player.java  in `game_objects` (for the player items manipulation):

-`buy` (item)  is used inside `market_screen.java` in `screens` inside `do_buy`method.

also used inside `do_event` in `event_manger` in `game_objects` in smuglers_sell event.

-`sell` (item) is used inside `market_screen.java` in `screens` inside `do_sell`method.

-`get_item` this get item (player class method to get a player item is used inside (player.java) `buy` twice, inside `sell`,

and `do_maintenance`.

-`items_list`  is used inside `market_screen.java` in `screens` inside `do_sell`method.

-`can_buy` not used

</details>

<details>
  <summary>tax system</summary>

most of the methods are in `player.java`:

-`add_taxes` used inside `sell `method in `player.java`

-`update_taxes` used in `game_manger.java` in `pass_turn method`

-`pay_taxes` used in `mangment_screen.java` inside a method with the same name `pay_taxes`

the player attribute for the tax system are : taxes_owed,didnt_pay_taxes_c,didnt_pay_taxes_max,tax_rate,taxes_problem
</details>


<details>
  <summary>show_stats player.java method</summary>

used for showing general stats in a few screens:

-`game_main.java`: in `menu_show`

-`station_info_screen.java`: in `menu_show`

-`mangment_screen.java`: in `menu_show`

-`market_screen.java`: in `menu_show`
</details>

<details>
  <summary>upgrade system</summary>

mostly used by calling `player` `upgrades` attribute which is an ArrayList.

`player.java` has a method for buying upgrades:

-`buy_upgrade` : used in `upgrades_system.java `in `buy_upgrades` method

the upgrade system logic has its own class in `upgrades_system.java` the methods:


-`upgrades_list` : used in `mangment_screen.java` in its own `upgrades_list `method

-`buy_upgrades`: used in `mangment_screen.java` in its own `buy_upgrades`method

-`upgrade_requirement`: used in `buy_upgrades` method inside `upgrades_system.java`

-`have_upgrade` : used to check if the player has an upgrade can be used anywhere as upgrades used anywhere

the `upgrades `ArrayList of strings inside `player.java `is also used inside `damage_system.java` indise the methods:

add_damage,repair_damage,random_damage

`disabled_upgrades` attribute of `player.java` is also used inside `damage_system.java` in these methods:

add_damage,repair_damage,random_damage

`upgrades `and `disabled_upgrades` are also used in `station_info_screen.java` in the methods:

display_station_upgrades,dameged_upgrades,display_player_data


</details>

<details>
  <summary>station personal system</summary>

its data and some of its methods are inside `player.java` and ` station_personal.java` it also uses `character.java` to represent personal types.

the methods in `player.java`:

-`incrament_sallery_owed` used in `game_manger`.java inside `pass_turn` method

-`pay_sallery` used inside `mangment_screen` under the method `personal_do` 

-`hire_personal` used inside `mangment_screen` under the method `personal_do`

-`fire_personal` used inside `mangment_screen` under the method `personal_do`

`s_personal` attribute in `player `class is an instance of `station_personal` class used to store and manipulate personal data

`station_personal.java` methods:

-`create_personal` used inside the constructor of `station_personal.java`

-`add_personal` used inside `player.java` under `hire_personal` method

-`remove_personal` used inside `player.java` under `fire_personal` method

-`get_personal` used either in player station_mangment_screen or station_personal

-`personal_list` used inside `mangment_screen` under the method `personal_do`

-`calculate_salery` used in `player.java` under `incrament_sallery_owed` method

</details>

<details>
  <summary>event system </summary>

  most of the code for this system will be inside: `player.java` , `event_manger.java` , `game_manger.java` , `game main.java`.

here we have 3 types of events immediate, regular (that you need to activate), and long term.

let's start with `event_manger.java` and its methods:

-`random_events`: used in `game_manger.java` inside `pass_turn` method

-`do_event`: used inside `game_main.java` under `show_events` method

-`do_immidiate`: used in the method `random_events` inside `event_manger.java`

-`long_term_events_update`: used in `game_manger.java` inside `pass_turn` method

-`do_long_term_events`: used inside `long_term_events_update` of `event_manger.java`
 
in `player.java` you have:

-events which is an ArrayList of strings that holds immediate and activatable events data.

-counters the whole counter system is in `player.java` under:

`////////////counters////////////`

it's used all around the code mostly: `add_counter`, `add_counter_once`,`remove_counter` to add and remove long term events counters

</details>

<details>
  <summary>damage system</summary>

it can be used everywhere, events, maintenance etc etc.



</details>