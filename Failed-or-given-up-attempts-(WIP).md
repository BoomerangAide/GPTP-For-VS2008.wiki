In my search for new things to hooks, I made some attempts to study and possibly hook some functions that seemed promising, but then gave up, for various reasons.
In this article, I will list most of those attempts and give some info about their status:


`004679A0  buildingAddon`  
`Helper: Bool32 buildingAddon(CUnit* unit, u32 hpGain, u32 someFlag)`  
I may be able to make the code, the function was studied properly, the main issue is that despite the name mentioning Addon, this can be used to build buildings, but also units, so the problem is in which file put the code.

`u32 function_00473FB0(CUnit* unit, u32 playerId, int x, int y, u32 unitId, u32 unk1, u32 unk2, u32 unk3, u32 unk4);`  
`void placebuildingRefineryCheck(CUnit* unit); //0048E1E0`  
`void doPlacebuildingChecking(CUnit* unit); //0048E210`  
`void placebuildingNormalProc(); //0048E490`  
`void pracebuildingProc(); //0048E6E0`  
`void issuePlacebuildingOrder(u8 buildOrderId, u32 unitToBuildId); //0048E730`  
Those were actually hooked in the IncompleteExperimental branch under hooks/interface/place_building hooks.  
I just threw around all functions around a certain theme, without being 100% sure it would work properly, and there may have been other reasons I didn't want to mix them with the rest of the code back then.  
I don't know if those functions would still work (due to changes to scbwdata.h and other stuffs), or if I will try to take some or all their content into the official branch one day, but it isn't planned at this time.  

`004967E0 centerviewUnitGroup`  
According to my notes, it seems I failed to implement this so badly I didn't even keep even a partial attempt of translating the code.Maybe the name is wrong and thus don't help to understand the code doing something different, but I'm not sure anymore.  

`CreateInitialTeamMeleeUnits`  
Such a function could have existed (in hooks/create_init_units), but since I had no way to test it, I dropped it.And since the name isn't the official one from my reference file, I even lost the address at which it would exist, and I didn't keep the attempt to translate the code either.  

`004BB600  SetCooperativeLevel`  
Useless. The function manipulate unknown objects, but it still seems obvious it doesn't do what the name suggest.
I still keep the code analysis just in case, but I doubt there would be any use to hook that even if the objects it use were identified.  

`void updateButtonSet_Sub458E90(CUnit* unit);`  
May be to refresh the button of the current order.A call to this was found nowhere.That function has been deemed as not useful, but I have the code analysis available if needed.  

`void updateButtonSet_Sub458EF0(u32 unknown_argument);`  
May be to display an icon and text?Attempt to convert it into code failed, troublesome code like `add esp` appeared.My code analysis of it got stopped, so even an attempt to make a partial hook on just a part of the function could be difficult since I could not follow the context.  

`void updateButtonSet_Sub459150(char* message, u16 value_to_insert);`  
Issue identical as the previous function.  

`void updateButtonSet_Sub459770();`  
Probably related to the mouse and its position relative to the dialog.Maybe define which dialog is under the mouse?  
Code analysis is old and not very helpful, but from it, it doesn't seem the function would be very useful.  

`void updateButtonSet_Sub4593A0(BinDlg* dialog, BinDlg* anotherDialog);`  
Maybe swapping on/off button ?Also deal with upgrade (shield/armor/offense) button.  
It seems I dropped it in the past due to my lack of knowledge in switch code.  
The code analysis is incomplete, but the function probably would not be useful.  

`void disconnectAddOn_Sub464930(CUnit* unit);`  
Based on code analysis, it didn't seem useful to have a hook for it.  

`bool ordersSpell_Sub_4926D0(CUnit* unit, u8 techId, u16* techEnergyCost, u32 sightRange,u32 stat_txt_tbl_index);`  
Use a lot stat_txt_tbl stuff, some asm seemed hard to deal with at the time, but it probably mainly deal with failed attempts to use a spell, with the failure being decided elsewhere, so probably not useful.  

`void RemoveUnitRefsFromTarget(CUnit* unit, CUnit* target);`  
Based on code analysis, a hook should not be useful.If the function effect is needed but may not be enough, would be better to call the helper then add the code performing additional removals after the call to the helper.  
Code analysis available if needed.  

`void ordersRescuePassive(CUnit* unit); //4A1EF0`  
I got interested in that mechanism in the past, but ended up dropping it.The old code analysis is available if I try again in the future, though I would probably rewrite it all.  

`void changeUnitButtonSet(CUnit* unit, u16 buttonSetId); //4E5D60`  
That function perform some checks that may cancel the change, but it probably isn't useful enough to hook.  
The code is available if needed.  

`void hideAndDisableUnit(CUnit* unit); //4E6340`  
`void showAndEnableUnit(CUnit* unit); //4E6490`  
Probably more useful as helpers than dissected into hooks.Code analysis partially available.  

`void setNextWaypoint_Sub4EB290(CUnit* unit); //4EB290`  
Old analysis deemed it not useful enough to be hooked.  

`void unitSetRetreatPoint(CUnit* unit, u8 angleValue); //4011A0`  
`bool getCloserToDestination_sub402BE0(CUnit* unit); //402BE0`  
`bool checkForCloseUnit_sub464290(CUnit* unit); //464290`
Used in siege transform. Deemed not useful enough to be hooked back then, but code analysis should still be available.  

**TO BE CONTINUED**