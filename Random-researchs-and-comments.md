Hi,

Here I will comment on some search I researched or am researching or others comments.

1. I tried to research CreateUnitWithProperties because I wanted to create hallucinated versions of one unit, and be sure that the game considered the unit as hallucinated from the start (to not hit limitations or cause bugs because of half setting an unit as hallucination after its creation).  
But I failed, too many things I couldn't understand in the assembly code.

1. I wonder how I should do to cleanly stop an unit from moving when it's being infested (even if it's normal behavior, I don't like my infesting unit reappearing away from a moving target). I will go back to that later.

1. It seems Protoss unpowered buildings can't be infested. Being unpowered prevent them to run an order, even if it's an order against their will like Infestation.First attempts to play with unit->status failed to fix it.

1. I'm trying to set an effect on an unit, affected by a ON/OFF condition. I'm using cloaking as the current condition, but the unit really become cloaked (unwanted behavior), and the cloaking is affected by Arbiters. I will have to find another way.

1. I wonder how the load/unload units logic work and it could be hacked into being used differently. That's for farther in the future though. I should fix the things under work first.

1. I wonder how I could make a unit "jump" or "rush" at a limited range, ignoring elevation or others details.Must finish current features first.

1. For the record, I'm working on some protection that make an unit almost invincible, leaving behind a cloud of smoke (from hallucination). The final version would use random values better for it to not be too much overpowered.

1. Something I studied recently is "how an unit hide" (in the case of a queen in infestation, but maybe it's the same for others like workers in refineries, or units in transports).I found some weird unexplained offsets while doing so:  
0068AC98 : was tested to check if it was NULL, and if it wasn't, [0068AC98+26] would be compared with the current unit.  
If the unit is indeed there, it would be removed (short version of the story), and there would be a call to 00418700 HideDialog. Might be related to GUI ?  
  
    By the way, the little play the method do SETB, AND and XOR with unit->pathingFlags with some relation to unit->sprite->elevationLevel compared to 12, make me want to not have to touch this stuff.  
  
    Finally, another weird memory pointer is 00628428. Related to a section that put the unit in the array starting by firstHiddenUnit. The unit is likely to get stored at this offset (might still not be the only place).  
  
    Understanding this stuff would make me more confident in how the infestation things are working (especially the parts making the infesting unit disappear and reappear of course)
