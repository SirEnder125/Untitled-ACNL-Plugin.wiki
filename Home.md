# How to create Action Replay codes (cheats >:))
## You will need:
* CTRPF Blank Plugin (or a CTRPF plugin for the game you want to hack)
* A working (O/N)3ds/2ds with [Luma CFW](https://github.com/Nanquitas/Luma3ds/releases).
* A game you would like to hack (In this case, Team Kirby Clash Deluxe!)

## Careful! Doing something to the wrong address could result in corrupted savegames!!

### Steps:
1. Ensure that luma plugin loader is enabled on your device
and start the game with the .3gx plugin file in the correct
directory. (default.3gx in sdmc:/luma/plugins/ will be loaded
if no plugin is found and it is found.)

2. In this case, we will be editing the amount of gem apples
that you currently have. So, note the amount you have now.

3. Open plugin menu (by pressing select) and press 'Search'.
Make sure you see 'All Memory', '4 bytes' and 'Specified Value'.
Make sure the 'Hex' button is grayed out. In the value box,
enter the amount of gem apples you have and press 'Search'.

4. Once the search ends, there will be a lot of addresses
and you could never guess which it could be. So, you will
have to earn some more gem apples manually, and search again.
(Making 'Scan Type' be 'Bigger than' if you earned more, or
'Smaller than' if you used some up.)

5. Once there are very few addresses, you can easily see
which address holds the value you want! Use DPadUp and
DPadDown to select that address and then press X, then 'edit'
and input the amount of gem apples you would like! :)

The same strategy can be used to get other values,
such as rare fragments, etc. You can also use this
on any other 3ds game. (Careful, some values are
encrypted!) Feel free to make a github issue [here](
https://github.com/SirEnder125/Untitled-ACNL-Plugin/issues)
if you do not understand something. :)
