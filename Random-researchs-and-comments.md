Hi,

Here I will comment on some search I researched or am researching or others comments.

** Update 3.999 is not fully uploaded **

0. **(Should be always latest/most updated comment)** Recently, I tried to bugfix the ai folder content, but it was harder than I thought, and annoying, especially since bugtesting it is probably impossible (beside the possibility of a spectacular complete crash).  
So right now, I'm working on orders again, following an idea about "basic orders".  
I've concentrated on attack orders (move orders aren't referenced well enough). While modifying those orders is not necessarily the most useful way to make use of it, it's a good learning experience on how SC deal with stuff, especially I'm starting to see how it use separately unit->mainOrderId and the queue of Orders.

1. I tried to research CreateUnitWithProperties because I wanted to create hallucinated versions of one unit, and be sure that the game considered the unit as hallucinated from the start (to not hit limitations or cause bugs because of half setting an unit as hallucination after its creation).  
But I failed, too many things I couldn't understand in the assembly code.
Up: Not planning on going back on that at all for now, even if my understanding increased.    

1. I researched how to cleanly stop an unit from moving when it's being infested (even if it's normal behavior, I don't like my infesting unit reappearing away from a moving target, and infested units being able to keep moving like nothing happened). I've seen a function messing with order coordinates without touching orders, and one seemingly making an unit slow down or stop depending on acceleration things. Something can definitely be done.
Up: Also giving up for now.Should be easier if I ever go back to it.

1. It seems Protoss unpowered buildings can't be infested. Being unpowered prevent them to run an order, even if it's an order against their will like Infestation.First attempts to play with unit->status failed to fix it. I wonder if it's possible to go against a constant flag saying that the unit require external power supply, and if yes, where to look to find the way to do it.
Up: I think I know where to look in the future, but not planning on researching more about this for now.

1. I'm trying to set an effect on an unit, affected by a ON/OFF condition. I'm using cloaking as the current condition, but the unit really become cloaked (unwanted behavior), and the cloaking is affected by Arbiters. I will have to find another way.  
But since I'm busy studying lots of functions and effect, this is put on hold.

1. I wonder how the load/unload units logic work and if it could be hacked into being used differently.  
Not what I'm working on right now, but if I succeed, this may be the next thing, so I can go back to my mini-mod and use properly what I researched until I get new ideas bring me to research others things. 
Up: almost completely forgot about this stuff.Definitely not on my immediate to-do list anymore.

1. I wonder how I could make a unit "jump" or "rush" at a limited range, ignoring elevation or others details.  
I more or less dropped that from the ideas for my minimod, so it's now quite low priority, but I still think about it.
Up: Not researching it, though the thought haunt me once in a while.    

1. For the record, I've started working on some protection that make an unit almost invincible, leaving behind a cloud of smoke (from hallucination). The final version would use random values better for it to not be too much overpowered.I'm talking about it because I would try to put as much as possible in separate source files, so it could be used as a bonus by anybody.
Up: Given up for now.Besides, I doubt how compatible this would be in multiplayer.

1. Something I studied recently is "how an unit hide" (in the case of a queen in infestation, but maybe it's the same for others like workers in refineries, or units in transports, or even units that died). Some reports on that:  

    0068AC98 : Unknown at first, this was actually holding a BinDlg* pointer.  
After finding out that, understanding that portraits, stats and others stuffs should be hidden allowed me to understand that part of code.

    I wonder what I called "Func_Sub_49A7F0_CompareUnitRank" do. Probably unrelated to ranks. For the SortUnit functions, I guess it refresh things for the internal unitfinder to not find the hidden/removed unit.

    This Func_RemoveRepulseTile function is interesting. Even if from what I think I understand, the hidden units would be moved off the map, the idea they could change tiles behavior is interesting.
  
    Before calling Func_Sub_49DEA0_AirTrainingProc, the little play the assembly do involving SETB, AND and XOR with unit->pathingFlags with some relation to unit->sprite->elevationLevel compared to 12, make me want to not have to touch this stuff.  
  
    Finally, another weird memory pointer is 00628428. Related to a section that put the unit in the array starting by firstHiddenUnit. It seems the hidden unit get stored there when it's the only or 2nd element of firstHiddenUnit array.
  
    Understanding this stuff would make me more confident in how the infestation things are working (especially the parts making the infesting unit disappear and reappear of course)
  
   Up: that is so old. But at least it made me add "research hide/reappear" on my list.But low priority (so it's not in the changelog).

1. And then, there's the function that make the unit reappear, here are my comments:  

    As I'm reading the code I extracted, I feel like I messed up, as I have 2 calls to Func_Sub_4E5F30_GetRightClickActionOrder close to each others and not initializing the same way. This doesn't change the facts that those Sub functions don't make the understanding easier and need research.

    Some sorting later, another research needed: Func_Sub_42D9A0_IsVisible. The closest function name is definitely wrong here, need renaming.

    Func_SetRepulseAngle...sound like fun to attract and repulse units at will.

    Func_ToggleUnitPath already used in Hide function is here again. Thus it probably work exactly the way the name say.

    More stuff about elevationLevel, SETB and pathing, and a Func_Sub_49DE50_AirTrainingProc (50 instead of 90).

    Another mystery pointer 0x0059CC9C.So it seems the hide and show functions don't use each other pointers, and each has its own.

    Up: I could probably figure more things now, but it's low priority.

1. It was impossible to pull Update-2 for some reason, so it became the main branch, and Update-3 became the future edited branch.    
Maybe I will keep doing that, killing old branches and creating new ones, if I still meet those issues.