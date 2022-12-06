<div align = "center"><h1>Verilog Slots Machine</h1></div>
<div align = "center"><h2>Chris Lallo & Mark Copeland</h2></div>

<h2>Background</h2>
<p>The slots machine is a staple of casinos around the world. Since its invention in 1894, it has grown to become one of the most ubiquitous icons of gambling culture. Generally, a slots machine has three spinning reels that, when given money and a user input such as the push of a button, presents a series of icons corresponding to different cash amounts. These icons are generated using pseudo-random number generation, which creates a series of pseudo-random numbers that correspond to each symbol on the reel. These symbols are then displayed on the machine and the cash prize, if any, is given based on the generated values for that roll.</p>


<h2>Overview</h2>
<p>This is an implementation of a classic slots machine using Verilog, intended for play on the DE2-115. After launching the game, players will be met with a three-partition slot display, prompting for user input. Users can press KEY[1] on the board to initiate the game.</p>
<p>Players start with $50. After a key press, the user will be charged $5, and the machine will spin multiple times, before coming to a stop. If the cash balance reaches $0, the player loses. Likewise, if the cash balance reaches $100, the player wins. If three matches are spun, the user will be rewarded (or lose) according to the legend below.</p>

* Sevens: $5
* Lemons: $10
* Oranges: $25
* Coins: $50
* Dollar Signs: $75
* Lightning Bolts: Player Win
* Bombs: Player Lose

<p>After a win or a loss, the player will be greeted with the corresponding message below the slots machine display in large text. The game can then be reset by pressing KEY[0] on the board.</p>

<h2>Development</h2>

<p>Project development and problem solving was broken into three distinct phases: <b>display</b>, <b>project flow</b>, and <b>imagery</b>.</p>