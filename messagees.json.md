The file contains all severe messages.

### Type

takes integer number. Possible values are:

* 0 - common message (white)
* 1 - common message (red)
* 0 - personal message shown on connect/spawn event (green)

### Message

message for player

### Time

3 elements array [hh/mm/ss]. This variable can be also set in this way:

* [-3,0,0] - message is shown just once on connect
* [-2,0,0] - message is shown just every spawn
* [-1,0,0] - looping message. Time period is set by variable LoopTime

### Loop

integer number represents loop count. Value -1 means infinity loop

### LoopTime

integer number repersent time period between loops (in seconds)
