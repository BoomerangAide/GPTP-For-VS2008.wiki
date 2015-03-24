# Infestation Guide

This guide will explain how to do many things involving the hooks of infestation.cpp.   
Things will be explained in order, from the closest to normal behavior to the farthest.   
If you see that things seems to work differently for you, you can report.   
I haven't tested everything thoroughly, some things are still experimental, some are  
not optimized, and some would remain less than best forever if I just continue my way  
(though some are due to be updated).

Note: when I speak about functions, I don't put the arguments list.Take that into account  
if you use the search function in Visual Studio.

## 1. How to add an unit able to infest

1.1. In **Firegraft**, in _**Dat Requirements**_, go to _**Use Tech**_ tab and add your unit for the requirement of _**(12) Infestation**_.

1.2. In **Firegraft**, in _**Button Sets**_, copy the button of Infestation from the queen button set _**(25)**_ to your unit button set.  
If it's a shared button set (like for Marines/Firebat), you may
want to make a copy used only by your unit.

That's all you need to do. No need to change something in GPTP.No need to change something into the Orders tab of Dat Requirements.That would be for others effects.

## 2. How to add an infestable unit

2.1. In **GPTP**, change the conditions in **`isInfestableUnit()`**.
Example, change:  
`returnValue = (unit->status & UnitStatus::Completed) && (unit->id == UnitId::command_center);`  
to:  
`returnValue = 	(unit->status & UnitStatus::Completed) &&`   
`			(unit->id == UnitId::command_center ||`  
`			 unit->id == UnitId::barracks)`  
to make barracks a valid target for infestation if they are damaged enough.  
This means queen will jump on the target if it's in range (more about that later).

2.2.In **GPTP**, make sure **`orderMorphIntoInfested()`** is compatible with the unit you added.  
The usual concerns would be:

2.2a. **`unitInfested->building.addon`** is not used by all types of units.  
In the case of the barracks, you may be able to ignore it since the barracks are close to the command center in type, but for more different targets, you may want to add something like:  
`if( (!unitInfested->id == UnitId::barracks) )`  
before that condition to skip this check.

2.2b. **`infestedUnitNewId`** should be changed.  
If you keep it like that, it will crash since no others target have an already defined infested counterpart.  
Behind a `if` like the one in 1a with a `else` for ordinary behavior, you can set `infestedUnitNewId` to `UnitId::infested_command_center` because that would work for barracks. Or you can set it to `unitInfested->id` turning the infestation more into a "take control of target" operation.  
Of course if you already have an infested version of your target building made
in Firegraft and others tools, you can put the id here.

2.2c. **`setSecondaryOrder()`** should be safe, but you can skip it if you feel it may cause trouble.

2.2d. **`refundAllQueueSlots()`** is a personnal choice.  
You may want or not to see the player refunded for things started.Disabling it for targets that don't have this kind of logic may be safe.

2.2e. **`removeOrderFromUnitQueue()`** and the loop it's in are probably safe, but removing it may not make a difference.

2.2f. About the loop that use **`playIscriptAnim()`**, it may be needed to stop researching, training or whatever visual action.  
If you keep it, you may want to check Iscript.bin to make sure the unit can do this.

2.2g. **`infestationOverlayId`** **MUST** be changed.  
Either use `ImageId::InfestedCommandCenterOverlay` for the default infestation overlay, or the ID of another image, but the original code is only there to show how the default function work, and would be compatible only with Terran CC.

2.2h. **`reEnableUnit()`** and **`unknownInfestationLastCommands()`** should probably be left as is.

2.2i. **`orderReturnToIdle()`** should be safe and used for default behavior.

## 3. How to add a different kind of infestation for Queen / Matriarch

3.1. Create an `if/else` in **`orderMorphIntoInfested()`** and put the original code in the `else` for the original units.

3.2. Either set manually the condition for the `if` or you can call `unitCanInfest()` since it's specific for the queen (like I did in 2.1., I repeat, I will explain later).

3.3. Put your new code in the `if` body, but I would recommend to keep:

3.3a. **`if(unitInfested->mainOrderState == 0)`** and the body that come with, because
doing everything on the 1st frame may not be good.  
If you modify `unitInfested->remainingBuildTime`, you may want to multiply it by a value and multiply `unitInfesting->remainingBuildTime` by the same to keep them proportional.  
They use a different logic, so you can't set the infested and infesting units at the same value.

