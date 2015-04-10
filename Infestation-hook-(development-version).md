# Infestation Guide

This guide will explain how to do many things involving the hooks of infestation.cpp.   
Things will be explained in order, from the closest to normal behavior to the farthest.   
If you see that things seems to work differently for you, you can report.   
I haven't tested everything thoroughly (though I pushed it far in some cases),  
some things are still experimental, and some are not optimized (because it's hard to  
choose between "easy to use" and "easy to fix when/if broken").

Note: when I speak about functions, I don't put the arguments list.Take that into account  
if you use the search function in Visual Studio.

## 1. How to add an unit able to infest

1.1. In **Firegraft**, in _**Dat Requirements**_, go to _**Use Tech**_ tab and add your unit for the requirement of _**(12) Infestation**_.

1.2. In **Firegraft**, in _**Button Sets**_, copy the button of Infestation from the queen button set _**(25)**_ to your unit button set.  
If it's a shared button set (like for Marines/Firebat), you may
want to make a copy used only by your unit.

That's all you need to do. No need to change something in GPTP (There should be nothing in `orderInfestTarget()` with compatibility issue with an unit).No need to change something into the Orders tab of Dat Requirements.That would be for others effects.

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
  
Alternative: remove or customize the `isInfestableUnit(unitInfested)` part in both **`orderInfestTarget()`** and **`orderMorphIntoInfested()`**.

2.2.In **GPTP**, make sure **`orderMorphIntoInfested()`** is compatible with the unit you added.  
The usual concerns would be:

2.2a. **`unitInfested->building.addon`** is not used by all types of units.  
In the case of the barracks, you may be able to ignore it since the barracks are close to the command center in type, but for more different targets, you may want to add something like:  
`if( (!unitInfested->id == UnitId::barracks) )`  
(replacing barracks by the incompatible unit) before that condition to skip this check.

2.2b. **`infestedUnitNewId`** should be changed.  
If you keep it like that, it will crash since no others target have an already defined infested counterpart.  
Behind a `if` like the one in 1a with a `else` for ordinary behavior, you can set `infestedUnitNewId` to `UnitId::infested_command_center` because that would work for barracks  
(turning the building into an infested command center with the sprite of barracks and infested overlay).  
Or you can set it to `unitInfested->id` turning the infestation more into a "take control of target" operation (but then you will have to change or remove the infestation overlay code in 2.2g).  
Of course if you already have an infested version of your target building made in Firegraft and others tools, you can put the id here.

2.2c. **`setSecondaryOrder()`** should be safe, but you can skip it if you feel it may cause trouble.

2.2d. **`refundAllQueueSlots()`** is a personnal choice.  
You may want or not to see the player refunded for things started.Disabling it for targets that don't have this kind of logic may be safe.

2.2e. **`removeOrderFromUnitQueue()`** and the loop it's in are probably safe, but removing it may not make a difference.

2.2f. About the loop that use **`playIscriptAnim()`**, it is used by a landed command center that was building scv, and thus had the lights turned on.It stop that.  
If you keep it, you may want to check Iscript.bin to make sure the sprite of the unit being infested got a corresponding script.

2.2g. **`infestationOverlayId`** **SHOULD** be changed.  
Either use `ImageId::InfestedCommandCenterOverlay` for the default infestation overlay, or the ID of another image, but the default function work would be compatible only with Terran CC, others overlay generated through it would be unsafe.

2.2i. **`orderReturnToIdle()`** should be safe and used for default behavior.

## 3. How to add a different kind of infestation for Queen / Matriarch

3.1. Create an `if/else` in **`orderMorphIntoInfested()`** and put the original code in the `else` for the original units.

3.2. Either set manually the condition for the `if` or you can call `unitCanInfest()` since it's specific for the queen (like I did in 2.1., I repeat, I will explain later).

3.3. Put your new code in the `if` body, but I would recommend to keep:

3.3a. **`if(unitInfested->mainOrderState == 0)`** and the body that come with, because
doing everything on the 1st frame may not be good.  
If you modify `unitInfested->remainingBuildTime`, you may want to multiply it by a value and multiply `unitInfesting->remainingBuildTime` by the same to keep them proportional, or modify directly in `orderInfestTarget()`  
They use a different logic to be decreased, so you can't set the infested and infesting units at the same value.

3.3b. **`if(!bStopFunction)`** should logically be kept if the previous is kept, since it set `bStopFunction` to true.

3.3c. **`if(unitInfested->remainingBuildTime != 0) {`** and the `else` that come
with it should be kept.  
Now instead of just decreasing the counter in the `if` part, you could have an effect over time.  
Or just put the final effect in the `else`.

