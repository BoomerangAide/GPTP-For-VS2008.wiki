Hello,

What I'm working on currently has taken a lot of times, and I haven't tested it ingame a single time, so even when I'm done with the code, I may have some time on debugging, so to show I'm not dead, I thought I would write here what I've been doing:

-Fixing **attack_orders** and **stopholdpos_orders** hooks : I think I got the first fixed.Will thoroughly check the 2nd (probably buggy too, some bugs were related to bad helper copy-pasted from one to another).
Once this is fixed, back on testing the new stuff, and only then will the update be possible

-Work on wpnspellhit files: those files deal with code about when a bullet from a spell or a weapon hit the target point or unit.Note that even weapons that "appear on target" may still use a bullet, and bullets tie together the target and the attacker, so it could open interesting possibilities.
This will cause the currently separate Consume hook to disappear (since it will be one among others).

-Work on cast_order files: At first I thought I would put it in orders/base_orders/Attack Orders hook, but since it was quite long (even though there's only one function), I put it alone in a single set of files under orders/spells

-Moving commonly used helpers to generic functions: the only one that really got this promotion for now was orderComputerCL() (moved to CUnit code), but I may find others.

-Went over some code for a buildBuildings.cpp file: Didn't convert it to C functions yet, and put in pause because it would conflict with others existing hooks, but that give me some more knowledge on how Starcraft work some things.

-Others things I forgot and will rediscover when I do a diff compare to see what changed between offline and online code :p 

-I should seriously think about stabilizing Update-3 and start Update-4, this is getting too big.