3.3b. **`if(!bStopFunction)`** should logically be kept if the previous is kept, since it set `bStopFunction` to true.

3.3c. **`if(unitInfested->remainingBuildTime != 0) {`** and the `else` that come
with it should be kept.  
Now instead of just decreasing the counter in the `if` part, you could have an effect over time.  
Or just put the final effect in the `else`.

3.3d. **`bStopFunction = true;`** should be put in your code if you don't want to call the function `orderReturnToIdle()` at the end for some reason.

3.3e. **`orderReturnToIdle()`** and his `if` should be kept as they don't terminate the order and may have their use in the process.

3.4. If for some reason, you would like the infesting unit to come out sooner, I'm not sure setting `unitInfesting->remainingBuildTime` to 0 would be the best way.  
I would recommend a smoother way like this:

`if ((unitInfesting->sprite->flags & CSprite_Flags::Hidden))`  
`    	if ( unitInfesting->remainingBuildTime > 1 )`  
`		unitInfesting->remainingBuildTime = 1;`

Remember that you only have a limited control over what's happening to the infesting unit.

## 4. How to add a different kind of infestation for another unit than Queen / Matriarch or have an unit not infestable by those 2, but infestable by something else.

Okay, now we are in the complicated stuff. Please note I assume you read what's above before coming to this part (that's the point of making all those parts).

4.0. Apply part 1 (it's 0 because I almost didn't put that in).

4.1. Make a copy of `isInfestableUnit()` and call it (for the example) `isInfestableCC()`.  
I mean a copy of the unmodified one. From now on, we enter a territory where the Queen really need a separate function from the standard `isInfestableUnit()`.  
If Queen / Matriarch will use a different logic than the normal Starcraft, it should be put in that separate function.

4.2. Modify `isInfestableUnit()` according to part 2, but with a trick: the function should return **true** for the target of units not infestable by the queens, but also when `isInfestableCC()` return true.

4.3.  Open **Cunit.cpp** and look for `CUnit::canAttackTarget()`.  
After the assembly code, and before the return, add this:

`if( (this->id == UnitId::queen || this->id == UnitId::matriarch) )`  
`	if(!hooks::isInfestableCC(target))`  
`		result = 0;`

This will prevent the queen to, as I said in 2.1, jump on an infestable target that is not one she
should aim at.

4.4. Follow the steps in part 3, adapting to your needs.

4.5. Open **tech_target_check.cpp** and look for case `TechId::Infestation:`.Change the code under it by:  
`if( unitCanInfest(*activePortraitUnit) && !isInfestableCC(target) )`  
`	return 870;     //Must target severely damaged Terran Command Center.<0>`  
`else`  
`if (!isInfestableUnit(target))`  
`	return 876;     //Invalid target.<0> `

