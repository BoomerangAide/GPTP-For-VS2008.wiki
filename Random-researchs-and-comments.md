Hi,

Here I will comment on some search I researched or am researching or others comments.

1. I tried to research CreateUnitWithProperties because I wanted to create hallucinated versions of one unit, and be sure that the game considered the unit as hallucinated from the start (to not hit limitations or cause bugs because of half setting an unit as hallucination after its creation).
But I failed, too many things I couldn't understand in the assembly code.

2. I still have to research the infestation order from the infesting unit point of view.I hope it won't be too complicated.

3. I wonder how I should do to cleanly stop an unit from moving when it's being infested (even if it's normal behavior, I don't like my infesting unit reappearing away from a moving target). I will go back to that later.

4. It seems Protoss unpowered buildings can't be infested. Being unpowered prevent them to run an order, even if it's an order against their will like Infestation.First attempts to play with unit->status failed to fix it.

5. I'm trying to set an effect on an unit, affected by a ON/OFF condition. I'm using cloaking as the current condition, but the unit really become cloaked (unwanted behavior), and the cloaking is affected by Arbiters. I will have to find another way.

6. I wonder how the load/unload units logic work and it could be hacked into being used differently. That's for farther in the future though. I should fix the things under work first.

7. I wonder how I could make a unit "jump" or "rush" at a limited range, ignoring elevation or others details.Must finish current features first.

8. For the record, I'm working on some protection that make an unit almost invincible, leaving behind a cloud of smoke (from hallucination). The final version would use random values better for it to not be too much overpowered.