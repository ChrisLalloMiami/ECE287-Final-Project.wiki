<div align = "center"><h1>Verilog Slots Machine</h1></div>
<div align = "center"><h2>Chris Lallo & Mark Copeland</h2></div>

<h2>Background</h2>
<p>The slots machine is a staple of casinos around the world. Since its invention in 1894, it has grown to become one of the most ubiquitous icons of gambling culture. Generally, a slots machine has three spinning reels that, when given money and a user input such as the push of a button, presents a series of icons corresponding to different cash amounts. These icons are generated using pseudo-random number generation, which creates a series of pseudo-random numbers that correspond to each symbol on the reel. These symbols are then displayed on the machine and the cash prize, if any, is given based on the generated values for that roll.</p>


<h2>Overview</h2>
<p>This is an implementation of a classic slots machine using Verilog, intended for play on the DE2-115. After launching the game, players will be met with a three-partition slot display, prompting for user input. Player cash balance is displayed on three seven-segment displays. Users can press KEY[1] on the board to initiate the game.</p>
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

<h3>Display</h3>
<p>An integral part of the project was outputting data to the screen through VGA. A VGA module, borrowed from a previous student of Digital Systems Design and distributed to the rest of the class, handles all graphics display. To utilize the module, 8-bit <i>x</i> and <i>y</i> registers are set, as well as a 6-bit <i>colour</i> register (2-bits for <i>r</i>, <i>g</i>, and <i>b</i>) to define single pixels.</p>


<h3>Project Flow</h3>
<p>The project flows through a finite state machine, starting by drawing a white background. The slots machine frame is then outlined, and the introductory images are drawn within the slots.</p>

<p>After all initial drawing is completed, the program waits for user input. On input, all three slots are cleared (drawn over with white pixels), and a 3-bit pseudo-random number is pulled from a linear feedback shift register for each slot. Slot icons are assigned to numbers 0-7 as defined below:</p>

<ol start="0">
    <li>Seven</li>
    <li>Orange</li>
    <li>Lemon</li>
    <li>Coin</li>
    <li>Dollar Sign</li>
    <li>Lightning Bolt</li>
    <li>Bomb</li>
    <li>Bomb</li>
</ol>

<p>Pseduo-random number generation is performed with a linear feedback shift register, constructed using flip-flops. 32-bits are continuously shifted and operated on arbitrarily, until another 3 arbitrary bits are chosen for the output.</p>

```verilog
module random_number(clk, rst, o);
	input clk, rst;
	output reg [2:0]o;
	reg [31:0]ff;
	
	always @(posedge clk or negedge rst)
	begin
	    if (rst == 1'b0)
	        ff <= 32'd1;
	    else
	        ff <= {ff[30:24], ff[2] ^ ff[23] ^ ff[11],
		       ff[22:16], ff[14] ^ ff[20] ^ ff[5],
		       ff[14:8], ff[13] ^ ff[19] ^ ff[7],
		       ff[6:0], ff[26] ^ ff[3] ^ ff[29]};										
	end
	always @(*)
	    o = {ff[25], ff[3], ff[19]}; // Only using 3 bits (decimal 0-7) for slots machine.
endmodule
```



<p>Players have a <i>(1/8)<sup>3</sup></i> chance of rolling any three matches and a <i>(1/4)<sup>3</sup></i> chance of rolling three <i>Bombs</i>, since <i>Bomb</i> occupies multiple values.</p>

<p>This process is looped seven times, depicting the spinning of the slots machine, until a final outcome is determined for each slot. $5 is deducted from the user's cash balance and, if a win or lose condition is met, the corresponding action is taken. If the cash balance is still within the boundaries, the program again waits for user input. Otherwise, the program exits and displays the outcome to the user.</p>