This will give the proper error message when queens try to target something they are not supposed to
infest.  
Note that `unitCanInfest()` get used here.This is because that function is used internally by queens-specific logic, and as such, should only return true for the queens (or units with their special behavior, but I'm not going to explore that logic that much I think).

## 5. FAQ (well not exactly, just some questions and answers I felt like putting here, though I could really put some asked questions here later)

#### 5.01. Why are some helper functions in hooks and others in an anonymous namespace ?

Ideally, I would like to make all functions that could be used at another place available by
putting them in the scbw namespace. But I haven't thoroughly tested/cleaned/advanced the
idea that much at this point.
If it bother you, putting those functions in the anonymous namespace may be cleaner and/or
safer.

#### 5.02. Why using that `orderReturnToIdle()` when there's `CUnit::orderToIdle()` ?

Because the first is based on 0x00463770 and the 2nd on 0x004753A0. I don't remember if it was too much a bother to check if both were identical, or if I tried to check and saw they are different enough to not try to mix them up.

#### 5.03. Why some helper functions don't have their official names ?

I tried to give them a better name than Subsomething. I'm not sure if I did a good job with
that, but the code should be easy enough to read without that being a serious issue.

#### 5.04. Where does the code of `orderMorphIntoInfested()` come from ?

I read the assembly code from 0x004EA4C0, loosely adapted it on paper by replacing some registers by variables names and C++ shapes.  
Then I realized instead of a hard to use memory code patch, it could be possible, even if it's me, to turn that into actual C / C++ code.  
It was harder than I thought (at some point I had a huge asm block in the function and was seriously considering letting it like that), but eventually, bugs and crashes were repelled through various experiments.

#### 5.05. What's this about `unitInfested->remainingBuildTime` becoming 0xffff ?

The assembly code use "`LEA ECX, [EAX-01]`".  
It seems it generate a side value of 0xFFFF, that would no longer need to be allocated later in `incrementUnitScores()` asm equivalent since it was there.  
This (crazy) optimization is lost with my code obviously.

#### 5.06. Are you sure about what `disconnectFromAddOn()` do ? 

To be honest, no.I saw it seemed to access the addon part of the unit, and it made sense that somewhere an infested command center would disconnect from an addon, so I assumed this.  
I haven't tested what happen if it's removed or what happen if you execute that function on a building with an addon (at the time I write this).

#### 5.07. Why not setting `infestedUnitNewId` directly to `UnitId::infested_command_center` ?

I thought people trying to understand the inner workings of Starcraft would be interested
in how the real code handle this.It seems there's an array in memory made to contain 
a list of infested id corresponding to a subset of units, but only the command center got
a real value, other have `UnitId::None`.

#### 5.08. What `incrementDeathScores()` is doing ?

I don't really know. It's not the kills count of an unit, it's not the targets razed/destroyed since it's dealt with by the following functions.  
Maybe it's about the number of points or used by the AI?

#### 5.09. What happen if a value different from 1 and -1 is used with `incrementUnitScores()` ?

It just won't work. I didn't take too much freedom from the assembly code since I wasn't sure how this worked at the time (and I failed once at trying to support custom values).  
Maybe it would not be that hard to improve them, maybe enough to get them in scbw.

#### 5.10. What does the functions `readUnitsArray_Sub49EFA0()` and `initializeEmptyUnitsLinkedListRef_Sub49E4E0()` really do ?

Probably moving things around in the linked lists because of the change of owner and maybe other things.Even the name are based on names of functions above in memory, but that may not be that much related.

#### 5.11. Why don't you use `OrderId::Nothing2` for `setSecondaryOrder()` ?

Because I didn't think of doing it before releasing the file.Will fix that later.

#### 5.12. Who is refunded by `refundAllQueueSlots()` ? The original owner or the one doing the infestation ?

I also wonder. I have no easy way to check the answer, but from the code, it would seem that the one doing the infestation could really get the money.

#### 5.13. What's this about `unitInfested->sprite->images.tail` and LIFO ?

Usually, a list would be browsed starting from the "head", but in this case, while checking the ingame behavior and the assembly code, the only way to make it work like the original was that.  
It still feels wrong to me every time I see it, but that's what allowed to reproduce the unmodded behavior of Starcraft (there was a glitch with the shadow of the flying command center if it started from head).

#### 5.14. Why not setting `infestationOverlayId` directly to `ImageId::InfestedCommandCenterOverlay` ?

See 5.07.

#### 5.15. What is `if ( (*(u8*)(0x00664080 + 4 * unitId)) != 1 )` in `reEnableUnit()` ?

I would like to know too.It seems that the pointer is going in an array similar to the ones you access
through `unitsDat::Something[UnitId]`.  
While researching it, I even found a corresponding `DatLoad` structure.It seems some properties of
unit types are still not made available through GPTP.  
This value is particular, I think it's a flag value, because it's using the first byte of a 4 bytes entry, something that usually happen only with flags. The fact that the others bytes are filled, and that
those values should be constants (related to unit types, not units themselves), go that way, but
I may be wrong.

#### 5.16. What is `unknownInfestationLastCommands()` doing ?

That's obvious from the name, I have no idea.  
It uses raw addresses, not + or - or other shifts, it's like it's writing in random parts of memory.  
In the worst case, this could be something specific to the command center infestation that, unlike the id or the overlay, was decided to be constant without allowing others things to be target of the logic.  
But as long as no bugs or crashes happen, it means it's either harmless or necessary to keep that for anything close enough to the ordinary infestation process.

#### 5.17. When I infest a moving target, the infesting unit reappear far from the target
at the end, didn't you miss something ? 

No, that's normal Starcraft behavior. With triggers on a custom map you could order a 
flying damaged command center to move to a far point, send a queen after it to infest it,
and you will see that the queen indeed reappear where it disappeared, even if it's quite
far from the now infested command center (that continue his path by the way, it seems
infestation don't stop moving things).

#### 5.18. Why is this wiki page so ugly ?

I make the original in Wordpad, but then when coming here, I lost colors, alternate fonts, and tab support.This is the reason for this disaster.