3.3d. **`bStopFunction = true;`** should be put in your code if you don't want to call the function `orderReturnToIdle()` at the end for some reason.

3.3e. **`orderReturnToIdle()`** and his `if` should be kept as they don't define the behavior when something go wrong (bErrorReturnToIdle == true and thus should not do anything and return to idle) or when everything ended properly (if infestation went well, bStopFunction  is not set and this code is run).

3.4. If for some reason, you would like the infesting unit to come out sooner using `orderMorphIntoInfested()`, I'm not sure setting `unitInfesting->remainingBuildTime` to 0 would be the best (safe) way.  
I would recommend a smoother way like this:

`if ((unitInfesting->sprite->flags & CSprite_Flags::Hidden))`  
`    	if ( unitInfesting->remainingBuildTime > 1 )`  
`		unitInfesting->remainingBuildTime = 1;`

The alternative would be to add a check inside `orderInfestTarget()` in `if(unitInfesting->remainingBuildTime != 0)`, but remember that from the timer difference, you can tell the infesting unit order is ran much more often, so the changes would have more impact on performances.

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
Also note that `orderInfestTarget()` don't call for the error message, which is why editing the conditions at EA33F may not give the wanted effects (part of the refusal of the infest command is dealt with somewhere else).

## 5. FAQ (well not exactly, just some questions and answers I felt like putting here, though I could really put some asked questions here later)

#### 5.01. What are helper functions ?

A bunch of functions called by the infestation functions.  
Because trying to extract all of them to be editable would make the source files a mess, they are put into an anonymous namespace so they can be hidden.They should not be modified (unless I screwed up the assembly code they use, in which case please inform me about it).  
If they got extracted, they would have to be put in separate source files more specific to their action.

#### 5.02. Why using that `orderReturnToIdle()` when there's `CUnit::orderToIdle()` ?

Because the first is based on 0x00463770 and the 2nd on 0x004753A0. I don't remember if it was too much a bother to check if both were identical, or if I tried to check and saw they are different enough to not try to mix them up.

#### 5.03. Why some helper functions don't have their official names ?

I tried to give them a better name than Subsomething, sometimes from what they do, sometimes from the nearest known function.  
I'm not sure if I always did a good job with that, but the code should be easy enough to read without that being a serious issue.

#### 5.04. Where does the code of `orderMorphIntoInfested()` and `orderInfestTarget()` come from ?

For `orderMorphIntoInfested()`, I read the assembly code from 0x004EA4C0, loosely adapted it on paper by replacing some registers by variables names and C++ shapes.  
Then I realized instead of a hard to use memory code patch, it could be possible, even if it's me, to turn that into actual C / C++ code.  
It was harder than I thought (at some point I had a huge asm block in the function and was seriously considering letting it like that), but eventually, bugs and crashes were repelled through various experiments.
Same thing for `orderInfestTarget()` with 0x004EA290.

#### 5.05. What's this about `unitInfested->remainingBuildTime` becoming 0xffff ?

The assembly code use "`LEA ECX, [EAX-01]`".  
It seems it generate a side value of 0xFFFF, that would no longer need to be allocated later in `incrementUnitScores()` asm equivalent since it was there.  
This (crazy) optimization is probably lost with my code, since the helpers using it have specific code for the infestation process

#### 5.06. Are you sure about what `disconnectFromAddOn()` do ? 

To be honest, not at 100%.I saw it seemed to access the addon part of the unit, and it made sense that somewhere an infested command center would disconnect from an addon, so I assumed this.  
I examined it more later, and I'm pretty sure it's doing what the name I gave it imply, but what it does may go beyond that, I don't know if you can just disconnect any building from its addon with that function with bad side effects or crashes.

#### 5.07. Why not setting `infestedUnitNewId` directly to `UnitId::infested_command_center` ?

I thought people trying to understand the inner workings of Starcraft would be interested
in how the real code handle this.  
In the current version of this GPTP, the array in memory made to contain a list of infested id corresponding to a subset of units, was successfully discovered in an units_dat entry.  
But as you can see in the code, which require to subtract UnitId::TerranCommandCenter from the unit->id to have a valid index, this is not as reliable as others units_dat entries (and besides, only the commander center id return a valid (within the array) and different from Unit::None id).

#### 5.08. What the "increment Scores" functions are doing ?

I don't really know.
After some checks, the one responsible for +1 razed/destroyed building is `incrementDeathScores()`.  
The first tests ran on `incrementUnitScores()` don't show a difference when they are commented out or the value would be made to be different from 1 and -1.  
Could be used for a part of score I don't understand, or by the AI.I don't know

