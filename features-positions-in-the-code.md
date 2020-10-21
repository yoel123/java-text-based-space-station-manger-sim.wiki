![thanos long code](https://www.meme-arsenal.com/memes/2e70d3117a45cdfa766ee654cadce0cd.jpg)

incase you want to explore the code yourself, this is a map of sorts.

no explanation of what it does it just tells you where the code is.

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

most of the methods are in `player.java`
</details>