<h3>Imagery</h3>
<p>To easily display complex shapes to the screen, a pixel map drawer was created. Using registers of sizes of powers of 2 and specified widths and heights, any shape could be represented as 1s and 0s. Shapes could either be hand-drawn in text files or converted using image-to-binary converters. Constant parameters could then be defined to determine the screen position of the shape. Example code for pixel map drawing is included below:</p>

```verilog
// Sequential assignments.
START_DRAW_SEVEN : begin end
INIT_DRAW_SEVEN : counter <= sevenImageStart; // Tell the iterator where to start reading.
COND_DRAW_SEVEN : begin end
DRAW_SEVEN :
begin // Define the pixel to draw for each iteration.
	colour <= 6'b110000;
	x <= currentInitX + imageX;
	y <= initYStartLeftSlot + imageY;
        /* Wherein imageX and imageY are registers, storing the current XY-location of iteration,
           and currentInitX and initYStartLeftSlot are constants, translating the drawing to a
           specific location on the screen. */
end

BITCOND_DRAW_SEVEN : begin end
INCX_DRAW_SEVEN : imageX <= imageX + 1'b1; // Increment X across the columns of the register.
INCY_DRAW_SEVEN :
begin
	imageX <= 64'b0; // Reset X if width is reached.
	imageY <= imageY + 1'b1; // Increment Y down the rows of the register.
end
DEC_COUNTER_DRAW_SEVEN : counter <= counter - 1'b1;
EXIT_DRAW_SEVEN :
begin
        // Reset registers for future drawings.
	imageX <= 64'b0;
	imageY <= 64'b0;
	case (currentInitX)
		initXStartLeftSlot : currentLeftSlot <= 3'd0;
		initXStartMidSlot : currentMidSlot <= 3'd0;
		initXStartRightSlot : currentRightSlot <= 3'd0;
		default : begin end
	endcase
end
```
</br>

```verilog

// Combinational state transitions.
START_DRAW_SEVEN : NS = INIT_DRAW_SEVEN;
INIT_DRAW_SEVEN : NS = COND_DRAW_SEVEN;
COND_DRAW_SEVEN :
	if (sevenImageBits[counter] == 1'b1) // Only draw 1s as pixels. Skip 0s.
		NS = DRAW_SEVEN;
	else
		NS = BITCOND_DRAW_SEVEN;

DRAW_SEVEN : NS = BITCOND_DRAW_SEVEN;
BITCOND_DRAW_SEVEN :
        // Reset X to 0 when exceeding width and increment Y. Else, increment X.
	if (imageX >= sevenImageWidth)
		NS = INCY_DRAW_SEVEN;
	else
		NS = INCX_DRAW_SEVEN;
		
INCX_DRAW_SEVEN : NS = DEC_COUNTER_DRAW_SEVEN;
INCY_DRAW_SEVEN : NS = DEC_COUNTER_DRAW_SEVEN;
DEC_COUNTER_DRAW_SEVEN :
        // Exit finite state machine when exceeding height.
	if (imageY < sevenImageHeight)
		NS = COND_DRAW_SEVEN;
	else
		NS = EXIT_DRAW_SEVEN;

EXIT_DRAW_SEVEN : NS = EXIT_DRAW_SEVEN;

```

<p>With parameters such as:</p>

```verilog
parameter sevenImageBits = 512'b/* 512 bits of pixels... */,
          sevenImageWidth = 5'd31,
          sevenImageHeight = 5'd16,
          sevenImageStart = 9'd511;
```

</br>

<h2>Conclusion</h2>
<p>The Verilog Slots Machine project incorporated multiple learning aspects, including pseudo-random number generation with linear feedback shift registers, finite state machine flow, and manipulation of outsourced modules.</p>

<h2>Video Demonstration</h2>
<p>A video demonstration of the project can be found <a href = "https://www.youtube.com/shorts/LdKCuBrqVkw">here</a>.</p>

<h2>Citations</h2>
<p>The utilized VGA module can be found <a href = "https://github.com/Navash914/Verilog-HDL/tree/master/Lab7">here</a>, written by Naveed Ashfaq.</p>