#### 5.09. What happen if a value different from 1 and -1 is used with `incrementUnitScores()` ?

It just won't work (the function do nothing for different values).  
I didn't take too much freedom from the assembly code since I wasn't sure how this worked at the time (and I failed once at trying to support custom values).
Since the corresponding helper is customized specifically for Infestation, I won't touch it anymore.

#### 5.10. What does the functions `readUnitsArray_Sub49EFA0()` and `initializeEmptyUnitsLinkedListRef_Sub49E4E0()` really do ?

Probably moving things around in the linked lists because of the change of owner and maybe other things.Even the name are based on names of functions above in memory, but that may not be that much related.
I'm currently studying readUnitsArray_Sub49EFA0().It seems to be involved in the owner change process (as I saw it in other functions changing ownership of an unit), but some calls to "Sub" functions make the full use of it still unknown to me.  
initializeEmptyUnitsLinkedListRef() will be studied later, but I only met it in infestation context for now.

#### 5.11. Are you sure about using `OrderId::Nothing2` for `setSecondaryOrder()` ?

Until now, the values I found used by secondary orders always had a meaningful OrderId, so unless I find something that really stand out at not making sense, I think main and secondary orders really use the OrderId enum.

#### 5.12. Who is refunded by `refundAllQueueSlots()` ? The original owner or the one doing the infestation ?

I also wonder. I have no easy way to check the answer, but from the infestation code, it would seem that the one doing the infestation could really get the money.  
Extracting the content of the function may give the final answer, but this is far from being a priority to me.

#### 5.13. Where did your previous issue with `unitInfested->sprite->images.tail` and LIFO go ?

I discovered that the assembly TEST instruction was more evil than I thought (something like `TEST flag_holder, flag` being equivalent to `(if (flag_holder & flag) == 0)` instead of `if (flag_holder & flag)` for a `je` instruction.  
Now I'm being more careful, and watch the context closely just in case.  
There were not too many for the main infestation functions, but the helpers and others functions I'm studying are another story.

#### 5.14. Why not setting `infestationOverlayId` directly to `ImageId::InfestedCommandCenterOverlay` ?

I'm half doing it.  
In the current version, I show the way Starcraft do thing by using `units_dat::ConstructionGraphic[]`, BUT I use `UnitId::infested_command_center` instead of `unitInfested->id` since it's an infestation function, and for people not realizing that at this point, unitInfested successfully received the infested unit id.

#### 5.15. Are you sure of what `changeUnitButtonSet_Sub_4E5D60()` do ?

Yes. It took some efforts, and I removed the attempt to convert the code within the infestation files, but before I could check how it work.
Pay attention to the fact that it use an unitId, so it cannot use a custom button set from Firegraft unless you've assigned it to one of the (locked in quantity) units, or the one of the few ids going beyond 228 that can be assigned (replay menu and others).

#### 5.16. When I infest a moving target, the infesting unit reappear far from the target
at the end, didn't you miss something ? 

No, that's normal Starcraft behavior. With triggers on a custom map you could order a 
flying damaged command center to move to a far point, send a queen after it to infest it,
and you will see that the queen indeed reappear where it disappeared, even if it's quite
far from the now infested command center (that continue his path by the way, it seems
infestation don't stop moving things).  
If you consider it something to fix, you would have to change things in EA2CC in `orderInfestTarget()`, but the way the unit is hidden (possibly involving moving it out of the map so it doesn't reappear or get involved with the world accidentally) may get more or less in your way.

#### 5.17. Most of this seems about `orderMorphIntoInfested()` ?

Yes. Because it was the first available, and because `orderInfestTarget()`, while useful, don't bring a lot of changes on the main way to use Infestation.  
Without more knowledge and control over the hiding/reappearing tricks, there isn't much to do unless completely getting rid of those, or keeping so much of the code that no help is needed.

#### 5.18. Do you think you could have badly screwed up somewhere ?

I'm bad with wrappers.  
Maybe there's a risk with getting EAX as return value after POPAD.  
Maybe RETN is unnecessary, or could even bring trouble.
And some helpers have the risk I messed the wrappers or forgot to init values (especially stack values), though the issue would likely appear because of the code of functions called by the helpers, since the helpers themselves were checked and I don't think I missed something serious.

#### 5.19. Why is this wiki page so ugly ?

I make the original in Wordpad, but then when coming here, I lost colors, alternate fonts, and tab support.  
Now I'm doing what I can, but that's not much.