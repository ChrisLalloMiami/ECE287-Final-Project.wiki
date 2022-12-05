<div align = "center"><h1>Verilog Slots Machine</h1></div>
<div align = "center"><h2>Chris Lallo & Mark Copeland</h2></div>

<h2>Overview</h2>
<p>This is an implementation of a classic slots machine using Verilog, intended for play on the DE2-115. After launching the game, players will be met with a three-partition slot display, prompting for user input. Users can press KEY[1] on the board to initiate the game. After a key press, the machine will spin multiple times, before coming to a stop. If three matches are spun, the user will be rewarded (or lose) according to the legend below.</p>

* Sevens: $5
* Lemons: $10
* Oranges: $25
* Coins: $50
* Dollar Signs: $75
* Lightning Bolts: Player Win
* Bombs: Player Lose