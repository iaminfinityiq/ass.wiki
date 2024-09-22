The `spit` instruction is used to print a value from the given register.<br>
For example:<br>
<code>chugjug 4 9
spit 4
grounded</code> stores a `9` to register 4 and prints out the value of register 4, which is 9.<br>
Extended example:<br>
<code>chugjug 4 9
spit 4

chugjug 4 1
spit 4
grounded</code> stores a `9` to register 4 and prints out the value of register 4, which is 9. Then it stores a `1` to register 4 and prints out the value of register 4, which is 1 now.