# System Architecture and Interconnection Documentation: Yorigami Mod Ecosystem

---

## 1. Master Heap & IPC Architecture

Inter-process communication (IPC) across all compiled CLEO threads is mediated through a single unmanaged 1024-byte memory buffer allocated on boot by `Y_Brain.cs`.

```
                  +-----------------------------------+
                  |         Y_Brain.cs (0AC8)         |
                  | Allocates 1024-byte Shared Buffer |
                  +-----------------+-----------------+
                                    |
                    0AAA Script Struct Lookup (+0x3C)
                                    |
            +-----------------------+-----------------------+
            |                                               |
+-----------v-----------+                       +-----------v-----------+
|    Joon.cs (Y_Joon)   |                       | SpawnShion.cs (Spw)   |
| Controls Player Form, |                       | Manages Companion Ped |
| Disarming & Gang Rel. |                       | Lifecycle & Spawning  |
+-----------+-----------+                       +-----------+-----------+
            |                                               |
            +-----------------------+-----------------------+
                                    |
                       Master Heap Pointer (31@)
                                    |
        +---------------------------+---------------------------+
        |                           |                           |
+-------v-------+           +-------v-------+           +-------v-------+
|  yorigami.cs  |           | Shion Systems |           | Perk Daemons  |
| Point Economy |           | Combat, Gear, |           | Bling, Fever, |
| & Save Events |           | Scav, Lore... |           | Danmaku, etc. |
+---------------+           +---------------+           +---------------+
```

### Memory Acquisition Protocol
Every secondary script executes an identical connection routine upon initialization:
1. `0AAA: 31@ = get_script_struct_named 'Y_Brain'`
2. Reads the script structure's internal variable array at offset `+0x3C`: `0A8D: 31@ = read_memory 31@ size 4 virtual_protect 0`
3. Stores the returned base pointer in local variable `31@`.
4. Reads/writes specific fields via pointer arithmetic: `BasePointer + Offset`.

### Critical Memory Map Offsets

| Offset | Constant Name | Type | Description | Primary Writers | Primary Readers |
|---|---|---|---|---|---|
| `0` | `MEM_SAVE_SLOT` | int | Active GTA SA save slot (0–8; `0` = New Game / unsaved). | `yorigami.cs` | All persistent scripts |
| `4` | `MEM_SHION_BUSY` | int (enum) | Locks companion AI during atomic actions: `0` = Idle, `1` = Generic Busy (scavenge, dine, parachute), `2` = Hitodama Carjack Swoop, `3` = Hitodama Carjack Cabin Sequence. | `ShionScav`, `ShionChute`, `ShionBurglary`, `foodDiner`, `ShionJack` | `SpawnShion`, `ShionControl`, `ShionFollow`, `ShionCombatRedMarker`, `FX_ShionHitodama` |
| `8` | `MEM_INTENTIONAL_DISM` | int (bool) | Flags that companion dismissal was intentional (suppresses death handling). | `Joon.cs`, `Entourage.cs` | `ShionFollow`, `SpawnShion` |
| `12` | `MEM_PLAYER_FORM` | int | Active protagonist identity: `0` = CJ, `1` = Jo'on, `2` = Shion. | `Joon.cs` | `SpawnShion`, `yorigami`, `ShionCombat`, `ShionRetaliation` |
| `16` | `MEM_QUICK_DISM_LATCH` | int (bool) | Window timer flag to catch rapid dismissals after spawn. | `SpawnShion` | `SpawnShion` |
| `20` | `MEM_PRIORITY_LOCK` | int | Hierarchical audio/subtitle mutex (`0` to `4`). | Any dialogue/action script | `ShionChat`, `ShionSandbox`, `ShionLore`, `ShionControl` |
| `24` | `MEM_LORE_MENU_SIGNAL` | int (bool) | One-frame trigger to open the Sister Talk Archive menu. | `ShionMenu` | `loreMenu` |
| `28` | `MEM_TOTAL_POINTS` | int | Lifetime Y-Points accumulated for the active save slot. | `yorigami` | `Menu`, `yorigami` |
| `32` | `MEM_AVAIL_POINTS` | int | Unallocated spendable Y-Points remaining. | `yorigami`, `Menu` | `Menu`, `yorigami` |
| `36–64` | `MEM_ALLOC_*` | int | Allocated point ranks for Jo'on perks (Bling, Smasher, Taxi, Drip, Shakedown, Midas, Fever, Danmaku). | `Menu`, `yorigami` | `Bling`, `Lifestyle`, `Shakedown`, `Fever`, `Danmaku`, `Entourage` |
| `68` | `MEM_CONTRACT_ESCROW` | int | Debt taken via Yorigami Contract, consumed by `yorigami.cs` to shield against wallet rollover exploits. | `Menu` | `yorigami` |
| `72` | `MEM_DURGASTRA_FLAG` | int (bool) | Toggle for Limitless Debt protocol. | `ShionGear`, `ShionMenu` | `ShionGear`, `ShionControl` |
| `76` | `MEM_DANMAKU_TOGGLE` | int (bool) | State of Money Danmaku mode (`1` = ON, `0` = OFF). | `Danmaku` | `FX_ShionMoneyDanmaku`, `FX_JoonFlames`, `FX_ShionFlames` |
| `80–108` | `MEM_ALLOC_*` | int | Allocated point ranks for Shion perks (Resonance, Scavenger, Misfortune, TrafficHex, Aviation, DebtDet, GrimPity, Misery). | `Menu`, `yorigami` | `Misfortune`, `Pursuit`, `Scavenger`, `DebtDet`, `GrimPity`, `Misery` |
| `112` | `MEM_GRIMPITY_BURST` | int (bool) | Signals `FX_GrimPity.cs` to trigger outer resurrection flame ring. | `GrimPity` | `FX_GrimPity` |
| `116` | `MEM_SHION_HANDLE` | int | Entity state of Shion: `0` = Absent/Dead, `-1` = Hitodama Spirit, `>0` = Live Ped Handle. | `SpawnShion`, `ShionFollow`, `ShionRetaliation` | All Shion subsystems |
| `120` | `MEM_SHION_STANCE` | int | Companion stance: `0` = Peaceful (unarmed), `1` = Hostile (armed). | `ShionControl`, `ShionGear` | `ShionCombat`, `ShionGear`, `ShionControl`, `ShionCombatRedMarker` |
| `124` | `MEM_SHION_WEAPON_ID` | int | Active assigned weapon ID for Shion. | `ShionGear`, `ShionControl`, `Joon` | `ShionControl`, `ShionCombat`, `Joon` |
| `128` | `MEM_SHION_AMMO_COUNT` | int | Ammo count assigned to Shion's weapon. | `ShionGear`, `ShionControl`, `Joon` | `ShionControl`, `Joon` |
| `132` | `MEM_COMBAT_RES_MODE` | int | `0` = Wallet Drain (infinite ammo, costs $/shot), `1` = Gear Swap (physical ammo). | `ShionMenu`, `ShionTrack` | `ShionCombat`, `ShionGear`, `ShionControl` |
| `136` | `MEM_JOON_STASH_WEAPON`| int | Preserved weapon ID from Jo'on's shared slot during tag-team swaps. | `Joon`, `ShionGear` | `Joon` |
| `140` | `MEM_JOON_STASH_AMMO` | int | Preserved ammo count from Jo'on's shared slot during tag-team swaps. | `Joon`, `ShionGear` | `Joon` |
| `144–152` | `MEM_HITODAMA_X/Y/Z` | float | World coordinates of floating Hitodama spirit form. | `FX_ShionHitodama` | `SpawnShion`, `ShionFriendlyFire`, `FX_ShionMoneyDanmaku` |
| `156` | `MEM_CMBT_HITODAMA_FX` | int (bool) | Toggle for decorative combat hitodama orbs around physical Shion. | `ShionMenu`, `ShionCombat` | `FX_Hitodama` |
| `160` | `MEM_SHION_PRES_HP` | int | Preserved health for Shion across form dematerialization and rematerialization. | `SpawnShion`, `FX_ShionHitodama` | `SpawnShion`, `FX_ShionHitodama`, `ShionDebug` |
| `164` | `MEM_SHION_PRES_ARMOUR`| int | Preserved armour for Shion across form changes. | `SpawnShion`, `Joon` | `SpawnShion`, `ShionDebug` |
| `168–172` | `MEM_JOON_BASE_HP/ARM` | int | Baseline health/armour snapshot of Jo'on used to reverse damage when Hitodama absorbs hits. | `FX_ShionHitodama` | `FX_ShionHitodama` |
| `176` | `MEM_HITO_DEFLECT_TMR` | int (ms) | Active countdown for purple-outline deflection flash on Hitodama bullet absorption. | `FX_ShionHitodama` | `FX_ShionHitodama` |
| `180` | `MEM_HITO_SHIELD_BROKE`| int (bool) | Flag indicating Hitodama shield energy dropped to floor (100 HP). | `FX_ShionHitodama` | `FX_ShionHitodama` |
| `184` | `MEM_DMG_RECURSION_LCK`| int (bool) | Global mutex preventing infinite script damage loops in `0851` damage callbacks. | `Misery`, `FX_ShionHitodama`, `ShionRetaliation` | `Misery`, `FX_ShionHitodama`, `ShionRetaliation` |
| `220` | `MEM_JOON_CIGAR_OBJ` | int | Prop handle of attached cigarette object during idle smoking. | `JoonSmoke` | `Joon`, `JoonSmoke` |
| `224` | `MEM_SPOKEN_TOPICS_BIT`| int (bitmask)| Tracks which of the 9 evaluation topics were discussed in the current safehouse review session. | `ShionMem` | `ShionMem`, `ShionTrack` |
| `228` | `MEM_LAST_FED_HOURS` | int | Cumulative in-game world hours when Shion was last fed. | `ShionFood`, `foodDiner`, `scavLoot` | `ShionFood`, `ShionLore`, `ShionTrack` |
| `232–328` | Performance Ledger | int | Metrics tracked for `ShionMemories.ini` (Kills, Wrecks, Fares, Cash Given, Bribes, Time Broke, etc.). | `ShionTrack`, `ShionCombat`, `ShionDeathTracker` | `ShionMem`, `ShionLore`, `ShionTrack` |
| `340` | `MEM_SAFEHOUSE_DOOR_ID`| int | ID (1–32) of the safehouse doorway EnEx marker currently entered. | `ShionFollow` | `ShionMenu`, `ShionLore` |
| `344` | `MEM_ACTIVE_MARK` | int | Entity handle of the current High-Roller Mark. | `Mark` | `Shakedown`, `Mark` |
| `348` | `MEM_HITO_PAIN_MUTED` | int (bool) | Tracks whether Jo'on's pain screams and damage flinch animations (`0ED9`) are suppressed during Hitodama shield absorption. | `FX_ShionHitodama` | `FX_ShionHitodama` |
| `372` | `MEM_CAR_SMASH_SIGNAL` | int (bool) | Signals that a vehicle was detonated via Jo'on's Car Smasher melee punch. | `Bling` | `ShionDeathTracker`, `ShionSandbox` |
| `376` | `MEM_FLEX_SIGNAL` | int (bool) | Signals that Jo'on performed a cash flex (`Y + J`). | `yorigami` | `ShionSandbox` |
| `380` | `MEM_SHION_DEATH_FLAG` | int (bool) | Latch recording that Shion has died in the current session. | `ShionDeathTracker`, `SpawnShion` | `SpawnShion`, `Bling` |
| `384` | `MEM_SHION_KILLER_IS_JOON`| int (bool) | Flag recording if Shion's killer was Jo'on. | `ShionDeathTracker` | `chatFollow` |
| `388` | `MEM_SHION_DEATH_WEAPON`| int | Weapon ID that dealt the lethal blow to Shion. | `ShionDeathTracker` | `chatFollow` |
| `392` | `MEM_SHION_DEATH_IN_CAR`| int (enum) | Vehicle explosion context: `0` = On foot outside via gunfire/bullet detonation, `1` = Inside vehicle, `2` = On foot outside via Car Smasher punch detonation. | `ShionDeathTracker` | `chatFollow`, `chatReunion`, `chatSpawned` |
| `396` | `MEM_SHION_STAY_PUT` | int | Stay-Put state: `0` = Follow, `1` = Ground Stay-Put (`H` / `Y + P`), `2` = In-Vehicle Hold (`H` / `Y + P`). | `ShionFollow`, `ShionVehicle`, `ShionControl` | `ShionFollow`, `ShionControl`, `ShionCombatRedMarker`, `BGA_AutoAttack` (patch) |
| `400` | `MEM_SHION_RECRUITED` | int (bool) | Recruitment state: `0` = Ambient Loiterer, `1` = Entourage Member. | `SpawnShion`, `Joon`, `Entourage` | `ShionChat`, `shionHangoutIcon`, `ShionFood`, `JoonSmoke` |
| `404` | `MEM_SHION_HUNGRY` | int (bool) | Starvation state: `0` = Satisfied, `1` = Starving / Injured. | `ShionFood`, `foodDiner` | `foodDiner`, `ShionFood` |
| `408` | `MEM_SHION_CHUTE_OBJ` | int | Object handle of active parachute canopy (`#PARACHUTE` / `3131`). | `ShionChute`, `SpawnShion` | `SpawnShion`, `ShionChute` |
| `412` | `MEM_SHION_DM` | int | Handle of persistent Zero-Panic Decision Maker allocated once on boot. | `SpawnShion` | `ShionControl`, `Entourage`, `chatDismiss`, `SpawnShion` |
| `416` | `MEM_DURGASTRA_PREV_MODE`| int | Stored `MEM_COMBAT_RES_MODE` before Durgastra override (`0` = Wallet Drain, 1 = Gear Swap). | `ShionGear`, `ShionMenu` | `ShionGear`, `ShionMenu` |
| `420` | `MEM_RAPID_SWAP_COUNT` | int | Counter for consecutive form swaps (`Y + H`) within the rolling window. | `ShionSandbox` | `ShionSandbox` |
| `424` | `MEM_RAPID_SWAP_TIMER` | int (ms) | Active countdown timer (8000ms) evaluating the rapid swap window. | `ShionSandbox` | `ShionSandbox` |
| `428` | `MEM_LAST_FORM_MODE` | int | Edge-trigger state tracker for form transitions (`-1` = Init, `0` = Ped, `1` = Hitodama). | `ShionSandbox` | `ShionSandbox` |
| `432` | `MEM_KILL_SPREE_COUNT` | int | Consecutive innocent civilian kills counter in current rolling window. | `ShionSandbox` | `ShionSandbox` |
| `436` | `MEM_KILL_SPREE_TIMER` | int (ms) | Rolling window countdown timer (8000ms) for civilian killing sprees. | `ShionSandbox` | `ShionSandbox` |
| `440` | `MEM_LAST_KILLED_PED` | int | Engine Stat 121 (`People you've wasted`) baseline tracker. | `ShionSandbox` | `ShionSandbox` |
| `444` | `MEM_SPREE_LATCH` | int (bool) | Rampage fatigue dialogue latch (`0` = Ready, `1` = Silenced after first quip). | `ShionSandbox` | `ShionSandbox` |
| `448` | `MEM_SPREE_COOLOFF` | int (ms) | Rampage cool-off duration timer (45000ms); resets latch upon zeroing. | `ShionSandbox` | `ShionSandbox` |
| `452` | `MEM_LAST_COP_PED` | int | Actor handle of the most recently deducted dead hostile/cop/gang corpse. | `ShionSandbox` | `ShionSandbox` |
| `456` | `MEM_JOON_DEATH_STATE` | int | Protagonist casualty status across hospital/precinct respawns: `0` = Clean, `1` = Wasted, `2` = Busted. | `ShionDeathTracker` | `chatReunion` |
| `460` | `MEM_JOON_BUSTED_STARS` | int | Wanted level (1–6) preserved at the moment of Jo'on's arrest. | `ShionDeathTracker` | `chatReunion` |
| `464` | `MEM_JOON_DEATH_WEAPON` | int | Weapon ID or fatal cause that took Jo'on down (-1 = Generic/Fall, 53 = Drowning). | `ShionDeathTracker` | `chatReunion` |
| `468` | `MEM_SHION_DIED_FIRST` | int (bool) | Chronological casualty order: `0` = Shion was alive when Jo'on fell, `1` = Shion died earlier. | `ShionDeathTracker` | `chatReunion` |
| `472` | `MEM_LORE_PROGRESS_2` | int (bitmask)| Overflow bitmask for Sister Talk episodes 31 and beyond. | `loreTheater`, `ShionTrack` | `ShionLore`, `loreMenu`, `ShionTrack` |
| `476` | `MEM_TAG_SWITCH_REQ` | int (bool) | Handshake requesting an aerial mid-air tag-swap from Shion to Jo'on for Excavator (`0` = Idle, `1` = Tag Request). | `Excavator` | `Joon.cs` |
| `480` | `MEM_MELEE_DM` | int | Persistent shared mobile melee-pursuit Decision Maker handle (`060A`) applied to disarmed mission enemies so stand-still shootouts convert to bare-fisted pursuit. | `DisarmShockwave` | `DisarmShockwave` |
| `484` | `MEM_JACK_TARGET_CAR` | int | Target vehicle handle locked for Hitodama Carjack flight (`0` = None). | `ShionJack` | `FX_ShionHitodama` |
| `488` | `MEM_CHUTE_MORPH_REQ` | int (bool) | Signals `SpawnShion.cs` to trigger a silent Hitodama morph at skydive canopy altitude (`0` = Idle, `1` = Requested). | `ShionChute` | `SpawnShion` |

---

## 2. Priority Channel Arbitration (`MEM_PRIORITY_LOCK`)

To prevent text corruption, audio overlaps, and conflicting subtitles across concurrent scripts, all dialogue and screen-space display routines arbitrate through `MEM_PRIORITY_LOCK` (Heap Offset `20`).

```
Tier 4 (Value: 4)  ──>  Sister Talk Theater, Diner, Safehouse Evaluation, Lore Menus
                           ▲ Preempts
Tier 3 (Value: 3)  ──>  Combat Reaction, Form Swap Quips, Friendly Fire, Scavenge Action
                           ▲ Preempts
Tier 2 (Value: 2)  ──>  Ambient World Banter, Idle Conversations, Vehicle Observations
                           ▲ Preempts
Tier 1 (Value: 1)  ──>  Idle Smoking Banter, Minor Quips
                           ▲ Preempts
Tier 0 (Value: 0)  ──>  Channel Clear / Available
```

* **`clear_ambient.txt` (Tier 2 Ambient Purge):** Terminates the 9 passive free-roam speakers (`Sh_Zone`, `Sh_Mny`, `Sh_Idle`, `Sh_Snip`, `Sh_Int`, `Sh_Veh`, `Sh_Rad`, `Sh_Sub`, `Sh_Wthr`) plus smoking dialogue (`Y_SmkC`). Used by Tier 3 reactive and operational daemons:
    * `chatWanted.txt` (`Sh_Star` Pursuit Banter)
    * `chatSandbox.txt` (`Sh_SndC` Sandbox Reactions)
    * `chatGrimPity.txt` (`Sh_Pity` Post-Resurrection Banter)
    * `scavLoot.txt` (`Sh_Loot` Scavenge Item Drops)
    * `ShionBurglary.txt` (`Sh_Burg` Burglary Handoff)
    * `ShionChute.txt` (`Sh_Chut` Airborne Parachute Deployment)
    * `chatFollow.txt` (`Sh_FolC` Mode 12: Canopy Hitodama Morph)
    * `ShionFriendlyFire.txt` (`Sh_FF` Friendly Fire & Camera Reactions)
    * `ShionChat.txt` (`Y_ShChat` Gunfire & Combat Damage Interception)
    * `ShionControl.txt` (`Sh_Ctrl` Scavenge Cancellation via [G])
  * **`clear_all_chat.txt` (Tier 2 + Tier 3 Full Purge):** Sweeps all 9 ambient scripts plus active reactive/combat/dialogue threads (`Sh_Star`, `Sh_SndC`, `Sh_Dnmk`, `Sh_Pity`, `Sh_FFC`, `Y_SmkC`). Used by Tier 4 Master Theater events, life-or-death reactions, UI menus, and major state transitions:
    * `loreTheater.txt` (`Sh_Thea` Sister Talk Cutscenes)
    * `loreMenu.txt` (`Sh_LMen` Archive Episode Replay Launch)
    * `chatReunion.txt` (`Sh_Reun` Hangout Recruitment Dialogues)
    * `chatSpawned.txt` (`Sh_Spwn` Post-Death Grievance Lines)
    * `chatDismiss.txt` (`Sh_Dism` Entourage Dismissal & Stalker Watchdog)
    * `chatFollow.txt` (Mode 3: Shion Death Reaction)
    * `ShionChat.txt` (`Y + T` Manual Talk Prompt & Critical Health Emergencies)
    * `ShionMem.txt` (`Sh_Mem` Safehouse Performance Review)
    * `ShionMenu.txt` (`Sh_Menu` Safehouse Terminal Open)
    * `ShionControl.txt` (`Sh_Ctrl` Stance Toggles, Broke Disarm Warnings, & Stance Barks)
    * `ShionFood.txt` (`Sh_Food` Diner Meal Sequence Launch)
    * `ShionLore.txt` (`Sh_Lore` Milestone Dialogue Prompts & Acceptance)
    * `ShionVehicle.txt` (`Sh_Sync` In-Vehicle Warp & Seat Catch-Up Lines)
    * `ShionTrack_World.txt` (`Sh_TrkW` Lowrider Minigame Dance Clears)
* **Orphan Watchdog:** `ShionChat.txt` contains an automated watchdog polling every 250ms. If Tier 4 is claimed but no theater structs (`Sh_Thea`, `Sh_Dine`, `Sh_Mem`, `Sh_Menu`, `Sh_Reun`) exist in engine memory, it clears the lock to `0` to prevent softlocks. For Tiers 1–3, it validates active child threads (`Sh_Star`, `Sh_SndC`, `Sh_Dnmk`, `Sh_Dism`, `Sh_FFC`, `Y_SmkC`, etc.); if no transient thread is identified, it enforces a 12-second timeout.

---

## 3. Core Orchestration Systems

```
                                 +-----------------------+
                                 |       Y_Brain.cs      |
                                 |  Master Heap Manager  |
                                 +-----------+-----------+
                                             |
                     +-----------------------+-----------------------+
                     |                                               |
         +-----------v-----------+                       +-----------v-----------+
         |      Joon.cs (Core)   |                       |    SpawnShion.cs      |
         +-----------+-----------+                       +-----------+-----------+
                     |                                               |
     +---------------+---------------+               +---------------+---------------+
     |               |               |               |               |               |
+----v----+     +----v----+     +----v----+     +----v----+     +----v----+     +----v----+
| Skin/Tag|     | Weapons |     | Gangs & |     | Spawning|     | Form    |     | Worker  |
| Swap    |     | Stash   |     | Audio   |     | & Blips |     | Toggles |     | Threads |
+---------+     +---------+     +---------+     +---------+     +---------+     +---------+
```

### `Joon.txt` (`Y_Joon`)
* **State Machine:** Governs `MEM_PLAYER_FORM` (`0` = CJ, `1` = Jo'on, `2` = Shion).
* **New Game (Slot `0`) Startup Guard:** Queries `0E2C: get_current_save_slot` directly (avoiding stale `MEM_SAVE_SLOT` races during Pause Menu reloads) and gates `StartupPlayerCharacter` auto-transforms strictly behind saved slots (`1`–`8`). On Slot `0` (New Game), `Joon.cs` clears any stashed weapon slot and leaves CJ intact through the opening cutscenes; players can then transform manually via `"JOON"`, `"POVERTY"`, `Y + L`, or recruiting Shion, or save and reload into Slots `1`–`8`. Also syncs tracked slot `4@` inside `:OnSaveConfirmationCallback` so saving from Slot `0` into Slots `1`–`8` does not trigger a false mid-save reload reset.
* **Tag-Team Swapping (`Y + L` / Cheats "JOON" & "POVERTY"):**
  1. Records current weapon slot via `0470` and a 1-indexed lookup table into local `20@`.
  2. If transforming to Shion: stashes Jo'on's current slot weapon and ammo into heap offsets `MEM_JOON_STASH_WEAPON` (`136`) and `MEM_JOON_STASH_AMMO` (`140`), purges player model with clothes rebuild, loads special actor `'shion'` into `#SPECIAL01`, gives designated weapon stored in `MEM_SHION_WEAPON_ID` (`124`), and restores target weapon slot.
  3. If transforming to Jo'on: saves live weapon stats to Shion's heap pool (`MEM_SHION_WEAPON_ID` and `MEM_SHION_AMMO_COUNT`), strips weapon, reloads special actor `'joon'` into `#SPECIAL01`, restores stashed loadout from `MEM_JOON_STASH_*`, and launches `JoonSmoke.c`.
  4. If reverting to CJ: drops special actors, restores clothes, clears muting, and executes `@Restore_CJ_Gang_Acquaintances`.
* **Gang Hostility Matrix Neutralization:** 
  * While playing as Jo'on, snapshots native gang acquaintances to dynamic RAM (`7@`), then wipes hatred and dislike (`0747: clear_acquaintance 3` and `4`) between gangs (types 7–16) and the player (`0`), making rival gangs neutral unless attacked.
  * **Immediate Boot & Load Execution:** Calls `:Snapshot_And_Neutralize_Gangs` directly within `:Silent_Rebuild_Joon_Model` so gang neutralization takes effect the exact frame a save is loaded or boot startup initializes (`StartupPlayerCharacter == 1`), eliminating the need to toggle cheats back and forth.
  * **Active Hostility Sensor:** Employs an engine-state sensor in `Joon_MainLoop` checking if Ballas (`pedtype 7`) or San Fierro Rifa (`pedtype 10`) have Hate set to the player (`07E8`). If the engine reasserts storyline hostilities during save loads or script resets while Jo'on is active (`0@ == 1`), it automatically re-neutralizes all gangs while keeping the baseline snapshot in `7@` untouched.
  * **Companion Pedtype 23 (Special) Isolation:** Shion operates as `pedtype 23` (`SPECIAL`), fully isolating her entity from the native street gang range (`pedtypes 7–16`). This restores Pedtype 16 back to standard Biker gang neutrality rules in `:Snapshot_And_Neutralize_Gangs`, while Shion herself is pacified via entity-level acquaintance wipes (`077C: clear_actor acquaintance to_all_pedtypes`) and the persistent Zero-Panic Decision Maker (`MEM_SHION_DM`), ensuring rival gangs never target her unprovoked. Restores exact state upon revert to CJ or before writing to a save file.
* **Girlfriend Suppression:** Sets `$391 bit 11` (native date/call suppression) and traverses radar trace memory `0xBA86F0` (175 entries), clearing display bits `0xFC` on sprite ID `21` (Pink Heart) to hide girlfriend blips.
* **Prostitute Solicitation & Subtitle Suppression (`SuppressProstitutes`):**
  * Governed by `SuppressProstitutes = 1` under `[Companion]` in `Shion.ini` and tracked via persistent flag `18@`.
  * **Dynamic GXT Label Blanking (`0ADF` / `0AE0`):** While active in Jo'on or Shion form, overrides native prostitution text keys (`PROS_04` through `PROS_07`, and `PROS_09`) with empty space labels (`0ADF`). This intercepts `CMessages` at the engine text lookup level (CRC32 `0x9A09A4D5`), rendering it physically impossible for "You want a good time, honey?" to draw on screen. Reverting to CJ removes these custom labels (`0AE0`), restoring the native dialogue lines.
  * **Active Task Interception (`@Suppress_Nearby_Prostitutes`):** When driving outside missions, runs a 200ms proximity sweep (`0AE1`, radius 20.0m) monitoring peds:
    * Detects solicitation subtasks `TASK_COMPLEX_PROSTITUTE_SOLICIT` (`1309`), `TASK_COMPLEX_GOTO_VEHICLE_AND_LEAN` (`1216`), and `TASK_COMPLEX_LEAN_ON_VEHICLE` (`1217`) regardless of ped type.
    * Detects `PedType 22` (`CIVFEMALE_PROSTITUTE`) pedestrians initiating car boarding routines (`700`, `800`, `802`, `807`).
    * Instantly invokes `0A43: get_rid_of_player_prostitute`, clears queued small HUD messages (`03EB`), wipes on-foot tasks (`0687: clear_actor task`, `0E96`, `0E97`), and commands ambient sidewalk wandering (`05DE`).
  * **Seat 0 Boarding Failsafe:** Inspects vehicle passenger seat 0 each cycle; if an unauthorized `PedType 22` ped manages to board, immediately clears her tasks, flushes messages (`03EB`), and forces a vehicle exit (`0633: AS_actor exit_car`) while strictly ignoring companion Shion (`1@`).

### `SpawnShion.txt` (`SpwShion`)
* **Companion Lifecycle Engine:** Manages physical companion entity `10@` and Hitodama state.
* **Ambient World Encounter Engine:** When Shion is unrecruited (`MEM_SHION_RECRUITED == 0`), she does not follow the player. The script scans a 50m radius around 3 preset coordinates:
  * Los Santos: Idlewood (behind Well Stacked Pizza) `[2112.7, -1822.6, 13.5]`
  * San Fierro: Doherty (beside Fire Station) `[-2059.3, 98.4, 28.3]`
  * Las Venturas: Old Strip Alley `[2636.4, 1654.8, 11.0]`
  Spawns ped model `299` (`#SPECIAL10`), assigns a custom non-panicking Decision Maker (`65543`), loads animation library `"LOWRIDER"`, and loops `"M_SMKLEAN_LOOP"`. Approaching and pressing `Y` triggers `chatReunion.c` and recruits her into the player's group (`MEM_SHION_RECRUITED = 1`).
* **Hitodama Form Morphing (`Y + H`):**
  * *Solid -> Spirit:* Stores current HP (`MEM_SHION_PRES_HP`) and armour (`MEM_SHION_PRES_ARMOUR`), snapshots weapon/ammo (if in Gear Swap mode), removes Shion from group, writes `-1` to `MEM_SHION_HANDLE`, destroys the ped, and creates `FX_ShionHitodama.c`.
  * *Spirit -> Solid:* Checks vehicle occupancy (identifies free passenger seat 0, 1, or 2), recreates ped model `299` inside vehicle or on foot, writes new ped handle to `MEM_SHION_HANDLE`, restores preserved HP/armour, and reboots physical worker threads.
* **Auto-Dematerialization:** Automatically forces Shion into Hitodama spirit form if the player boards any single-seater vehicle (Rhino, Hydra, Hunter, Rustler, Cropduster, Stuntplane, Sparrow, Seasparrow, Kart, Bandito, Quad, Vortex, Forklift, Mower, Sweeper, Dozer, Dumper, Baggage, Tug).
* **Canopy-Altitude Auto-Morph (`MEM_CHUTE_MORPH_REQ`):** Polls `MEM_CHUTE_MORPH_REQ == 1` from `ShionChute.c`, clears the request flag, and executes `:Morph_Shion_To_Hitodama` silently (skipping the `Y_SHIT1` styled banner and `1058` chime) while streaming `chatFollow.c` Mode `12`.
* **Hitodama Carjack Target Acquisition (`Y + Z`):** While in Hitodama form (`MEM_SHION_HANDLE == -1`) and idle (`MEM_SHION_BUSY == 0`), pressing `Y + Z` invokes `@Find_Hitodama_Carjack_Target`. During missions (`0E1D`), scans the radar trace pool (`0xBA86F0`) within 55m for red-blipped target vehicles or drivers; in free-roam, scans a 35m radius for the nearest non-player occupied vehicle. Strictly validates live driver occupancy (`046C` + `00DB`), at least one free passenger seat (Seats 0–2), vehicle health (> 250 HP), and excludes bikes, quads, boats, aircraft, and single-seaters before streaming `ShionJack.c`.
* **Pimping Sub-Mission 2-Seater Automation (`AutoHitodamaInTwoSeater`):**
  * Governed by `[Pimping] AutoHitodamaInTwoSeater = 1` in `Shion.ini` (tracked via `14@`).
  * Prevents passenger-door softlocks in 2-seater vehicles (such as `#BROADWAY` where `max_passengers == 1`) during active Pimping missions (`0038: $162 == 1`).
  * **3-Stage Lifecycle State Machine (`5@`):**
    * *Stage 0 (Idle):* Active companion roaming in party (`9@ == 2`). Iterates nearby peds (`0AE1`) when pulling up to a pickup (`car speed < 5.0`). Detects working girl approaches via pedestrian archetype (`089F: pedtype == 22` / `CIVFEMALE_PROSTITUTE`) or active vehicle entry tasks (`700`, `712`, `800`, `828`). Auto-dematerializes Shion via `@Morph_Shion_To_Hitodama` and transitions to Stage 1.
    * *Stage 1 (Waiting for Boarding):* Locks Shion firmly into Hitodama form, suppressing premature rematerialization while the girl runs to the door. Once the working girl sits in Seat 0 (`0432: actor != 10@`), records her actor handle into `6@` and transitions to Stage 2. Includes a drive-away failsafe that restores Shion if the pickup is abandoned (`distance > 18.0m`, `speed > 10.0`).
    * *Stage 2 (Client on Board & Drop-off):* Maintains Hitodama form throughout transit to the client. Upon arrival, waits for Seat 0 to vacate (`0431`) and confirms the girl has completed exiting (`80E4A: not is_char_exiting_any_car 6@`). Once clear, rematerializes Shion directly back into Seat 0 via `@Morph_Shion_To_Ped` and resets `5@ = 0`.
  * **Drop-off Re-trigger Shield (`6@`):** Explicitly ignores the recently vacated prostitute handle (`803B: not 25@ == 6@`) during Stage 0 sweeps while she walks to the John, preventing false immediate re-dematerialization loops at the drop-off curb. Clears `6@ = 0` once the player drives > 20.0m away.
  * **Intentional Form Respect & Failsafes:** Only activates if Shion was in physical ped form (`19@ > 0`) at pickup time. Manual `Y + H` toggles immediately clear `5@ = 0`. Canceling or failing the pimping mission (`$162 == 0`) while auto-dematerialized instantly rematerializes Shion.

### `yorigami.txt` (`YPrestige`)
* **Economy Engine:** Monitors player money `010B`. Compares live cash to previous baseline.
* **Universal Interior & Minigame Escrow:** Prevents gambling, clothes shopping, or betting exploits from generating false spending:
  * Detects interior ID > 0, `$ONMISSION == 1`, or active `LOWRIDE` minigame.
  * Freezes the baseline wallet snapshot into `22@`.
  * Upon exiting to the outdoors, calculates net money delta (`Starting - Ending`). If positive, transfers the difference to the spent accumulator `3@`.
* **Point Conversion:** When accumulated spending `3@ >= CashPerPoint` (default $10,000), increments `MEM_TOTAL_POINTS` (`28`) and `MEM_AVAIL_POINTS` (`32`), writing to `yorigami.ini`.
* **Didier Sachs Cash Flex (`Y + J`):** Consumes `$CashPerPoint` from wallet, increments Y-Points directly by +1, triggers particle micro-thread `FX_FLEX.c`, and writes `MEM_FLEX_SIGNAL = 1` for sandbox reactions.

---

## 4. Companion Subsystems

```
                                  +-------------------+
                                  |   SpawnShion.cs   |
                                  +---------+---------+
                                            |
         +----------------------------------+----------------------------------+
         |                                  |                                  |
+--------v--------+                +--------v--------+                +--------v--------+
|   Navigation    |                | Combat & Stance |                | Social & Dialog |
| ShionFollow     |                | ShionControl    |                | ShionChat       |
| ShionVehicle    |                | ShionCombat     |                | ShionLore       |
| ShionChute      |                | ShionGear       |                | ShionMenu       |
| ShionBurglary   |                | RedMarker / Dth |                | ShionSandbox    |
+-----------------+                +-----------------+                +-----------------+
```

### Navigation & Space Management
* **`ShionFollow.txt` (`Sh_Flw`):** 
  * Controls physical companion following behavior, distance-keeping, Stay Put persistence, Perfect Possession place swapping, and auto-catchup.
  * **Synchronized Casualty Bailout:** Detects Jo'on's death (`0117: player wasted`) or arrest (`0741: actor busted`, `0xB7CDA4 > 0` arresting cop pointer, or `0EAB: pedstate == 62` guarded behind `056D`) at frame 0 before `8256` can terminate the thread. Disembarks instantly (`0792`), spawns `FX_Warp.c`, strips group membership, physically destroys companion ped `10@` (`009B`), zeroes `MEM_SHION_HANDLE`, `MEM_SHION_RECRUITED`, and `MEM_SHION_STAY_PUT`, and terminates immediately. Yields stat increments to `ShionDeathTracker.c` to prevent double-incrementing.
  * **Universal Anti-Fatigue Watchdog:** Continuously monitors on-foot Shion across **both indoor and outdoor environments** (`8449: not actor in_a_car` and `003B: active_interior == companion_interior`), decoupled from exterior-only distance logic. Intercepts `TASK_SIMPLE_TIRED` (`219`), `"IDLE_TIRED"`, and `"idle_tired"`, immediately wiping primary and secondary tasks (`0E96`/`0E97`) and restoring Stay Put (`0638` / `06C9`) or group follow (`0631` / `07B3`).
  * **Indoor & Outdoor Tactical Commands (`G` & `H`):**
    * Decoupled tactical inputs from outdoor-only gates (`28@ == 0`), executing whenever Jo'on and Shion share the same environment (`003B: 28@ == 27@`).
    * Pressing `H` on foot indoors or outdoors commands Stay Put (`MEM_SHION_STAY_PUT = 1`), clears tasks, removes Shion from `$PLAYER_GROUP` (`06C9`) so GTA SA's group tether cannot drag her after Jo'on, locks `0638: AS_actor stay_put 1`, and plays Jo'on's stay-put voice line. To eliminate non-group weapon-aim cowering when outside the party, explicitly reasserts the shared Zero-Panic Decision Maker (`MEM_SHION_DM`), sets `0946: actions_uninterupted_by_weapon_fire 1`, `0350: maintain_position_when_attacked 1`, and sets `Acquaintance 0` (Respect Player) + `Acquaintance 1` (Like Player). `Group Membership Watchdog` skips re-grouping whenever `MEM_SHION_STAY_PUT > 0`.
    * Pressing `G` cancels Stay Put globally (`0575: pinned_position 0`, `0638: stay_put 0`), re-adds Shion to `$PLAYER_GROUP`, and restores group follow. Single-tap `G` nearby commands a sprint catch-up (`stop_within_radius 1.5m`); double-tap `G` or long-range recall (> 15m) executes an instant spatial warp (`FX_Warp.c`). Also supports cross-interior `G` recall when Jo'on is indoors while Stay-Put Shion (`15@ > 0`) is waiting outside.
    * Warp execution (`Execute_Shion_OnFoot_Warp`) explicitly clears `pinned_position` and asserts `0860: link_actor to_interior 28@` to eliminate interior culling or mesh voids upon arrival.
  * **Perfect Possession Place Swap (`Y + P` / `PlaceSwapKey`):**
    * Executes `@Execute_Perfect_Possession_Swap` when both sisters share the same interior (`28@ == 27@`), `MEM_PLAYER_FORM == 1`, `MEM_PRIORITY_LOCK < 4`, `MEM_SHION_BUSY == 0`, not mid-doorway (`13@ == 0`), not fading/in a cutscene, and neither sister is airborne or in water.
    * Refreshes destination streaming (`04E4`), swaps positions (`08C7: dont_warp_gang` / `072A` + `00A1`) and Z-angles, executes `02EB: restore_camera_with_jumpcut` so the camera immediately snaps to the new car or spot, removes Shion from `$PLAYER_GROUP`, applies `MEM_SHION_DM` with `0946`, `0350`, and `Acquaintance 0` (Respect Player) to prevent aim cowering, locks her in Stay Put at Jo'on's previous spot, triggers actor-attached purple `FX_Warp.c` (Mode `3`) on both sisters, and streams `chatFollow.c 11`.
    * **Passenger-Capable Vehicle Swapping (`@Check_Swap_Vehicle_Valid`):** Supports swapping across vehicles with `max_passengers >= 1` (excluding single-seaters, wrecked/burning/sunk vehicles, Jo'on's vehicle when truly airborne > 3.0m above `02CE: ground_z_at` to avoid `STATUS_ABANDONED` false-positives on parked 4-wheel cars, same-vehicle swaps, and NPC-driven passenger rides verified via `046C`). If Shion is waiting inside a vehicle, disembarks Shion (and any NPC driver), warps Jo'on to the steering wheel (`072A`), and places Shion in Ground Stay Put (`1`) at Jo'on's old spot. If Jo'on is driving a vehicle with an open passenger seat (`0`–`2`), warps Jo'on to Shion's spot (or car steering wheel) and locks Shion inside the open passenger seat (`MEM_SHION_STAY_PUT = 2`, `039E: locked 1`).
  * If Shion was locked waiting inside a vehicle (`MEM_SHION_STAY_PUT == 2`), pressing `G` on foot unlocks the doors, commands an orderly car exit (`0633: AS_actor exit_car`), and streams `chatFollow.c 4` (Mode 4: Exit Vehicle Recall).
  * **Zero-Collision Recall Architecture**: Safely caches previous stay-put states into `29@` (preventing register collisions with the active interior tracker `8@` and eliminating false 2.15s doorway mesh freezes).
  * **Strict Task Execution Ordering**: Clears stay-put and old tasks *prior* to re-registering group membership (`0631`) and follow commands (`07B3`), ensuring native group follow intelligence is never wiped.
  * **Distance Bounds, Terrain Pinning & Despawn Shielding:**
    * Auto-warps Shion if distance > 45m while following (`MEM_SHION_STAY_PUT == 0`).
    * Long-range Ground Stay Put (`15@ == 1`) outdoors applies `0575: pinned_position 1` beyond 80m so distant ground collision unloading cannot drop her through the map, clearing `pinned_position 0` within 80m or upon recall/swap.
    * Hard despawn fallback (> 130m) is strictly restricted to outdoor active following (`28@ == 0` and `MEM_SHION_STAY_PUT == 0`), keeping Stay-Put Shion (`1` or `2`) persistent across the map.
  * Detects interior changes via active interior `28@`, skipping doorway warps while `MEM_SHION_STAY_PUT > 0`. Enforces a 2150ms mesh loading delay when following through doors before matching player coordinates against 32 known Safehouse EnEx doorways (`MEM_SAFEHOUSE_DOOR_ID`) and placing Shion inside.
* **`ShionVehicle.txt` (`Sh_Sync`):**
  * Controls vehicle passenger seat synchronization.
  * Whenever Shion is not in Jo'on's current vehicle (`80DB: not actor in_car 24@`, whether on foot or waiting inside a different vehicle), pressing `G` clears `0575: pinned_position 0`, unlocks `039E: locked 0`, clears `0638: stay_put 0`, checks vehicle passenger capacity (`01EA`), and warps her directly into seat 0 (front passenger), 1 (rear left), or 2 (rear right) while preempting ambient chatter via `clear_all_chat.txt` before delivering warp catch-up dialogue. Automatic distance catch-up (`Trigger B`) remains gated behind `MEM_SHION_STAY_PUT == 0` and `8E49`/`8E4A` so Stay-Put Shion stays in her parked vehicle until `G` is pressed.
  * If Shion is already inside, pressing `G` cycles her through open seats (0 -> 1 -> 2 -> 0) with Hitodama dissolve FX.
  * Pressing `H` in-car sets `MEM_SHION_STAY_PUT = 2`, locks the car door via `039E`, and removes her from the group so she remains seated when the player exits.
  * Monitors vehicle destruction/fire: forces immediate bailout or airborne parachute ejection if car health < 250, burning, or sinking.
* **`ShionCombatRedMarker.txt` (`Sh_RedM`):**
  * Reads the game engine's radar trace pool at address `0xBA86F0` (up to 175 blips).
  * Filters for active red blips (colors 0, 5, 7; blip types 1 = Car, 2 = Ped; non-friendly). Excludes its own manual Hitlist red marker handle (`17@ & 0xFFFF`) so external mission and BGA radar blips always retain Priority 1.
  * Uses outer `056D`/`056E` entity existence guards prior to `8118`, `8119`, `86EE`, `051A`, `0E44`, and native `0104`/`0205` proximity checks so GTA SA's non-short-circuiting `if and` evaluation never dereferences deleted/despawned ped or vehicle handles during multi-target combat.
  * **Unified Target Priority (No Unprovoked Firing):** Both Follow/Drive-By Mode and Stationary Turret Mode enforce the exact same 3-tier priority order in Hostile mode (`0@ == 1`), with no hardcoded targeting of cops, drug dealers, rival gangs, or bystanders fighting each other:
    1. **Priority 1 — External Red Blips (`0xBA86F0`):** Mission and BGA-marked vehicles or peds (`100m` in Follow Mode, `55m` with `06BD` LOS in Turret Mode).
    2. **Priority 2 — Self-Defense:** Any ped actively targeting (`0E44`) or damaging Jo'on, Shion (`051A`), or their vehicles (`051C`), plus wanted cops actively firing (`pedtype 6`, `wanted_level > 0`, `02E0`) (`75m` driving / `55m` on foot / `50m` in Turret Mode, with `06BD` LOS). Skips stale cop damage when `wanted_level == 0` and excludes story special actor models (`290..299`).
    3. **Priority 3 — Standalone Hitlist (`'HitList'` IPC `+0`):** Reads `HitlistMask` safely from standalone `CLEO\Hitlist.cs` via `0AAA` (returning `0` if not installed), matching bits `4..22` directly and bit `24` for Mission Peds (`24..31`), excluding story special models (`290..299`). Only Hitlist targets (`9@ == 2` / `19@ == 2`) display the dynamic overhead red marker (`0187`, tracked in `17@`). `:Sync_Hitlist_Marker` / `:Clear_Hitlist_Marker` publish the marker slot (`17@ & 0xFFFF`, or `-1`) to `'HitList' +4` so `TargetMarked.cs` skips Shion's Hitlist marker.
  * **Normal Follow & Drive-By Mode (`MEM_SHION_STAY_PUT == 0`):** Directs Shion's AI tasks toward the active target, prioritizes vehicle boarding when Jo'on drives, and executes native drive-bys (`0713`) with a `1200ms` / target-change refresh guard (`1@` + `TIMERB`) to prevent aim-reset stutter. Toggling to Peaceful (`0@ == 0`) clears `17@`, resets `10@ = -1`, `1@ = -1`, `13@ = 0`, and arms `TIMERB = 1201` so toggling back to Hostile on bikes or cars (e.g., during Vigilante) immediately re-issues `0713`. Locked-target re-scans keep `TIMERB` intact until `0713` actually executes.
  * **Stationary Turret Mode (`MEM_SHION_STAY_PUT == 1` or `2` & `MEM_SHION_STANCE == 1`):** Operates while Shion is holding ground outside `$PLAYER_GROUP` on foot (`1`) or waiting locked inside a vehicle (`2`), keeping `MEM_SHION_DM` active so Jo'on aiming at her never causes cowering. Requires a firearm (`22–38`), `MEM_SHION_BUSY == 0`, matching interior, and distance `<= 80m` (not terrain-pinned).
    * **Aiming & Engagement:** 
      * *On Foot (`1`):* Uses native entity-tracking `05E2: AS_actor kill_actor` (issued once per target switch alongside `0638: stay_put 1`, `0816: dont_chase_victim 1`, and `0350: maintain_position_when_attacked 1`) for ped targets so shorter custom Touhou ped rigs track accurately, and `0668: rotate_and_shoot_at` (`900ms` refresh via `TIMERA`) for red-marked car targets.
      * *Inside Vehicle (`2`):* Executes window drive-by volleys (`0713`) against both ped and vehicle targets (`1200ms` refresh via `TIMERA`) while keeping passenger door locks and seated positioning completely intact.
      * *De-escalation:* Losing LOS, target death, or switching to Peaceful immediately clears the active combat task (wiping only secondary tasks in vehicles via `0E97` so she stays seated), disables any active Hitlist red marker, and returns her to passive hold.
* **`ShionChute.txt` (`Sh_Chut`):** 
  * Triggers when Shion is in freefall outdoors > 15m altitude, strictly filtering against player/companion water immersion (`84AD`, `8965`) and verifying elevation is > 15m above the local water surface (`092E: get_water_height_at`) to prevent misfires while swimming or treading water above deep seabeds.
  * Sets `MEM_SHION_BUSY = 1`, removes from group, grants fall damage immunity (`02AB`), and sets `0575: pinned_position 1` to disable falling flail tasks.
  * Phase 1: High-speed `"FALL_SKYDIVE"` freefall down to 65m canopy altitude above ground or water surface (`092E`).
  * Phase 2A (Canopy Decision Gate — `:Check_Canopy_Action`): On reaching 65m above ground/water (or upon water contact), checks `[Parachute] StillChuteAfterEp18 == 0` in `Shion.ini`, Episode 18 completion (`MEM_LORE_PROGRESS_BIT` bit `18`), and Excavator unlock (`MEM_ALLOC_JOONBLING >= RequiredBlingPoints` and `MEM_ALLOC_SMASHER >= RequiredSmasherPoints` from `YorigamiPerks.ini`). When all conditions pass, releases chute assets, clears `MEM_SHION_BUSY = 0`, writes `MEM_CHUTE_MORPH_REQ = 1` (while keeping `CP 1`), and hands off to `SpawnShion.cs` for a silent Hitodama morph without the $800 fee—even over open water. If not morphing while above open water (`23@ == 1`), skips parachute deployment entirely and lets Shion freefall into the water before clearing `"FALL_SKYDIVE"` on splashdown.
  * Phase 2B (Parachute Deployment): If over solid ground (`23@ == 0`) with `StillChuteAfterEp18 == 1`, Ep 18 unseen, or Excavator locked, deducts $800 emergency parachute fee from player wallet (or takes debt), creates attached `#PARACHUTE` object, registers handle in `MEM_SHION_CHUTE_OBJ` (`408`), and glides downward at ~9 m/s.
  * Phase 3: Touchdown landing, releases and destroys canopy object, resets `MEM_SHION_CHUTE_OBJ = 0`, re-adds to group, clears busy flag, and sets `MEM_SKYDIVE_LANDED = 1`.
* **`ShionBurglary.txt` (`Sh_Burg`):**
  * Active during Burglary missions (`$ONMISSION_BURGLARY == 1`).
  * When Jo'on is carrying loot inside a residence, holding `TAB` near Shion initiates a hand-off, clearing ambient chatter via `clear_ambient.txt`.
  * Jo'on's carrying task and BURGJB memory (`0xA48AD8`, `0xA48A24`) are cleared. Shion dissolves with Hitodama FX (`MEM_SHION_BUSY = 1`).
  * Runs a 3-second background timer representing a run to the Boxville van, increments van loot memory (`0xA48A20`), plays chime `1058`, and rematerializes Shion beside Jo'on.
* **`ShionJack.txt` (`Sh_Jack`):**
  * One-shot spectral carjack orchestrator streamed by `SpawnShion.cs` when pressing `Y + Z` in Hitodama form (`MEM_PLAYER_FORM == 1`, `MEM_SHION_HANDLE == -1`).
  * **Phase 1 (Swoop Pursuit):** Dispatches Jo'on's command (`chatFollow.c 9`), writes the target handle to `MEM_JACK_TARGET_CAR` (`484`), sets `MEM_SHION_BUSY = 2`, and tracks `MEM_HITODAMA_X/Y/Z` until the Hitodama closes within `1.2m` of the passenger door (with a 3.5-second flight timeout if the target outruns her).
  * **Phase 2 (Cabin Materialization):** Unlocks doors (`020A: 1`), slows the target vehicle (`6.0 m/s`), spawns temporary ped model `299` directly inside the first open passenger seat (`0`–`2`) via `01C8` (bypassing `CCarEnterExit::ComputeTargetDoorToEnterAsPassenger` 2-door crashes), sets `MEM_SHION_BUSY = 3` while keeping `MEM_SHION_HANDLE` at `-1` so `FX_ShionHitodama` and `ShionDeathTracker` stay undisturbed, attaches a 500ms sapphire warp flash (`FX_Warp.c` Mode `1`) to Shion while firing a `"shion_misfortune"` particle burst (`064B`) at her seat coordinates, and lingers for `900ms`.
  * **Phase 3 (Mass Ejection):** Strips non-player immunity, clears driving tasks, forces any other occupants (`$80` drop) and the driver (`$120` drop) out via `0622: bail_car` (`02E1` cash pickups), orders panic flee from the vehicle center coordinate (`05DA`, preventing `CTaskComplexFleeEntity` null-pointer crashes after Shion dissolves), and halts the vehicle (`04BA: speed_to 0.0`).
  * **Phase 4 (Direct Seat Dissolve):** Triggers Shion's aftermath complaint (`chatFollow.c 10`), anchors `MEM_HITODAMA_X/Y/Z` to whichever seat Shion materialized in, fires `FX_Warp.c` (Mode `0`), disembarks and destroys the temporary ped in the same frame (`0792` + `009B`), unloads special actor `10`, restores vehicle speed ceiling (`100.0`) and script ownership (`01C3`), ensures player brake flags are clear (`0221: 0`), and clears `MEM_JACK_TARGET_CAR` and `MEM_SHION_BUSY` so the Hitodama blooms at the window and glides back to Jo'on.
* **`ShionTrack_World.txt` (`Sh_TrkW` Lowrider Minigame Watchdog):**
  * **Unity Station Competition Sphere (`14@` Latch):** Monitors the dance competition marker at `1793.068, -1904.254` (radius 12.0m).
  * **Activation Filter (`14@ == 0`):** Requires the player to be driving (`00DF`), inside the marker, on an active mission (`0E1D` / `lowr.sc`) or cutscene/wager (`83EE`), driving a lowrider (`096E`) or vehicle with installed hydraulics (`0803`).
  * **Pimping & Fleet Decoupling:** Explicitly ignores active Pimping jobs (`8038: not $162 == 1`), Taxis (`8602`), and Police cruisers (`856C`). In a 4-door vehicle during Pimping, Shion remains her seat while working girls board other available seats, preventing false seat-hijacking.
  * **Pre-challenge Relocation (`14@ == 1`):** In 4-door lowriders, dissolves Shion from Seat 0 and warps her to rear passenger Seat 1. In 2-seaters, warps her to the wall behind the car (`1800.81, -1881.98, 13.57`) and loops lean animation `"M_SMKLEAN_LOOP"` in `"LOWRIDER"`. Sets `MEM_SHION_BUSY = 1` to shield her AI from follow resets.
  * **Mission-Bound Hold (`14@ == 2`):** Holds Shion in her relocated position for the entire duration of the dance challenge while `0E1D: is_on_mission` remains active. Features a 35m distance abort watchdog that restores group follow if the challenge is abandoned or the player drives away.
  * **Seat Recovery & Lore Trigger (`14@ == 3` & `4`):** Once the challenge concludes (`8E1D: not is_on_mission`) and player control is restored (`03EE`), waits for Seat 0 to vacate (with a 5-second timeout on stuck NPCs), releases `MEM_SHION_BUSY = 0`, warps Shion back into passenger Seat 0, sets `MEM_LOWRIDER_DONE = 1` for Sister Talk Episode 21, and resets the latch once the car leaves the 35m perimeter.

### Combat, Stance & Weapons
* **`ShionControl.txt` (`Sh_Ctrl`):**
  * Listens for `Y + B`: toggles `MEM_SHION_STANCE` (`0` = Peaceful, `1` = Hostile), preempting background banter via `clear_all_chat.txt` on stance changes and broke disarms, or `clear_ambient.txt` on scavenge cancels.
  * *Dismissal Bailout Watchdog:* Polls `MEM_SHION_RECRUITED` every 50ms and terminates immediately upon dismissal (`0A93`), preventing orphaned companion daemons from persisting.
  * *Peaceful:* Strips all weapons (`048F`), sets target priority to 0, sets decision maker to the persistent Zero-Panic template (`MEM_SHION_DM`), sets acquaintances to "Like" for cops, civilians, and gangs, sets Acquaintance 0 (Respect) to Player, and engages anti-surrender, anti-cower, and fatigue watchdogs.
  * *Hostile:* Checks resource mode. In Wallet Drain, equips designated weapon from `MEM_SHION_WEAPON_ID` with 9999 ammo cushion (monitored and deducted by `ShionGear.c`). In Gear Swap, equips exact assigned weapon and ammo from `MEM_SHION_AMMO_COUNT`. Clears all `Hate` (`4`) and `Dislike` (`3`) acquaintances across every pedtype (`077C`)—so Shion never fires unprovoked at cops, drug dealers, or rival gangs—and clears lingering Peaceful `Like` (`1`) flags on `4, 5, 6, 7..16, 17` while keeping `Respect`/`Like` (`0`/`1`) toward Player (`0`). Evaluates `MEM_SHION_STAY_PUT`: if holding ground on foot (`1`), strictly preserves `MEM_SHION_DM` with `0946`, `0350`, and player Respect (`Acquaintance 0`) so toggling `Y + B` never breaks Stay Put or triggers aim-cowering; if following (`0`) or holding a car seat (`2`), assigns combat decision maker `65543`. On foot, clears tasks *before* re-attaching `$PLAYER_GROUP` (`0631`) so `TASK_COMPLEX_BE_IN_GROUP` stays intact; inside a vehicle, clears only secondary tasks (`0E97`) and skips redundant `0631` calls so seated passenger and drive-by tasks are never wiped.
  * *Dual-Stance Anti-Cower Watchdog:* Polls tasks across **both Peaceful and Hostile** stances, immediately wiping aim surrender tasks (`TASK 601`, `413`, `412`, `512`, `415`) and reasserting `0638: stay_put 1` if the player aims a weapon at her while waiting.
  * *Scavenge Stay-Put Reset:* Ordering `ShionScav.c` via `Y + Z` or `"SCAV"` clears `pinned_position 0`, `stay_put 0`, and resets `MEM_SHION_STAY_PUT = 0` so scavenging and `scavLoot.c` group restoration stay synchronized.
  * **Universal Out-of-Combat Movement & Fatigue Watchdog**: Continuously monitors Shion on foot across *both* Peaceful and Hostile stances. If Shion is out of combat, not ordered to Stay Put (`MEM_SHION_STAY_PUT == 0`), stopped (`02A0`), and > 3.0m away from Jo'on, automatically reasserts group follow commands (`07B3`) and issues a catch-up sprint (`05D9`), preventing armed companion braindeath and stuck states. Pairs with an 8-condition task watchdog that kills surrender, cower, and post-sprint exhaustion tasks (`219` / `"idle_tired"`) the instant a scripted catch-up sprint terminates.
* **`ShionCombat.txt` (`Sh_Cmbt`):**
  * **Innate Misfortune Aura:** Scans hostiles within 25m every 1s (excluding mission Special Actors `290..299`). Rolls a 20% bad luck check: forces victim to suffer gun jams (cower animation) or slip and knockdown animations (`KO_SKID_FRONT/BACK`, `KO_SPIN_L/R`), and spawns an attached `FX_HexFlame.c`.
    * **Cop Retaliation Exemption:** Cops (`PedType 6`) are strictly exempt from both peacetime hostile targeting (`wanted_level == 0`) and post-recovery retaliation assignments (`18@ = 0`), preventing scripted `05E2: kill_actor` orders from re-aggroing pacified officers.
    * **Mission-Scripted Enemy Preservation:** Detects mission combatants across cover-fire (`0634` / `1034`), `AS_pack` sequences (`244`), `1000..1029` combat tasks, `051A` damage history, and armed/flinching `PedType.Mission1` goons while guarding third-party targets (`15@`). Clears `stay_put` (`0638`), `kinda_stay_in_same_place` (`085B`), and `crouch` (`04EB`) locks prior to task interruption, and restores post-recovery attacks against either Jo'on (`18@ = 1`) or Shion (`18@ = 2`). Guards `051A` and `8118` checks behind `10@ > 0` and `056D` outside `if and` blocks so Hitodama form (`-1`) cannot cause crash dereferences.
    * **Task Pack Sequence Isolation:** Isolates task sequence creation memory from the active search coordinates and vehicle iterators, ensuring radial ped sweeps never lose track of companion position or jump to map origin mid-scan.
  * **Innate Traffic Hex:** When wanted level > 1, scans police vehicles within 45m every 5s. Rolls 20% chance to force stall (`0477: action 1 time 3500`) and deflates front tires (`04FE`).
  * **Innate Aviation Calamity:** When wanted level > 2, scans helicopters and jets within 300m every 4s. Rolls 20% chance to detonate pursuit aircraft (`020B: explode_car`). Verifies the aircraft is above critical health and not already burning immediately prior to detonation, preventing race condition conflicts if shot down by the player or detonated by pursuit perks.
  * **Voodoo Damage Reflection (`OnShionDamage`):** Intercepts damage events on Shion; reflects incoming intensity back to the attacking ped or vehicle driver.
  * **Kill Tracker:** Continuously tallies Shion's confirmed kills (`MEM_SHION_KILLS`) and Jo'on's kills with Shion (`MEM_JOON_KILLS_W_SHION`).
* **`ShionGear.txt` (`Sh_Gear`):**
  * **Resource Mode & Inventory Engine (`MEM_COMBAT_RES_MODE`):** Centralizes all combat resource management, physical gear swapping, per-shot wallet deductions, and bankruptcy rules.
  * **Wallet Drain Mode (`MEM_COMBAT_RES_MODE == 0`):** Monitors live weapon ammo. Each time ammo decreases by `N` rounds, looks up the shot cost from an internal weapon cost table (e.g. 9mm = $7, Desert Eagle = $80, Shotgun = $40, Sniper = $500, Minigun = $7, Rockets = $300) and deducts `N * Cost` directly from player cash.
  * **Bankruptcy Auto-Disarm:** If wallet drops <= $0 and cheat "DURGASTRA" is not active, disarms Shion immediately, sets stance to Peaceful (`MEM_SHION_STANCE = 0`), and displays `"CARD DECLINED"`.
  * **Durgastra Mode Memory & Seamless Restoration:** Typing cheat `"DURGASTRA"` toggles Limitless Debt:
    * *Activation (0 -> 1):* Snapshots live `MEM_COMBAT_RES_MODE` into `MEM_DURGASTRA_PREV_MODE` (Heap Offset `416`), forces `MEM_COMBAT_RES_MODE = 0` (Wallet Drain), and writes `0` to `Shion.ini`.
    * *Deactivation (1 -> 0):* Clears `MEM_DURGASTRA_FLAG = 0`. Reads `MEM_DURGASTRA_PREV_MODE`; if it originated from Gear Swap (`1`), restores `MEM_COMBAT_RES_MODE = 1`, writes `1` to `Shion.ini`, triggers physical ammo reinforcement onto her ped actor, and suppresses the bankruptcy disarm even if player wallet is <= $0.
  * *Dismissal Dormancy:* Polls `MEM_SHION_RECRUITED` and `MEM_SHION_HANDLE`. If Shion is unrecruited or dismissed (`MEM_SHION_RECRUITED == 0`), enters a low-frequency 250ms sleep state that halts real-time ammo tracking and suppresses `[Y + R]` interactions on dismissed wanderers.
  * **Mode Transition Tracking (`13@` / `LastCombatResourceMode`):** Monitors transitions between Wallet Drain (`0`) and Gear Swap (`1`):
    * *Wallet Drain $\rightarrow$ Gear Swap ($0 \rightarrow 1$):* Detects the transition frame and immediately reinforces Shion's untouched physical reserve from `MEM_SHION_AMMO_COUNT` onto her ped actor (`017B: set_actor weapon ammo_to`), stripping the synthetic 9,999 cushion. If the stored physical reserve is empty, disarms her and reverts her stance to Peaceful.
    * *Gear Swap $\rightarrow$ Wallet Drain ($1 \rightarrow 0$):* Equips the actor with the 9,999 round cushion for wallet-drain firing while leaving `MEM_SHION_AMMO_COUNT` strictly isolated in RAM.
  * **Gear Swap Mode (`MEM_COMBAT_RES_MODE == 1`):** Listens for `Y + R` on foot within 4m.
    * If player is unarmed: strips Shion's weapon, pools remaining ammo with any sibling ammo Jo'on holds, restores weapon to Jo'on, and clears Shion's weapon in RAM.
    * If player is holding a firearm (IDs 22–38): removes gun from Jo'on, transfers it to Shion with exact current ammo, updates `MEM_SHION_WEAPON_ID` and `MEM_SHION_AMMO_COUNT`, and switches her stance to Hostile.
    * Continuously checks Shion's live ammo. If she expends all rounds, clears her inventory, sets `MEM_SHION_STANCE = 0`, and plays the out-of-ammo vocal dialogue.
* **`ShionDeathTracker.txt` (`Sh_Dth`):**
  * Centralized casualty daemon monitoring both Jo'on and companion Shion across live combat, vehicle wrecks, and hospital/precinct respawns via `0EDE: set_script_event_char_damage`.
  * **Jo'on Casualty & Arrest Engine:**
      * **Four-Layer Arrest Detection:** Gates the main loop on `CWorld::Players[0].m_pPed` (`0xB7CD98`) and `056D` instead of `0256` (`is_player_playing`) so busted/wasted transitions never pause detection. Evaluates native arrest opcode `0741: actor busted`, executable-level `STAT_TIMES_BUSTED` (Stat 133 delta), arresting cop pointer `0xB7CDA4`, and ped state `62` (`PED_ARRESTED`), continuously caching live pursuit stars in register `11@` before the engine wipes the wanted level on booking.
      * **Lethal Damage & Drowning Capture:** Intercepts damage on `$PLAYER_ACTOR` inside `OnCharDamageTracker` (recording weapon ID in `7@` and timestamp in `8@`), identifies environmental drowning (`04AD: in_water` $\rightarrow$ Weapon 53), and defaults to -1 on expired damage timers (falls/untracked).
      * **Casualty Chronology Latch (`MEM_SHION_DIED_FIRST`):** Samples `MEM_SHION_DEATH_FLAG` and Shion's ped handle at the exact frame of Jo'on's arrest or demise, distinguishing whether Shion was alive to witness it or was already dead.
      * **Abandonment Casualty Warp-Out Protocol (`@Shion_Warp_Away_On_Casualty`):** If Shion is alive when Jo'on is arrested or killed (`MEM_SHION_DIED_FIRST == 0`), she abandons Jo'on on the spot. Spawns `FX_Warp.c` at her position with chime `1058`, instantly disembarks (`0792`), strips group membership, physically destroys the actor (`009B`), and sets `MEM_SHION_HANDLE = 0` and `MEM_SHION_RECRUITED = 0`. If she was in Hitodama spirit form, triggers `FX_Warp.c` at her spirit coordinates and terminates `Sh_HitoF`. In addition, resets stale handles (`10@ = 0`) prior to executing a model `#SPECIAL10` (`299`) `0AE1` proximity sweep to guarantee zero orphan duplicate peds linger in the game world across precinct/hospital respawns.
      * **Consolidated Telemetry Authority:** Acts as the sole writer for `MEM_TIMES_BUSTED` and `MEM_TIMES_WASTED`, incrementing them upon Jo'on's demise/arrest while partnered with Shion and eliminating double-counting. Also arms `MEM_SHION_DEATH_FLAG = 1` directly upon Jo'on's demise or booking so `SpawnShion.cs` launches `chatSpawned.c` seamlessly if Shion is summoned via cheat after respawn.
      * **Respawn Latch (`9@`):** Locks upon arrest or death, holding telemetry in the Master Heap throughout screen fades and bookings, and resets only after `0256: player defined`, `8118: not dead`, `8741: not busted`, and `03EE: player controllable` are all restored.
  * **Shion Casualty Resolution:**
    * Resolves damager entity: identifies whether damage originated from Jo'on directly, Jo'on's driven vehicle, an explosive weapon held by Jo'on, a Car Smasher punch detonation (`MEM_CAR_SMASH_SIGNAL`), or environmental drowning.
  * Continuously tracks Shion's vehicle occupancy and Jo'on's driver status while alive, distinguishing between safe on-foot disembarkation and catastrophic in-vehicle detonation ejections. Uses integer health checks (`002B: 250 >= health`) to accurately detect true burning wrecks without misclassifying healthy 1000 HP vehicles.
  * Clean On-Foot Unlatch: Stepping out of an undamaged vehicle immediately clears the tracked car handle (`17@ = 0`), vehicle occupancy state (`18@ = 0`), and driver flag (`27@ = 0`), flushing any stale explosion pre-arm states back to `-1`. Streamed-out or naturally despawned parked vehicles are safely ignored rather than falsely assumed to have exploded.
  * Confirmed Weapon Shielding: If `OnCharDamageTracker` records a confirmed firearm, bullet, or melee strike (`12@ != -1` and `12@ != 51`), the death loop skips in-vehicle explosion fallbacks entirely (`22@ = 1`), guaranteeing that on-foot gunfight casualties are never overwritten by car explosion telemetry.
  * Comprehensive vehicular fatality classification:
    * **Riding together and exploding**: `MEM_SHION_DEATH_IN_CAR = 1`, `MEM_SHION_KILLER_IS_JOON = 1` $\rightarrow$ Jo'on driving smoking wreck / unbuckle banter.
    * **Waiting inside car and blown up**: `MEM_SHION_DEATH_IN_CAR = 1`, `MEM_SHION_KILLER_IS_JOON = 0` $\rightarrow$ Trapped in car / ears ringing banter.
    * **On foot outside, car punched via Car Smasher**: `MEM_SHION_DEATH_IN_CAR = 2`, `MEM_SHION_KILLER_IS_JOON = 1` $\rightarrow$ Clocked sedan / fireball punch banter.
    * **On foot outside, car detonated via gunfire/minigun**: `MEM_SHION_DEATH_IN_CAR = 0`, `MEM_SHION_KILLER_IS_JOON = 1` $\rightarrow$ Trigger-happy shooting / shrapnel banter.
    * **On foot outside, world/enemy car explosion**: `MEM_SHION_DEATH_IN_CAR = 0`, `MEM_SHION_KILLER_IS_JOON = 0` $\rightarrow$ Sidewalk heat radiating banter.
    * **On foot outside, run over by Jo'on**: Weapon ID 50, `MEM_SHION_KILLER_IS_JOON = 1` $\rightarrow$ Bones snapping like twigs banter.
  * Writes lethal telemetry to `MEM_SHION_DEATH_FLAG`, `MEM_SHION_KILLER_IS_JOON`, `MEM_SHION_DEATH_WEAPON`, and `MEM_SHION_DEATH_IN_CAR`.
* **`ShionRetaliation.txt` (`Sh_Retal`):**
  * Anti-abuse system active exclusively when player is CJ (`MEM_PLAYER_FORM == 0`).
  * **On-Foot Retaliation**: If CJ punches or shoots Shion on foot, intercepts the damage event via `0EDE`, engages recursion lock `MEM_DMG_RECURSION_LCK`, deals 35 HP recoil damage back to CJ, forces him into a hit-stagger animation (`"hit_front"`), renders sapphire burst coronas, displays priority subtitle (`Y_CJRET`), dissolves Shion via `FX_Warp.c`, and terminates companion daemons.
  * **Vehicular Run-Over Retaliation**: Intercepts vehicular damage when CJ is driving (`00DF`), evaluating vehicle pointers, car damage status (`051B`), and impact damage types (`49` *Rammed*, `50` *Run Over*). If CJ attempts to ram or run Shion over, Shion instantly dissolves with hitodama warp FX (`FX_Warp.c`), CJ's vehicle is immediately set ablaze (`health_to 240` and `0325` fire attachment), and companion daemons are flushed.

### Sustenance, Scavenging & Dining
* **`ShionFood.txt` (`Sh_Food`):**
  * Calculates elapsed in-game hours: `(Days * 24 + CurrentHour) - MEM_LAST_FED_HOURS`.
  * If elapsed >= 48 hours or Shion HP < 950, sets `MEM_SHION_HUNGRY = 1`.
  * **Proximity & Interior Gating:** Tracks `MEM_SHION_HUNGRY` continuously in the background, but gates spoken hunger/injury complaints behind a matching active interior check (`077E` == `09E8`) and a 25m proximity check (`0EE4`) so Shion does not complain while waiting outside or across the map in Stay Put. Indoor on-foot food counter prompts likewise require Shion to share the same interior within 6m.
  * Monitors drive-thrus and restaurant counters. When parked near outdoor fast food locations or standing near indoor counters, presents `[TAB]` prompt.
  * **Drive-Thru Law Enforcement Interception:** Evaluates active pursuit heat (`wanted_level > 0`). If the player has any wanted stars, the drive-thru prompt (`Y_FDRV`) is completely suppressed, `[TAB]` key input is ignored, and prompt latches (`0@`) and hold timers (`8@`) are flushed so the prompt re-arms once heat is lost. Pressing `TAB` outside of pursuit claims Tier 4 priority and launches `foodDiner.c`.
* **`foodDiner.txt` (`Sh_Dine`):**
  * Creates native interactive menu panel with bill options: $1, $2, $5, $10, $20, $50, $100.
  * Freezes player movement, deducts cash, increments `MEM_TIMES_TREATED` and `MEM_TOTAL_CASH_GIVEN`.
  * Plays contextual pre-meal dialogue (varying based on hungry vs wounded). Fades screen to black (750ms), restores Shion's health to 1000 and armour to 500, resets player hunger timer (if >= $20 spent), fades in, plays post-meal dialogue, updates `MEM_LAST_FED_HOURS`, and clears `MEM_SHION_HUNGRY = 0`.
* **`ShionScav.txt` (`Sh_Scav`) & `scavLoot.txt` (`Sh_Loot`):**
  * Activated by pressing `Y + Z` or typing cheat "SCAV".
  * `Sh_Scav` scans an 8m radius for dumpsters (1334, 1372, 3035), street cans (849, 1328, etc.), indoor bins, vending machines, and food carts (1340–1342, 588). Checks vendor presence/death status. Commands Shion to walk to the target and perform search/kick animations, then delegates to `Sh_Loot`.
  * `Sh_Loot` rolls probability tables based on perk allocations. If successful, vending/carts grant immediate health refills (`0223: health_to 176`), reset hunger, and increment `MEM_TIMES_DUMPSTER`. Trash bins roll for food or dropped weapons (shotguns, SMGs, pistols, Molotovs) presented via interactive `[Y/N]` prompt.

### Narrative, Menus & Social Dialogue
* **`ShionChat.txt` (`Y_ShChat`):**
  * Central dialogue router running an ambient timer (90–150s pacing) during peacetime free-roam and sub-missions.
  * Listens for manual conversation prompt via `Y + T`.
  * Evaluates health emergencies (critical health triggers high-priority panic lines) and vehicular overspeed panic (`Y_SDWN` at > 40.0 m/s).
  * **"No Chill Under Heat" Dispatch Priority**: Evaluates active wanted stars (`wanted_level > 0`) immediately after emergency health and speed checks, executing **before** any vehicular driving, cruising, or peacetime sub-mission pools. Completely blocks all chill ambient categories (`chatRadio`, `chatVehicle`, `chatWeather`, `chatZone`, `chatMoney`, `chatInterior`, `chatIdle`, `chatIdleSniper`) while wanted stars are active.
  * **Pursuit & Sub-Mission Routing**:
    * *Free-Roam with Heat*: Routes 100% directly to `chatWanted.c`, eliminating false cruising and radio chat.
    * *Vigilante Sub-Mission under Heat*: Splits 50/50 between Vigilante combat scanner lines (`chatSubMission.c`) and pursuit banter (`chatWanted.c`).
    * *Active Recognized Sub-Missions under Heat*: Splits 50/50 between job distress lines (`chatSubMission.c`) and pursuit chatter (`chatWanted.c`), bypassing peacetime radio/weather pools.
  * **Marine & Aerial Physics Gatekeeper (`Check_Swimming_Or_Falling`)**: Strictly inspects player and companion states for water immersion (`04AD`), active swimming (`0965`), and unassisted on-foot freefall (`0818` with ground clearance > 2.0m, explicitly exempting jetpack flight `0A0C`). Automatically disarms the manual `Y + T` prompt, holds the ambient timer at 0 to avoid immediate trigger spikes upon landing, and blocks out-of-context free-roam scripts (`chatIdle.c`, `chatIdleSniper.c`, `chatMoney.c`, `chatZone.c`, `chatWeather.c`) while explicitly exempting active *Beat the Cock* Triathlon swimming ($Mission_BeatTheCock_Type > 0) so aquatic sub-mission dialogue can be summoned.
  * Evaluates context and dispatches to specialized sub-scripts: `chatWanted.c`, `chatSubMission.c`, `chatZone.c`, `chatRadio.c`, `chatVehicle.c` (strictly partitioned by vehicle category, preventing generic car cruising lines from leaking into boats or planes), `chatWeather.c`, `chatMoney.c`, `chatInterior.c`, `chatIdle.c`, `chatIdleSniper.c`.
* **`chatWeather.txt` (`Sh_Wthr`):**
  * Environmental weather and atmospheric conversation routine arbitrating through Tier 2 Priority Lock (`MEM_PRIORITY_LOCK = 2`).
  * Classifies live weather into 5 distinct atmospheric groups: Rain & Thunderstorms (IDs 8, 16), Clear Skies / Blistering Heatwave (IDs 0, 11, 13, 17, 18), Desert Sandstorms (ID 19), Dense Maritime Fog (ID 9), and Heavy City Smog (IDs 2, 3), split between daytime and nighttime (21:00–05:59).
  * Form-aware delivery: bifurcates lines between Physical Ped (`11@ == 0`) and floating Hitodama spirit form (`11@ == 1`), featuring Shion's spectral indifference to rain, desert heat, and soot while Jo'on exploits her chill as a personal air conditioner or hair shield.
  * **3-Tier Context Sensor**: Distinguishes between On-Foot (`26@ = 0`), Enclosed Cabin with Roof (`26@ = 1`), and Open-Top / Roofless (`26@ = 2`).
  * **Data-Driven Vehicle Roof Architecture**: Completely bypasses broken native `0EFB: is_car_convertible` handling flags (which erroneously flag 13 hardtop tuners/trucks as convertibles while omitting true convertibles). Queries `[VehicleRoofTypes]` in `ShionVehicles.ini`:
    * *Mode 1 (Permanent Open-Top)*: Always roofless (Comet, Bandito, Kart, Mower, etc.).
    * *Mode 2 (Modular Lowriders)*: Open-top by default, inspects tuning slot 7 (`096D`) for installed hardtop/soft-top upgrades (Blade, Savanna).
    * *Mode 3 (Dynamic Spawn Extras)*: Inspects the `"extra1"` frame node via `0E82: does_car_have_part_node`; treats vehicle as enclosed if spawned with a roof, or roofless if spawned open-top.
    * *Default (Unlisted)*: Enclosed cabin (`26@ = 1`).
* **`ShionLore.txt` (`Sh_Lore`):**
  * Milestone progression engine scanning the bits of `MEM_LORE_PROGRESS_BIT` and its overflow `MEM_LORE_PROGRESS_2`.
  * Evaluates non-linear gameplay, combat, financial, and environmental milestones across San Andreas:
    * *Combat & Career Milestones*: Shion firearms kills (Ep 1: 25 kills; Ep 5: 100 kills - "The Drug of Poverty"), Pimping Level 5+ (Ep 2), Burglary deliveries (Ep 14), Paramedic saves (Ep 20), vehicle destruction together (Ep 15), and Grim Pity death-defiance saves (Ep 16).
    * *Environmental & Atmospheric Conditions*: Mount Chiliad altitude on foot (Ep 4), dive bar lingering (Ep 12), gas station pump and tanker dwell (Ep 13), train passenger transit > 45s (Ep 22), late-night Rodeo commercial district walks (Ep 26), and alleyway walks in Idlewood/Doherty (Ep 27).
    * *Financial Thresholds*: Casino table losses >= $10k (Ep 11), high-roller wealth thresholds ($100k at LS Tower in Ep 10; $1M along The Strip in Ep 7; $500k in Ep 25), post-wealth bankruptcies ($0 balance in Ep 23 & 28), and safehouse property portfolios >= $500k (Ep 29).
  * Prompts player `[Y: Listen | N: Busy]`. If accepted, streams `loreTheater.c` passing the unlocked episode index.
* **`loreTheater.txt` (`Sh_Thea`):**
  * Claims Tier 4 lock, executes multi-stage cutscene dialogue scripts for Episodes 0–31, and writes `MEM_LORE_PROGRESS_BIT` (and `MEM_LORE_PROGRESS_2` for Ep 31+) upon clean completion.
  * Aborts gracefully with priority restoration if interrupted by cell phone calls, combat, player death, or water immersion.
* **`loreMenu.txt` (`Sh_LMen`):**
  * Interactive archive browser (`Y_LMTIT`) displaying 4 pages of 8 episodes each.
  * Reads unlocked state from `MEM_LORE_PROGRESS_BIT` (or debug bypass cheat "ALLORE"). Shows requirement tooltips. Selecting an episode preempts ambient chatter via `clear_all_chat.txt` and streams `loreTheater.c` for replay.
* **`Hitlist.txt` (`HitList`, standalone `CLEO\Hitlist.cs`):**
  * Decoupled 2-page native interactive panel (`08D4`) opened by pressing `Y + K` (`ModifierKey` / `HitlistKey` in `cleo\Hitlist.ini`). Works standalone for **CJ, Jo'on, and Shion** on foot or while driving, optionally respecting Yorigami's Tier 4 `MEM_PRIORITY_LOCK` via `0AAA` when `Y_Brain` is installed.
  * Allocates its own 16-byte IPC buffer exposed at script var `0@` (`struct + 0x3C`): `+0` = `HitlistMask` (`int`), `+4` = `ShionMarkerSlot` (`int`, `-1` if none).
  * Allows toggling target priorities across all GTA SA pedestrian factions (`PedTypes 4..31`):
    * *Page 0 (Factions & Law):* Clear All Marks, Cops (`6`), Ballas (`7`), Vagos (`9`), SF Rifa (`10`), Da Nang Boys (`11`), Mafia (`12`), Triads (`13`), Aztecas (`14`), Grove Street (`8`).
    * *Page 1 (Civilians & Special):* Drug Dealers (`17`), Criminals (`20`), Male Civilians (`4`), Female Civilians (`5`), Bums (`21`), Prostitutes (`22`), Medics (`18`), Firefighters (`19`), Extra Gangs (`15 & 16`), Mission Peds (`24..31`, mapped to Bit `24` to prevent sign-bit negatives).
  * Persists `HitlistMask` per save slot (`[Slot_0]`–`[Slot_8]`) in `Hitlist.ini` via `0ED1` floppy save confirmation (`cleo\savedata\Hitlist.ini`, or combined inside `cleo\Hitlist.ini`).
* **`TargetMarked.txt` (`TGT_MRK`, standalone `CLEO\TargetMarked.cs`):**
  * Optional standalone squad targeter managing regular `$PLAYER_GROUP` homies (slots `0..6`), excluding companion Shion (`MEM_SHION_HANDLE` via optional `Y_Brain` lookup) and Special Actors (`290..299`).
  * Reads `'HitList'` via `0AAA`: skips both Shion's published overhead marker slot (`+4`) and its own active marker slot (`:TGT_MRK_DATA +44`) during `0xBA86F0` blip scans, enforcing **Priority 1 Mission/BGA Red Blips > Priority 2 Self-Defense (`0E44` / `051A` against player or live Shion, `051C` against player's vehicle, and wanted cops firing via `02E0`; stale cop hits skipped at 0 stars) > Priority 3 Standalone Hitlist (`+0`)** with a `200ms` `TIMERA` scan throttle and `06BD` LOS checks.
  * **Conditional Hitlist Marker (`:TGT_MRK_DATA +44` / `+48`):** Draws a red `0187` overhead marker on active Hitlist targets when physical Shion is inactive (`MEM_SHION_HANDLE <= 0`) and `ShionMarkerSlot == -1`, clearing it automatically when Shion joins/materializes, Hitlist is cleared, or priority shifts to External/Defense.
  * **Vehicle Boarding, Drive-By & Exit Transitions (`CASE A` & `CASE B`):** Assigns open passenger seats (`0`–`3`) dynamically, applies `CalmPedDM` during boarding/driving, and caches per-slot drive-by targets (`:TGT_MRK_DATA +56..+83` `SlotDrivebyTarget[0..6]` with a `1200ms` refresh clock at `+52`) to issue `0713` on target switches or periodic refreshes. Guards `039E` / `0526` seat locks against active exits (`8E4A`), exits (`0633`) when the leader exits/switches cars or the vehicle is unsafe, halts boarding commands while either the leader or homie is exiting, and cancels pending walking approaches (`0E49` in `800` / `828`) via `0687` while preserving `TASK_COMPLEX_BE_IN_GROUP` and door animations (`801`, `802`, `807`, `811`).
* **`ShionMenu.txt` (`Sh_Menu`):**
  * Safehouse configuration terminal opened by holding `TAB` while inside any of the 32 safehouses (`MEM_SAFEHOUSE_DOOR_ID > 0`). Requires Shion to be in the same interior world, suppressing safehouse entry banners and `[TAB]` terminal prompts if Shion was ordered to Stay Put outside.
  * Page 0 (Arsenal): Launches Safehouse Performance Review (`ShionMem.c`), toggles Combat Resource Mode (`MEM_COMBAT_RES_MODE`), toggles Durgastra Limitless Debt (`MEM_DURGASTRA_FLAG`), toggles Combat Hitodama FX (`MEM_CMBT_HITODAMA_FX`), toggles shot chimes, and bankrupt alerts. Features bidirectional exclusivity: toggling Durgastra ON forces Wallet Drain and snapshots previous mode to `MEM_DURGASTRA_PREV_MODE` (`416`), toggling Durgastra OFF restores previous mode, and manually choosing Gear Swap automatically seals Durgastra.
  * Page 1 (Lifestyle): Toggles Food Runs, Sister Talk episodes, opens Lore Archive (`MEM_LORE_MENU_SIGNAL = 1`), cycles startup character (`StartupPlayerCharacter`), toggles idle smoking, and toggles post-Ep. 18 skydive behavior (`StillChuteAfterEp18`: Hitodama vs Parachute). Writes directly to `Shion.ini`.
* **`ShionMem.txt` (`Sh_Mem`):**
  * Safehouse retrospective conversation. Evaluates 9 career categories using performance telemetry:
    * Law & Casualties: Arrest vs death ratio (`MEM_TIMES_WASTED`, `MEM_TIMES_BUSTED`).
    * Combat Kill Share: Jo'on vs Shion kill ratio (`MEM_JOON_KILLS_W_SHION`, `MEM_SHION_KILLS`).
    * Sustenance: Gourmet treats vs dumpster meals (`MEM_TIMES_TREATED`, `MEM_TIMES_DUMPSTER`).
    * Wheels: Mod garage spending vs wrecked cars (`MEM_MOD_CASH_SPENT`, `MEM_CARS_WRECKED`, `MEM_FAV_CAR_MODEL`).
    * Real Estate: Percentage of the state's $979,000 safehouse budget owned (`Property Budget` stat 15).
    * Finances: Net casino table losses (`MEM_CASINO_LOSSES`) and poverty ratio (`MEM_TIME_BROKE_MIN`).
    * Radio: Most and least favorite stations (`MEM_FAV_RADIO_STAT`, `MEM_WORST_RADIO_STAT`).
    * Odd Jobs: Career effort distribution across Taxi, Paramedic, Firefighter, Vigilante, Pimping, and Burglary.
    * Money Danmaku: Pay-to-win expenditure index (`MEM_DANMAKU_CASH_SPENT`).
* **`ShionSandbox.txt` (`Sh_Sndb`):**
  * Dedicated non-blocking environmental event sensor daemon:
    * Detects rapid Hitodama form swapping (`Y + H` spam) via edge-trigger Heap state tracking.
    * Detects firetruck water cannon sprayed on physical Shion.
    * Detects vehicle sinking into ocean water (`02BF`).
    * Detects swimming in deep water for > 5 seconds.
    * Detects Pay 'n' Spray repair of a heavily damaged car (< 500 HP restored to >= 990 HP).
    * Detects stunt flips (car flips upside down in air and stabilizes continuously on wheels for >= 1.0s).
    * Intercepts punches or vehicular hit-and-runs on innocent, unarmed civilians via `0EDE`.
    * Tracks rapid lethal sprees (5 kills within 7.0s) via damage telemetry.
    * Tracks civilian killing sprees: samples engine Stat 121 (`People you've wasted`), runs radial corpse sweeps (`0EA7`) to subtract Ballas, rival gangs (PedTypes 7–16), Cops (PedType 6), dealers, and armed hostiles, triggering when 5 unarmed innocent bystanders are killed within 8.0s.
    * Tracks the player's last driven vehicle (`0@`) and gates `MEM_CARS_WRECKED` destruction dialogue behind a 15-second pending-explosion watcher (`16@`), holding commentary while a vehicle is burning (`0495`), upside down (`01F4`), or below 250 HP until `0119: car wrecked` confirms actual detonation within 100m (canceling if repaired, sunk, or swapped into a new ride).
    * Catches Car Smasher vehicle punch explosions (`MEM_CAR_SMASH_SIGNAL`).
    * Catches cash flex events (`MEM_FLEX_SIGNAL`).
    * Dispatches detected event IDs asynchronously to `chatSandbox.c` without stalling the 100ms sensory detection loop.
* **`chatSandbox.txt` (`Sh_SndC`):**
  * Vocal dialogue dispatcher for all sandbox and environmental events streamed by `ShionSandbox.cs` via `0A92`.
  * Claims Tier 3 Priority Lock (`MEM_PRIORITY_LOCK = 3`), preempting low-tier ambient chat while yielding to Tier 4 Theater.
  * Form-aware execution: bifurcates lines between Physical Ped (`11@ == 0`) and Hitodama spirit (`11@ == 1`) across sinking, deep swimming, hydraulics, vehicle wrecks, car smasher punches, pedestrian run-overs, and cash flexing.
  * Features solo Shion deadpan reactions for Jo'on's civilian killing sprees (Mode 13) where Jo'on stays completely silent, preempting pursuit chatter (`Sh_Star`) at Tier 3.
  * Features dedicated abort watchdogs checking cutscenes, screen fades, player death, and companion dismissal during multi-stage dialogues.
* **`ShionFriendlyFire.txt` (`Sh_FF`):**
  * Non-blocking background sensory daemon monitoring player-inflicted companion damage and camera snapshots.
  * Intercepts incoming damage on Shion from Jo'on via `OnCharDamageFF` (`0EDE`), mapping explosive munitions (`35`, `36`, `39`, `40`) to current weapons or category fallbacks.
  * Runs continuous viewfinder aim and snapshot detection on physical Shion (`04C5`) and Hitodama spirit form (`00C2` frustum scan on `MEM_HITODAMA_X/Y/Z`), tracking camera shutter pulses and ammo baselines.
  * Gated behind `MEM_PRIORITY_LOCK < 4` and an internal 3500ms debounce timer (`1@`). Dispatches damage type (`12@`) to `chatFriendlyFire.c` via `0A92` without stalling loop execution.
* **`chatFriendlyFire.txt` (`Sh_FFC`):**
  * Ephemeral dialogue vocalizer streamed by `ShionFriendlyFire.c` on companion damage or photo events.
  * Claims Tier 3 Priority Lock (`MEM_PRIORITY_LOCK = 3`), purging ambient free-roam conversations via `clear_ambient.txt`.
  * Executes an 800ms flinch pause on physical weapon impacts before delivering contextual complaints across 35+ weapon categories, distinct Hitodama photography lines (`443`), and physical ped portrait complaints (`43`).
  * Features dedicated abort watchdogs checking cutscenes, screen fades, player death, and character reverts, resetting `MEM_PRIORITY_LOCK = 0` on completion.
* **`chatDismiss.txt` (`Sh_Dism`):**
  * Governs dialogue delivery and post-dismissal ambient life when Shion is dismissed on foot via `Entourage.c`.
  * Immediately applies the shared Zero-Panic Decision Maker (`MEM_SHION_DM`) and locks passive temperament attributes (`actions_uninterupted_by_weapon_fire 1`, `maintain_position_when_attacked 1`, `attack_rate 0`).
  * Priority Arbitration: Gated strictly behind Tier 4 Master Theater (`>= 4`), preventing combat audio locks from killing dismissal dialogue.
  * Claims Tier 2 Priority Lock, launches `ShionFriendlyFire.c`, and plays quick-dismiss easter eggs or randomized banter lines (`Y_DS*`).
  * On dialogue completion, releases Priority Lock, clears stay-put, and commands ambient walking paths (`05DE`).
  * Runs a stalker proximity watchdog (speaks up to 3 complaints via `Y_STK*` if Jo'on tails her within 3m on foot), rejects re-recruitment attempts via `G` (`Y_NORE*`), cleans up actor reference on distance (> 60m) or 60s timeout, and routes death telemetry to `chatFollow.c` if killed.
* **`chatSpawned.txt` (`Sh_Spwn`):**
  * Streamed by `SpawnShion.cs` immediately upon companion ped materialization if `MEM_SHION_DEATH_FLAG == 1`.
  * Claims Tier 3 Priority Lock, consumes and resets `MEM_SHION_DEATH_FLAG = 0`, and arbitrates between Jo'on casualty lines and Shion solo death complaints.
  * **Master Casualty Arbitration Hierarchy:**
    * **Jo'on Casualty Branch (`MEM_JOON_DEATH_STATE > 0`):** Takes top priority, consuming and clearing `MEM_JOON_DEATH_STATE` back to `0`:
      * **Busted Branch (`MEM_JOON_DEATH_STATE == 2`):** Distinguishes between High Heat (5–6 Stars / army and SWAT lockdown) and Low-to-Mid Heat (1–4 Stars / precinct curb waiting, confiscated firearms, and lost bail money). Incorporates chronology checks via `MEM_SHION_DIED_FIRST` and `MEM_SHION_KILLER_IS_JOON` (e.g. Jo'on folding immediately after taking Shion out).
      * **Wasted Branch (`MEM_JOON_DEATH_STATE == 1`):** Evaluates Jo'on's fatal cause (`MEM_JOON_DEATH_WEAPON`) across Gunfire (IDs 22–34, 38), Explosions / Car Detonations (IDs 16, 35, 36, 39, 51), Vehicular Run-Overs (IDs 49, 50), Melee Beatdowns (IDs 0–15), Drowning (ID 53), and Generic Falls / Hospital Waking (-1, 54), plus chronological lines when Jo'on killed Shion first and wiped out seconds later.
    * **Solo Shion Death Branch (`MEM_JOON_DEATH_STATE == 0`):** Delivers weapon-specific post-death complaints across 17 damage categories.
    * Contextual explosion routing: for vehicle detonations (Weapon ID 51), evaluates `MEM_SHION_DEATH_IN_CAR` to voice distinct complaints for being trapped inside an exploding wreck (`1`), getting caught in Jo'on's *Car Smasher* punch detonation (`2`), or being caught in Jo'on's gunfire detonation (`0`).
* **`chatReunion.txt` (`Sh_Reun`):**
  * Streamed when approaching an ambient loitering Shion at a hangout spot and pressing `Y` to recruit her into the party (`MEM_PRIORITY_LOCK = 4`).
  * **Master Casualty Arbitration Hierarchy:**
    1. **Jo'on Casualty Branch (`MEM_JOON_DEATH_STATE > 0`):** Preempts all solo Shion lines, consuming and clearing both `MEM_JOON_DEATH_STATE` and `MEM_SHION_DEATH_FLAG` back to `0`:
       * **Busted Branch (`MEM_JOON_DEATH_STATE == 2`):** Evaluates preserved wanted stars (`MEM_JOON_BUSTED_STARS`), where Jo'on complains about the insulting cheapness of the city's fines across 3 brackets: Low Heat ($100–$200 fines at 1–2 stars), Mid Heat ($400–$600 fines at 3–4 stars), and High Heat ($900–$1,500 fines at 5–6 stars).
       * **Wasted Branch (`MEM_JOON_DEATH_STATE == 1`):** Resolves Jo'on's fatal cause across 6 ambiguous categories: Gunfire / Shootouts (IDs 22–34, 38), Explosive Blasts (IDs 16, 35, 36, 39, 51), Melee / Beatdowns (IDs 0–15), Vehicular Run-Overs (IDs 49, 50), Drowning (ID 53), and Generic / Falls / Hospital Waking (-1, 54).
       * **Three-Way Chronology Sub-Branching:** Both Busted and Wasted branches evaluate `MEM_SHION_DIED_FIRST` and `MEM_SHION_KILLER_IS_JOON`:
         * *Sub-branch A (`MEM_SHION_DIED_FIRST == 0`):* Shion was alive, watched Jo'on go down, and haggles for food after waiting at the curb/morgue.
         * *Sub-branch B (`MEM_SHION_DIED_FIRST == 1`, `Killer == 0`):* Shion was killed earlier by enemies/world; both ended up wiped out.
         * *Sub-branch C (`MEM_SHION_DIED_FIRST == 1`, `Killer == 1`):* Jo'on killed Shion first and folded/got busted immediately afterward trying to fight alone.
    2. **Solo Shion Death Branch (`MEM_SHION_DEATH_FLAG == 1`):** Active strictly when Jo'on survived without dying or getting arrested; delivers the full suite of weapon-specific post-death grievance dialogues (including 3-way explosion routing via `MEM_SHION_DEATH_IN_CAR`).
    3. **Peacetime Free-Roam Exchanges:** If neither sister died or got arrested, rolls between 6 randomized peacetime reunion dialogues (`Y_RN0`–`Y_RN5`).
  * Signals `MEM_REUNION_SIGNAL = 1` and releases Tier 4 priority lock upon completion.
* **`ShionDebug.txt` (`Sh_Dbg`):**
  * Centralized quality assurance and testing harness gated behind `[Debug] DebugMode = 1` in `Shion.ini`. Automatically terminates on boot if disabled, ensuring zero testing cheats can conflict during regular gameplay.
  * Summoned in-game via cheat `SHDBG`, running an interactive native panel (`08D4`) strictly controlled via `[SPACE]` (Select) and `[ENTER]` (Cancel/Back), with full actor motion locking (`04D7`) while browsing.
  * Features direct cheat and menu actions:
    * `KILLPOOR`: Strips Shion to 5 HP and 0 Armour across ped and Hitodama forms.
    * `HUNGRY` / `FOOD`: Rewinds `MEM_LAST_FED_HOURS` by 48 hours and asserts `MEM_SHION_HUNGRY = 1` to trigger starvation.
    * `INJURED`: Drops physical Shion to 500 HP and strips armour to test wounded state reactions.
    * `LORE`: Signals `MEM_LORE_MENU_SIGNAL = 1` to open the Sister Talk Archive on demand.
    * `KILLTHEPOOR`: Spawns an aggressive assassin ped equipped with Jo'on's current weapon, monitored by an active thread watchdog that destroys the assassin once Shion dies.
    * `TRIGGERCHAT`: Interactive submenu to stream all chat scripts directly on demand.
* **`chatWanted.txt` (`Sh_Star`):**
  * Context-aware pursuit dialogue router evaluating wanted stars (1–6).
  * **Sensor-First Architecture:** Eliminates "phantom" references by scanning the physical 3D world before rolling dialogue. Uses explicit `0029: >=` boundary opcodes and tuned physical scan radii to ensure threats are immediately visible:
    * *Sensor 1 (Police Bikes)*: 35m radius for active HPV-1000s (`523`) with live drivers (ground-only).
    * *Sensor 2 (Police / News Helicopters)*: 100m 3D radius for Mavericks (`497`) and News Choppers (`488`) at $\ge 3$ Stars.
    * *Sensor 3 (Forward Roadblocks)*: 30m radius, 40m ahead for stopped/parked police cruisers at $\ge 2$ Stars (driving ground vehicles).
    * *Sensor 4 (Rhino Tanks)*: 50m radius for enemy Rhinos (`432`) at 6 Stars (ground/foot-only).
  * **Special Vehicle Archetypes Interception**: Evaluated immediately after physical sensors, overriding generic sedan dialogue with 8 bespoke vehicle-specific pursuits:
    * *Archetype 1 (Rhino Tank 432)*
    * *Archetype 2 (Crushers 444, 556, 557, 406)*
    * *Archetype 3 (Heavy Battering Rams 515, 514, 403, 431, 437, 408, 524)*
    * *Archetype 4 (High-Pressure Water Cannons 407, 544, 601)*
    * *Archetype 5 (Attack Gunships 425, 520)*
    * *Archetype 6 (Vortex Hovercraft 539)*
    * *Archetype 7 (Snail Disasters 457, 572, 574, 531, 583, 485)*
    * *Archetype 8 (Mr. Whoopee 423)*
    * *Archetype 9 (Bicycles 481, 509, 510)*
  * **Multi-Modal Transit & Cabin Matrix (`26@`)**: Dual-validates open-air vehicles via `047A: driving_bike` and `0E12: get_vehicle subclass_to` (Subclasses 7 = Motorbike, 8 = Bicycle, 2 = Quad), strictly isolating motorcycle dialogue across all star tiers (e.g. leaning into turns instead of slamming doors, clipping rear wheels instead of smashing bumpers, and illuminating heads instead of car roofs).
  * **Mid-Speech Abort:** Immediately terminates banter and releases Priority Lock if stars are cleared via Pay 'n' Spray or bribes mid-sentence.
* **`chatFollow.txt` (`Sh_FolC`):**
  * Dedicated vocal dispatcher for Jo'on and Shion governing movement commands, vehicle transit, Hitodama carjack banter, Perfect Possession place-swap barks, post-Ep. 18 canopy Hitodama quips, and immediate on-scene death reactions across 13 operational modes (`0`–`12`).
  * **Casualty & Null-Handle Guards:** Validates `$PLAYER_ACTOR` existence (`056D`) and living/unbusted status (`0118`/`0741`) on entry, and nests Mode 0's `0EE4` distance check strictly inside `0019` and `056D` guards outside `if and` so destroyed or zeroed Shion handles during fatal frames cannot trigger null-pointer crashes (`0x00000014`).
  * **Passive Non-Locking Command Barks (Modes 0, 1, 4, 5, 6, 7, 8)**: Tactical order and seat-cycling lines are treated as low-priority quips. They never write to `MEM_PRIORITY_LOCK`, ensuring that rapid command toggles (e.g., calling Shion into a car with `G` and immediately pressing `H` to hold) cannot leave a dirty lock behind if a previous thread is terminated via `0ABA`.
  * **Zero Dialogue Trampling**: All command modes check `MEM_PRIORITY_LOCK > 0` on entry and self-terminate silently (`0A93`) without playing sound or clearing on-screen text (`03EB`) if any higher-tier conversation (smoking, ambient chat, weather, radio, or cutscenes) is active. Companion actions execute mechanically in silence during active chatter.
  * **Tier 3 Reaction Integrity (Modes 2 & 3)**: Companion loss (> 130m away, Mode 2) and immediate death reactions (Mode 3) claim Tier 3 priority lock (`MEM_PRIORITY_LOCK = 3`), preempting ambient free-roam conversations while safely yielding to Tier 4 Master Theater events.
  * **Spatial & Safehouse Environmental Awareness (Modes 0, 1, 8)**:
    * Dynamically branches dialogue across 3 distinct spatial layers using active interior `27@` (`077E`) and registered safehouse index `29@` (`MEM_SAFEHOUSE_DOOR_ID`):
      * **Player Safehouses (`29@ > 0`)**: Jo'on acts like a relaxed, proud property owner under her own roof.
      * **General Interiors (`27@ > 0`, `29@ == 0`)**: Universal architecture-agnostic barks suitable for any public interior, shop, casino, club, or warehouse floor (doors, doorways, walls, corners, floors, rooms).
      * **Exterior Roaming (`27@ == 0`)**: Preserves the full outdoor suites, including long-distance street shouts, curb guarding, and on-foot injury/hunger status checks.
  * Features granular contextual death reaction trees and 2-stage reactive monologues when Jo'on is the killer, Hitodama Carjack launch commands (Mode 9) and Shion's post-ejection complaints (Mode 10, yielding only to Tier 4 locks), Perfect Possession place-swap barks (Mode 11, non-locking lines bifurcated across combat/pursuit, driver-seat swaps, passenger-seat holds, and peacetime on-foot swaps), plus Priority 3 canopy-altitude auto-Hitodama lines (Mode 12, preempting ambient Tiers 1–2 while yielding to Priority 3+ and Tier 4).
* **`JoonSmoke.txt` (`Y_Smk`):**
  * Non-blocking background mechanic managing Jo'on's physical smoking animations, cigarette visual attachments, and nicotine addiction clock.
  * Auto-triggers smoking after 10s of idle hands or on demand via `F11` (deducting configured `$1` cost). Attaches secondary bone animation (`"SMKCIG_PRTL"` in `"GANGS"` on Bone 6) via an off-map `3027` dummy task anchor allowing continuous movement/steering, loads the standalone slim cigarette (`YoriModels\cigar_peds.dff` & `cigar_peds.txd`, from **Artem.1.9.9.6**'s *Busy Pedestrians*) post-fade via CLEO+ `0F00` (unloading via `0F01` on form exit) to render on right hand Bone 25 via `0F02` + `0E37` (with automatic `0E2E` fallback to `3027` if missing), and schedules mouth exhale particle `"EXHALE"`.
  * Dispatches dialogue asynchronously via `0A92: create_custom_thread "Shion\Chat\chatSmoke.c"` across three modes: Mode 0 (Active Smoking Banter), Mode 1 (Withdrawal Complaint), or Mode 2 (Broke F11 Bark), never freezing the 50ms engine monitoring loop. Active smoking banter requires Shion to be recruited (`MEM_SHION_RECRUITED == 1`) and either in Hitodama form (`-1`) or a live physical ped in the matching active interior (`077E` == `09E8`) within `6.0` meters (`050A`).
  * **Split Cancellation & Dialogue Preservation (`26@`):** Separates non-combat movement interruptions (running, sprinting, jumping, car entry/exit, driving off, water, manual `F11`, or completing the 6.5s cycle) from hard/combat aborts (brawling, aiming/firing, phone calls, cutscenes, fading, death, burglary/missions, `MEM_PRIORITY_LOCK > 1`, or switching off Jo'on). Non-combat interruptions delete the cigarette prop (`0E2F`) and restore Jo'on's weapon (`4@`) while keeping `26@ = 0` so active `"Y_SmkC"` banter finishes naturally; hard/combat aborts set `26@ = 1` to kill `"Y_SmkC"` and clear Tier 1 lock. A post-smoke Tier 1 watchdog (`MEM_PRIORITY_LOCK == 1`) in `JoonSmoke_MainLoop` also cuts off leftover banter if combat, a phone call, mission, cutscene, or despawn occurs after dropping the cigarette.
  * **Spontaneous Nicotine Withdrawal Engine:** Tracks time since last smoke (`18@`). Exceeding 150 seconds without smoking checks session caps (`MaxWithdrawalComplaints`) and cooldowns (`WithdrawalCooldownSeconds`), delegating the multi-stage dialogue to `chatSmoke.c` without stalling hand tracking or input detection.
  * **Law Enforcement & Mission Pacification:** Clamps the withdrawal accumulator (`18@`) to zero and enforces a 15-second cooldown buffer while on missions or holding active wanted stars (`010F: wanted_level > 0`).
* **`chatSmoke.txt` (`Y_SmkC`):**
  * Ephemeral vocalizer thread handling all subtitles, audio chimes, and pacing for Jo'on's smoking and nicotine withdrawal episodes.
  * **Mode 0 (Active Smoking Banter):** Claims Tier 1 Priority (`MEM_PRIORITY_LOCK = 1`), re-validating Shion's recruitment, matching active interior (`077E` == `09E8`), and `6.0m` 3D proximity (`050A`) via `:Check_Shion_Near_For_Smoke` after the `1200ms` startup delay before timing Shion's opening complaint and Jo'on's retort at `4200ms` (form-aware across Hitodama and physical ped).
  * **Mode 1 (Withdrawal Episodes):** Claims Tier 2 Priority (`MEM_PRIORITY_LOCK = 2`), evaluating Shion's recruitment, matching interior, and `8.0m` 3D proximity via `:Check_Shion_Near_For_Smoke` to choose between randomized 3-stage sister debates and solo Jo'on headache monologues, with dedicated abort watchdogs checking combat, wanted stars, phone calls, missions, and cutscenes between lines.
  * **Mode 2 (Broke F11 Attempt Bark):** Claims Tier 1 Priority, delivering Jo'on's vocal outrage (`Y_SMKBK`) over not having a dollar for a smoke before releasing the lock.

---

## 5. Yorigami Prestige Perks

```
                                  +-------------------+
                                  |    Menu.cs (UI)   |
                                  +---------+---------+
                                            |
         +----------------------------------+----------------------------------+
         |                                                                     |
+--------v--------+                                                   +--------v--------+
|  Jo'on: Wealth  |                                                   |Shion: Misfortune|
| Bling / Smasher |                                                   | Resonance / Pity|
| Taxi Extortion  |                                                   | Traffic / Air   |
| Drip Worship    |                                                   | Misfortune Aura |
| Shakedown / Mark|                                                   | Debt Detonation |
| Fever / Danmaku |                                                   | Misery (Voodoo) |
+-----------------+                                                   +-----------------+
```

### Allocation & Progression UI (`Menu.txt` / `Y_Menu`)
* Bounded to `Y + M`. Provides interactive menu panels for point distribution.
* **Hub Interface:** Routes to Jo'on Extravagance, Shion Misfortune, Yorigami Contract, Mod Preferences, and Respec.
* **Interactive Tooltips & Tutorials:**
  * *Dynamic Tooltips:* Scrolling over any perk row automatically samples `YorigamiPerks.ini` to display live stat bonuses, milestones, and soft/hard cap ceilings in the top-left text box.
  * *Gameplay Tutorials (`Space` / `Sprint`):* Pressing `Space` over any allocated perk in the Jo'on or Shion menus displays a dedicated tutorial help box explaining practical in-game activation, required inputs, and combat mechanics (e.g., aiming + `G` recruitment for Drip Worship, `Y + G` toggle for Money Danmaku, pursuit conditions for Traffic Hex).
* **Stepping Logic:** Normal tap adjusts by ±1. Holding `Shift` adjusts by ±10. Holding `Ctrl` adjusts by ±100. Holding `Shift + Ctrl` for 2.5s dumps or refunds all points.
* **Perk Caps:** Queries dynamic caps from `YorigamiPerks.ini`. If a perk has reached its cap, further increments are rejected with an error buzzer.
* **Yorigami Contract:** Grants an instant loan of configurable points (`ContractPoints`, default 100) in exchange for equivalent negative debt (`Points * CashPerPoint`, default -$1,000,000). Writes to `MEM_CONTRACT_ESCROW` to prevent double-dipping on wallet spending.
* **Respec:** Resets all 16 perk allocations to 0 and refunds all points back to `MEM_AVAIL_POINTS` without clearing current debt.

### Jo'on: Wealth Perks
* **`Bling.txt` (`Y_BLING`):**
  * *Jo'on's Bling (`MEM_ALLOC_JOONBLING`):* Adds scaled melee damage (`Points * BonusDamagePerPoint`, soft-capped by `MaxDamageCap`) to fists and brass knuckles. In Jo'on mode, targeting a ped (> 1.5m, <= 50m) and attacking executes a high-speed 3D dash ("Zippity Zap") with golden afterimage coronas and particle trails, granting temporary bulletproof graze immunity (`FX_JoonGraze.c`). In Shion mode, executes an ethereal remote punch.
    * **Target Entity Type Safety Guard:** Reads the targeted entity pointer from `CPlayerPed + 0x71C` (`m_pTargetedObject`) and evaluates its entity type via `0E13` before executing `0AD2`. Requires strictly `ENTITY_TYPE_PED` (Type 3) to proc, completely filtering out script-targetable mission objects (such as the counterfeit chip machines in *"You've Had Your Chips"*, explosive barrels, or mission props) and preventing memory dereference crashes.
  * *Car Smasher (`MEM_ALLOC_SMASHER`):* Punches deal scaled damage to vehicles (`Points * BonusDamage * CarDamageMultiplier`). If car HP drops <= 0, grants blast immunity (if points >= `BlastShieldUnlockPoints`), unhooks damage callbacks to protect the stack, detonates the vehicle, and writes `MEM_CAR_SMASH_SIGNAL = 1`.
  * *Fist-Lock:* Forces unarmed/knuckles during combat approach, breaking out instantly on mouse wheel scroll.
* **`Excavator.txt` (`Y_CRASH`):**
  * *Synergy Unlock & Dual-Perk 40-Cap Scaling:* Inherent martial ability unlocked automatically when both `MEM_ALLOC_JOONBLING` (`36`) and `MEM_ALLOC_SMASHER` (`40`) reach 10+ points each, requiring zero extra perk slots. Scales effective power based on `min(Bling, Smasher)` from Rank 10 up to the 40-point soft-cap ceiling.
  * *Shion Inherent High Jump & Airborne Fall Immunity:* While playing as Shion (`MEM_PLAYER_FORM == 2`), she inherently possesses Collision Proof fall damage immunity (`CP 1`, preserving `FP 1`) whenever airborne plus a 400ms landing grace window. Jumping while strictly unarmed or holding brass knuckles (`weapon <= 1`) executes a smooth `0E32` parabolic high jump (`ShionJumpVelocity = 16.0`), temporarily locks weapon scrolling (`0992: 0`), and launches `FX_ShionJumpHito.c`.
  * *Mid-Air Aerial Tag-Dive:* If Shion is descending past the jump apex (`vz <= -2.0` and `height >= MinFallHeight`) or in deep freefall, pressing `LMB` sets `MEM_TAG_SWITCH_REQ = 1`. `Joon.cs` intercepts the request mid-air, preserves weapon stashes, plays `FX_SwitchBurst.c 1`, silently rebuilds the Jo'on model without banner spam, and hands off to `Excavator.txt` to execute the cratering meteor dive.
  * *Jo'on & CJ Direct Fall Trigger:* When playing as Jo'on (`1`) or CJ (`0`), Excavator triggers on fresh `LMB` / Fire during helpless freefall (`TASK 277`, `"FALL_SKYDIVE"`, or `TASK 241`/`240` with `vz <= -9.5` and `height >= MinFallHeight`).
  * *Parachute Arbitration (`StripParachute`):* Reads live `[Excavator] StripParachute` from `YorigamiPerks.ini` (toggled via Mod Preferences Row 9). When `1`, strips weapon `46` upon entering freefall, forces fists, and restores weapon scrolling so native `PLCHUTE` cannot auto-kill on ground impact; when `0`, yields completely to native parachute deployment and glides.
  * *Ledge & Gensokyo Flight Safety:* Aborts high-jump Hitodama form, restores full opacity (`alpha 255`), disarms the landing stumble latch (`8@ = 0`), and locks the jump latch (`3@ = 2`) whenever grabbing, hanging from, climbing, or vaulting a ledge (`0A29`, `TASK 254`, `267`, `CLIMB_idle`, `CLIMB_Pull`, `CLIMB_Stand`, `CLIMB_Stand_finish`, `CLIMB_jump`, `CLIMB_jump_B`) across both airborne and surface-finish frames so `"FALL_LAND"` never leaks onto wall tops (while still arming normally if dropping off a tall ledge afterward). Aborts mid-dive (`@Dive_Flight_Abort`) with zero explosion if entering Flight Mode (`TAB` / `"FLYING"` / `"FLYING2"`), restoring temporary proofs once flight ends on the ground.
  * *Precise SFW Dive & Guaranteed Car Crush:* Drives a framerate-normalized downward descent (`DiveSpeed = -180.0`) with street-level deceleration and a water-entry abort. Touchdown triggers a native explosion (`0948` type `0`), `shake_camera 200`, and a tight Sunken Fossil World shockwave (`BaseRadius = 2.0`, `RadiusPerPoint = 0.2`, max `10.0m`; `BaseDamage = 50`, `DamagePerPoint = 5`, max `250` ped damage) with a `10x` vehicle multiplier that delivers `1,000` to `2,500` damage to guarantee instant destruction of the vehicle landed upon.
  * *One-Shot Feet-First Landing Stumble (`"FALL_LAND"`):* Uses one-shot latch `8@` (`0` = idle, `1` = stumbled, `2` = high fall armed) paired with `0ms` polling during Shion high falls (`0@ == 2` and `8@ == 2`). Across both Excavator Meteor Dive touchdowns (`:Dive_Impact` / `:Dive_Grace_Loop`, holding `CP 1` up to `1500ms` if still airborne over exploded cars or slopes) and Shion's un-dived high-altitude drops, immediately flushes fall-collapse tasks (`207`, `208`, `209`, `"FALL_collapse"`) via `0792` and plays `"FALL_LAND"` (`0812`) once on touchdown, preventing belly-flop recoveries, delayed double animations, and repeated-`0812` animation-pool crashes.
* **`Danmaku.txt` (`Y_Danm`):**
  * Toggled via `Y + G` (`MEM_DANMAKU_TOGGLE`).
  * Intercepts char and vehicle damage via `0EDE` and `0EDF`.
  * Verifies shooter is Jo'on or armed companion Shion using a firearm (IDs 22–38).
  * Deducts cash cost per bullet ($100 default) from player wallet, logs `MEM_DANMAKU_CASH_SPENT`, vaporizes enemy body armor on impact, applies bonus damage, deals 4x damage against vehicles, and creates golden impact sparks.
* **`Fever.txt` (`Y_Fever`):**
  * Activated via `Y + C` on a dynamic cooldown (60s down to 20s based on points).
  * **Cooldown Expiration Notifier:** Monitors active cooldown completion and immediately triggers a Style 5 on-screen alert (`~y~PESTILENCE FEVER~n~~g~READY`) and notification chime (`1058`) the frame the timer reaches zero. Conditioned on active point allocation (`2@ > 0`), screen fade stability (`816B`), and INI configuration flags (`ShowFeverMessage`, `PlayFeverSound`).
  * Affects pedestrians within an expanding radius (15m to 35m).
  * Forces all non-gang/non-story peds to drop cash pickups (base $60 up to $300, doubled for businessmen and dealers), attach golden glitter particles, and flee in financial ruin (`05DD: flee_from_actor`).
* **`Shakedown.txt` (`Y_Shake`):**
  * Aim at a ped on foot within 2.8m and press `Y`.
  * Forces both actors into robber/victim animations (`"ROB_Loop_Threat"` / `"SHP_Rob_React"`).
  * Extorts base cash ($150–$400) + scaled bonus per point, plus archetype bonuses (Dealer +$2000, Rich +$1200, Criminal +$800).
  * Calculates resistance rolls based on perk points. If target folds: drops cash pickups, awards respect if rival gang, forces gang members to drop their weapons as physical pickups, and makes target flee. If target resists: target draws weapons and attacks, placing an active bounty on their head.
* **`Mark.txt` (`Y_Mark`):**
  * Periodically spawns High-Roller Marks in free-roam outdoors (every 45–180s).
  * Selects an ambient pedestrian, creates a gold radar blip with a 3D overhead target arrow (`radar_mode 3`), and stores handle in `MEM_ACTIVE_MARK`.
  * Extorting or eliminating the mark before escape timeout (60s) awards jackpot cash ($2,500 to $10,000) and bonus respect.
* **`Entourage.txt` (`Y_TROOP`):**
  * Unlocks 7-slot group capacity.
  * Aim at ped and press `G`: rolls recruitment probability based on Drip Worship points. Can charm civilians (up to 90%), drug dealers (unlocked at 25 pts, up to 70%), and rival gang members (unlocked at 60 pts, up to 50%). Converts loyalties to Grove Street, equips with 9mm pistol if unarmed, and adds to group. Cops are immune.
  * Aim at follower and press `N`: dismisses follower, returning them to ambient wander. Special handling for Shion immediately ungroups her, updates `MEM_SHION_RECRUITED = 0`, `MEM_INTENTIONAL_DISM = 1`, and `MEM_SHION_STANCE = 0`, terminates all follower/combat worker daemons (`Sh_Flw`, `Sh_Ctrl`, `Sh_Cmbt`, `Sh_Sync`, `Sh_Chut`, `Sh_Pimp`, `Sh_Burg`, `Sh_RedM`, `Sh_FF`), clears stale priority audio locks (< Tier 4), installs the shared Zero-Panic Decision Maker (`MEM_SHION_DM`) **before** stripping her weapon to prevent unarmed-aim flinches in Hostile mode, zeroes combat aggression parameters, freezes her in place facing Jo'on, and streams `chatDismiss.c`.	
* **`Lifestyle.txt` (`Y_Life`):**
  * *Taxi Extortion (`MEM_ALLOC_TAXIEXT`):* Intercepts taxi mission fares, awarding `Points * BonusPercentPerPoint` extra extortion cut on every drop-off.
  * *Drip Worship (`MEM_ALLOC_DRIPWORSHIP`):* Injects calculated points directly into native memory address `12030948` (Sex Appeal stat), scaling up to 1000 (100% full bar).
  * *Midas Magnet (`MEM_ALLOC_MIDAS`):* Scans the native pickup pool (`0x9788C0` to `0x97D620`, step 32 bytes) for natural cash drops (Type 8). Vacuums pickups within dynamic radius (8m to 35m) directly to CJ's wallet, applies bonus cash multiplier, destroys the pickup, and spawns golden glitter. Excludes scripted mission pickups (Type 19).

### Shion: Misfortune Perks
* **`Misfortune.txt` (`Y_Misfortune`):**
  * *Shion Resonance (`MEM_ALLOC_RESONANCE`):* If allocated >= 5 points and player cash is $0 (or in debt), holding a 1-star wanted level on foot while strictly unarmed or holding brass knuckles (weapon ID `<= 1`) for 6 seconds causes police to lose interest and clears the wanted level (`"TOO BROKE TO PURSUE"`). Drawing any other weapon immediately resets the 6-second timer.
    * **Active Pursuit Pacification Protocol (`@Pacify_Nearby_Cops`):** Upon activation, momentarily pulses `01F7: set_player ignored_by_cops` to purge player threat registers from the police dispatch scanner, then sweeps a 65m radial zone around the player for law enforcement (`PedType 6`).
    * **Vehicle Cruisers:** Switches squad cars to normal driving behavior (`00A9`) and immediately silences sirens (`0397: enable_car siren 0`).
    * **Foot Officers:** Clears primary and secondary tasks (`0792`, `0E96`, `0E97`), aborting active firearm aiming, pursuit sprints, and arrest attempts, then assigns ambient patrol navigation (`05DE: AS_actor walk_around_ped_path`).
  * *Misfortune Aura (`MEM_ALLOC_MISFORTUNE`):* Scans hostiles within 25m on a configurable pacing interval (`[ShionMisfortune] ScanIntervalSeconds`, default 5s, stored in `8@`), excluding mission Special Actors (`290..299`). Rolls probability for physical stumble/knockdown animations or weapon jams.
    * **Law Enforcement Combat Decoupling:** In peacetime (`wanted_level == 0`), cops (`PedType 6`) are excluded from firing/fighting checks (Check 1) and historical damage memory via `051A` (Check 2), relying strictly on active pursuit stars (Check 3).
    * **Mission-Scripted Enemy Preservation (Check 5):** Detects mission combatants targeting the player/Shion or running combat/cover tasks (`1034`, `1000..1029`, `0E46`). Clears `stay_put` (`0638`), `kinda_stay_in_same_place` (`085B`), and `crouch` (`04EB`) locks before interrupting tasks, and preserves post-recovery retaliation (`18@ = 1` for player, `18@ = 2` for Shion, including `AS_pack` `244` and armed/flinching `Mission1` goons) while guarding third-party targets (`3@`).
    * **Retaliation Suppression:** After recovering from a stumble or weapon jam, cops are filtered out of the kill-target check (`0E44`), guaranteeing `05E2: kill_actor $PLAYER_ACTOR` is never assigned to them.
    * **Hitodama Handle Safety:** Guards `051A` and `8118` retaliation checks on Shion (`20@`) behind `20@ > 0` and `056D` outside `if and` blocks so Hitodama form (`-1`) cannot cause non-short-circuiting crash dereferences.
* **`Pursuit.txt` (`Y_Pursuit`):**
  * *Police Bribe:* Type "BRIBE" to clear 1 wanted star for cash ($20,000 default), incrementing `MEM_BRIBES_PAID`.
  * *Traffic Hex (`MEM_ALLOC_TRAFFICHEX`):* Scans 45m radius around player for pursuit cruisers and bikes when wanted level > 1 on a configurable interval (`[TrafficHex] ScanIntervalSeconds`, default 5s, stored in `18@`). Rolls stall chance, applies engine stall action, deflates tires on 4-wheel cruisers, and uses `20@` as a single-scan audio limiter.
  * *Aviation Calamity (`MEM_ALLOC_AVIATION`):* Scans 300m radius for airborne pursuit aircraft when wanted level > 2 on a configurable interval (`[AviationMisfortune] ScanIntervalSeconds`, default 4s). Rolls explosion chance and detonates target. Employs dual-stage vehicle verification (checking both critical health thresholds and burning status prior to detonation) to safely yield if an aircraft is already being destroyed by weapons or companion auras.
* **`DebtDet.txt` (`Y_DebtD`):**
  * Triggers when player health drops below threshold (default 15% HP) while having points in Debt Detonation, strictly gated outside cutscenes (`8E25`, `8EB7`).
  * Launches `FX_GrimBurst.c` (ethereal sapphire screen shockwave), triggers camera shake, plays alert chime/message, and delegates the physical radial disarm pulse to `DisarmShockwave.c` (`0A92`), engaging dynamic cooldown (60s down to 10s).
* **`GrimPity.txt` (`Y_PITY`):**
  * Shion's lethal health gate / death defiance.
  * Intercepts fatal damage via `OnGrimPityDamage` when player wallet is <= $0 (passive environmental check gated outside cutscenes `8E25`, `8EB7`).
  * Nullifies death: overwrites engine ped death state (`CPed + 0x530 = 1`), cancels `TASK_SIMPLE_DIE` via `0687: clear_actor task`, restores health to calculated percentage (25% to 75% max HP), grants absolute invulnerability godmode (`BP 1 FP 1 EP 1 CP 1 MP 1`), launches `FX_GrimBurst.c`, delegates the radial disarm shockwave to `DisarmShockwave.c` (skipping during cutscenes), sets `MEM_GRIMPITY_BURST = 1` (igniting outer flame ring in `FX_GrimPity.c`), and increments `MEM_GRIMPITY_SAVES`. Cooldown: 300s down to 60s.
  * **Post-Combat Survival Banter (`chatGrimPity.c` / `Sh_Pity`)**: Streams a 6-variant banter routine between Jo'on and Shion once 3.5 continuous seconds of peacetime calm are detected. Gated behind completion of Sister Talk Episode 16 ("The Aura Beneath the Rags"). Promotes to Tier 3 Priority Lock, incorporating a 4.0-second queue buffer for concurrent Friendly Fire complaints (`Sh_FF`) to conclude before purging transient threads and delivering lines. Aborts if interrupted by water immersion or freefall.
* **`DisarmShockwave.txt` (`Sh_Wave`):**
  * Shared single-frame radial knockdown and disarm engine streamed by both `DebtDet.c` and `GrimPity.c` (`0A92`), guarded via `0AAA` to prevent duplicate concurrent waves if both perks trigger on the same frame.
  * Forcibly interrupts conversational partners, attractors, and ambient animations immediately via `0792: clear_char_tasks_immediately`, strips weapons, spawns ground pickups if `EnableDisarmDrops = 1`, wraps `0851` stagger damage in `MEM_DMG_RECURSION_LCK`, attaches `FX_HexFlame.c`, and queues a clean `KO_SKID_BACK` $\rightarrow$ `GETUP` sequence.
  * **Exclusions & Mission Safety:** Skips Shion, active `$PLAYER_GROUP` members (outside missions, unrecruited Grove homies remain vulnerable), airborne/parachuting peds (`0818`, `0E92`, `PARA_*`, `240`, `241`, `277`), mission Special Actors (`290..299`), invulnerable scripted mission targets (`0EAC` BP+EP+MP), and mission-only allies (`07E8` Respect/Like to Player).
  * **Mission-Scripted Enemy Preservation & Melee Un-jamming:** Detects mission combatants across `051A`, `1034`, `244`, `1000..1029`, and armed/flinching `Mission1..Mission8` (`24..31`) goons—treating enemies firing on allied NPCs as hostile (`07E8` Hate/Dislike override) while guarding neutral third-party fights. Clears `stay_put`, `kinda_stay_in_same_place`, and `crouch` locks, and assigns the shared `MEM_MELEE_DM` (`1000` mobile pursuit DM) so disarmed shootout enemies actively pursue `$PLAYER_ACTOR` with bare fists instead of freezing on stand-still mission DMs.
* **`Misery.txt` (`Y_Misy`):**
  * Intercepts incoming damage on CJ when broke/in debt via `OnCharDamage`.
  * Identifies attacker entity (direct ped or vehicle driver).
  * Uses recursion lock `MEM_DMG_RECURSION_LCK` (`184`) to prevent loopbacks.
  * Calculates reflected damage (`BaseReflectionPercent + Points * ReflectionPerPoint`, soft-capped by `MaxReflectionCap`).
  * Applies script damage (`0851`) to the attacker, plays impact audio, and spawns `shion_misfortune` particles.
* **`Scavenger.txt` (`Y_Scav`):**
  * Enables player on-foot scavenging of dumpsters, street cans, indoor bins, vending machines, and food carts when broke or in debt.
  * Restores health to 176 and resets hunger clock.
  * Handles item extraction and weapon drops with `[Y/N]` prompt.
  * Jo'on identity check: if player is Jo'on, she refuses to scavenge and demands Shion do it.

---

## 6. Visual FX Pipeline

```
                                +-------------------+
                                |    Game Engine    |
                                +---------+---------+
                                          |
         +--------------------------------+--------------------------------+
         |                                |                                |
+--------v--------+              +--------v--------+              +--------v--------+
|  Flame Clusters |              | Burst Coronas   |              |  Combat Shields |
| FX_JoonFlames   |              | FX_SwitchBurst  |              | FX_JoonGraze    |
| FX_ShionFlames  |              | FX_GrimBurst    |              | FX_ShionHitodama|
| FX_Hitodama     |              | FX_Warp         |              | FX_HexFlame     |
| FX_GrimPity     |              | FX_FLEX         |              | FX_ShionMoney   |
+-----------------+              +-----------------+              +-----------------+
```

All persistent visual daemons run 0ms loop cycles normalized against `CTimer::ms_fTimeStep` (`0xB7CB5C * 0.6`) for 60 FPS framerate-independent rendering.

* **`FX_SwitchBurst.txt` (`Sh_Swtc`):** Full-screen camera rumble and triple-layered explosive bloom coronas (Outer Aura, Mid Flare, Core Spark) centered on player torso over 400ms during character swaps. Mode 1 (Jo'on) renders deep gold/sunburst yellow; Mode 2 (Shion) renders electric sapphire/cyan.
* **`FX_Warp.txt` (`Sh_Warp`):** 2-phase bloom and contract corona burst (500ms duration) used for spatial teleportation, companion recruitment, Hitodama materialization, and Perfect Possession place swaps. Supports static world coordinates and actor attachment in Electric Sapphire Blue (Modes 0 & 1) as well as Perfect Possession Purple (Modes 2 & 3). In Modes 2 and 3, simultaneously triggers the custom `"yori_petals"` multi-primitive particle emitter (`models\effects\yori_petals\yori_petals.fxs`), dispersing an explosive outward gust of four distinct cherry blossom petal textures (`petal1`–`petal4`). Validates `0xB7CD98` (`CWorld::Players[0].m_pPed != 0`) instead of `0256` (`is_player_playing`) so warp bursts render when Shion disappears during busted or wasted sequences.
* **`FX_Hitodama.txt` (`Sh_Hito`):** 3 erratic teardrop flame clusters orbiting physical Shion. Active during combat or within 6 seconds of damage/shooting. Each cluster consists of 5 sub-coronas (Base Anchor, Radiant Belly, Tapered Neck, Flickering Tip, Diamond Core) modulated by sine/cosine harmonic wave clocks.
* **`FX_ShionJumpHito.txt` (`Y_SHJFX`):** Dedicated 60 FPS visual daemon spawned during Shion's high jump. Crossfades Shion smoothly over 350ms (`alpha 255 -> 140 -> 0`) into a centered 4-layer Hitodama Mother Flame encircled by 3 orbiting teardrop flames (120-degree phase shifts). Automatically terminates, cleans up coronas, and restores Shion's full opacity (`alpha 255`) upon touchdown, ledge grabbing/hanging (`"CLIMB_*"`), form swap, water entry, cutscene, or flight activation.
* **`FX_ShionHitodama.txt` (`Sh_HitoF`):** Renders the floating Hitodama spirit form when Shion has no physical body (`MEM_SHION_HANDLE == -1`). Renders a central Mother Flame (4-layer corona cluster) and 3 satellite teardrop flames orbiting in 120-degree phase shifts. Follows Jo'on with an exponential 3D lerp (`0.12` normal hover, `45m` catch-up leash). Supports Hitodama Carjack flight states: when `MEM_SHION_BUSY == 2`, retargets its anchor to `MEM_JACK_TARGET_CAR`'s passenger window at `0.055` lerp speed; when `MEM_SHION_BUSY == 3`, freezes coordinates at the car while fading invisible (`18@ = 0.0`) without terminating (`84A4: not 25@ == -1`) and syncs `2@ 3@ 4@` to `MEM_HITODAMA_X/Y/Z` so it blooms directly from the jacked car upon `BUSY = 0`. Intercepts incoming gunfire to act as an ablative shield and projects an open-vehicle deflection aura when unarmoured, activating `0ED9: set_char_ignore_damage_anims` alongside pain-audio muting (`094E`) so Jo'on does not flinch while bullets are absorbed. When `MEM_HITO_DEFLECT_TMR > 0`, switches the Mother Flame, satellites, and open-vehicle aura to hollow purple `type 9` (`coronaringb`) ring outlines on bullet impact frames. Yields casualty telemetry and handle cleanup entirely to `ShionDeathTracker.c`, safely restoring both pain audio (`MuteCharacterVoice`-gated) and `0ED9` damage animations (unconditional) via `@Restore_Pain_Audio_If_Configured` on shield loss or exit without corrupting heap handles or double-incrementing casualty records.
* **`FX_JoonFlames.txt` (`Y_FXJ`):** Golden spirit flames trailing Jo'on during combat, Money Danmaku mode, or skill casts, lingering for 3.5 seconds after combat actions.
* **`FX_ShionFlames.txt` (`Y_FXS`):** Blue Hitodama spirit flames trailing player Shion (`MEM_PLAYER_FORM == 2`) during combat or Money Danmaku mode.
* **`FX_GrimPity.txt` (`Y_FXG`):** Dual-layer orbital ring daemon. Inner Ring: 3 clockwise blue flames indicating low-HP debt danger. Outer Ring: 3 counter-clockwise high-speed flames ignited when Grim Pity resurrection activates (`MEM_GRIMPITY_BURST == 1`).
* **`FX_GrimBurst.txt` (`Y_FXGB`):** 750ms 3-layer blinding sapphire/cyan/white shockwave corona bloom deployed at the instant of Grim Pity death defiance or Debt Detonation.
* **`FX_HexFlame.txt` (`Y_HexF`):** Single blue Hitodama teardrop flame that attaches above the head of a hostile affected by Misfortune Aura, Debt Detonation, or Shion combat curses.
* **`FX_JoonGraze.txt` (`Y_Graze`):** Spawns a translucent protective golden corona sphere (1.1m radius) around Jo'on during melee dashes, granting 2000ms bulletproof immunity (`BP 1`).
* **`FX_ShionMoneyDanmaku.txt` (`Sh_FXDn`):** 3 golden satellite orbs orbiting Shion (player, ped, or Hitodama spirit) when Money Danmaku is active.
* **`FX_FLEX.txt` (`Y_FXF`):** 4-wave staggered golden coin and spark burst (`"joon_gold"`) surrounding the player during cash flexing.
* **`YorigamiAimAlpha.txt` (`Y_AIMTR`):** Reads aiming state at the Ammu-Nation shooting range (`$ONMISSION_Shooting == 1`). Sets player alpha to 0 while aiming down sights to prevent model obstruction, restoring alpha to 255 upon release.

---

## 7. Data Persistence Map

```
[Save Game Safehouse Floppy Disk]
                |
     0ED1 Event Callback
                |
   +------------+------------+
   |                         |
+--v------------------+   +--v------------------+
|    yorigami.cs      |   |    ShionTrack.cs    |
| Writes:             |   | Writes:             |
| - yorigami.ini      |   | - ShionMemories.ini |
| - Yorigami_Ledger   |   | - ShionVehicles.ini |
|                     |   | - ShionRadio.ini    |
+---------------------+   +---------------------+
```

Data persistence is segmented across dedicated INI files organized by save slot sections (`[Slot_0]` through `[Slot_8]`), flushed on safehouse floppy disk contact via `0ED1: set_script_event_save_confirmation`.

### File Directory & Roles

```
cleo\
├── Shion.ini                     # Master configuration for companion & controls
├── YorigamiPerks.ini             # Master balancing knobs, caps, scan intervals, & perk rates
├── Shion\
│   └── Chat\
│       ├── clear_ambient.txt     # Sanny Builder compile-time macro: sweeps 9 Tier 2 ambient scripts
│       └── clear_all_chat.txt    # Sanny Builder compile-time macro: sweeps Tier 2 ambient + Tier 3 action scripts
└── savedata\
    ├── yorigami.ini              # Progression save: points, buffer, perk ranks
    ├── Yorigami_Ledger.txt       # Plain-text audit ledger: slot, day, points, wallet
	├── ShionMemories.ini         # Performance ledger: kills, treats, wrecks, stats, lore bits, HitlistMask
    ├── ShionVehicles.ini         # Vehicle odometer (minutes per model) & [VehicleRoofTypes] registry
    ├── ShionRadio.ini            # Radio station listening minutes (Stations 0–12)
    ├── ShionWeapon.ini           # Stashed weapon ID & ammo for Shion and Jo'on
    ├── ShionFood.ini             # Custom registered restaurant/food coordinates
    └── YorigamiBins.ini          # Custom registered dumpster/bin coordinates
```

### Save / Load Synchronization Flow
1. **Save Game Execution (`OnGameSaved` / `OnTrackSaved`):**
   * `0E2C: get_current_save_slot` identifies active slot (0–8).
   * `yorigami.cs` synchronizes `MEM_TOTAL_POINTS`, `MEM_AVAIL_POINTS`, and `MEM_ALLOC_*` into `yorigami.ini`, writing an entry to `Yorigami_Ledger.txt`.
   * `Joon.cs` snapshots Shion's designated weapon and ammo, zeroes Jo'on's temporary stash if not playing as Shion, and writes to `ShionWeapon.ini`.
   * `ShionTrack.cs` flushes performance telemetry registers (`MEM_TIME_TOGETHER_MIN`, `MEM_SHION_KILLS`, `MEM_LORE_PROGRESS_BIT`, etc.) into `ShionMemories.ini`.
   * `ShionTrack_World.cs` writes the dynamic vehicle odometer array to `ShionVehicles.ini` and radio minutes to `ShionRadio.ini`.
2. **Load Game Execution (Boot / Death / Slot Change Watchdogs):**
   * Scripts monitor `MEM_SAVE_SLOT` and detect when the slot index changes from previous baseline or when player despawns during load screens.
   * `yorigami.cs` reads all perk allocations from `yorigami.ini`, calculates total spent points, sets available points, and synchronizes baseline cash tracker `1@` to live wallet.
   * `Joon.cs` queries `0E2C: get_current_save_slot` directly; on Slot `0` (New Game), it keeps CJ intact and skips auto-transformation, while on saved slots (`1`–`8`) it reads `StartupPlayerCharacter` from `Shion.ini`:
     * Mode 0: Reverts player to CJ.
     * Mode 1: Rebuilds player model into Jo'on (`#SPECIAL01`), clears gang hostility, and loads stashed weapon from `ShionWeapon.ini`.
     * Mode 2: Rebuilds player model into Shion (`#SPECIAL01`), equips weapon from `ShionWeapon.ini`, and suppresses companion ped.
   * `ShionTrack.cs` reads all lifetime metrics from `ShionMemories.ini` into their respective master heap offsets (spanning from `228` up to `472`).
   * `ShionTrack_World.cs` reads `ShionVehicles.ini` into its 4 KB RAM cache `1@`, evaluates the vehicle model with the highest minutes, and crowns it into `MEM_FAV_CAR_MODEL` (`312`). Evaluates radio stations from `ShionRadio.ini` and writes favorite and least favorite IDs to `MEM_FAV_RADIO_STAT` (`332`) and `MEM_WORST_RADIO_STAT` (`336`).

---

## 8. Complete System Interaction Matrix

The following table details the cross-script dependencies for every component in the codebase:

| Component | Source File | Triggers / Activators | Heap Writes | Heap Reads | Target Files / Worker Threads |
|---|---|---|---|---|---|
| **Master Heap** | `Y_Brain.txt` | CLEO boot | Base buffer allocated | None | Connects all scripts via struct `Y_Brain` |
| **Identity & Form** | `Joon.txt` | `Y + L`, "JOON", "POVERTY", Boot, `MEM_TAG_SWITCH_REQ` | `MEM_PLAYER_FORM`, `MEM_JOON_STASH_*`, `MEM_INTENTIONAL_DISM`, `MEM_TAG_SWITCH_REQ` | `MEM_SHION_HANDLE`, `MEM_SHION_WEAPON_ID`, `MEM_TAG_SWITCH_REQ` | Queries `0E2C` directly for Slot `0` New Game protection; spawns `FX_SwitchBurst`, `JoonSmoke`, arbitrates aerial mid-air tag swaps into Jo'on; drives `SpawnShion` |
| **Companion Manager** | `SpawnShion.txt` | "SHION", Proximity to hangouts, `Y + H`, `Y + Z` (Hitodama), Pimping mission (`$162 == 1`) in 2-seater, `MEM_CHUTE_MORPH_REQ` | `MEM_SHION_HANDLE`, `MEM_SHION_RECRUITED`, `MEM_SHION_PRES_*`, `MEM_SHION_CHUTE_OBJ`, `MEM_CHUTE_MORPH_REQ` | `MEM_PLAYER_FORM`, `MEM_SHION_BUSY`, `MEM_PRIORITY_LOCK`, `MEM_SHION_CHUTE_OBJ`, `MEM_CHUTE_MORPH_REQ` | Spawns `FX_Warp`, `FX_ShionHitodama`, `ShionJack`, handles silent canopy-altitude Hitodama morphs, automates 2-seater pimping form transitions, purges stray parachutes, and runs all `Shion*.c` workers |
| **Prestige Engine** | `yorigami.txt` | Wallet change, `Y + J` (Flex), Save disk | `MEM_SAVE_SLOT`, `MEM_TOTAL_POINTS`, `MEM_AVAIL_POINTS`, `MEM_FLEX_SIGNAL` | `MEM_CONTRACT_ESCROW`, `MEM_ALLOC_*` | Spawns `FX_FLEX`, launches all `Yorigami\*.c` perks |
| **Prestige Menu** | `Yorigami\Menu.txt` | `Y + M` on foot, `Space`/`Sprint` for tutorials | `MEM_ALLOC_*`, `MEM_AVAIL_POINTS`, `MEM_TOTAL_POINTS`, `MEM_CONTRACT_ESCROW` | `MEM_AVAIL_POINTS`, `MEM_TOTAL_POINTS` | Reads/writes `YorigamiPerks.ini`, communicates with `yorigami.cs` |
| **Jo'on Bling** | `Yorigami\Bling.txt` | Fists/Knuckles melee attacks, Vehicle punches | `MEM_CAR_SMASH_SIGNAL` | `MEM_ALLOC_JOONBLING`, `MEM_ALLOC_SMASHER`, `MEM_PLAYER_FORM` | Spawns `FX_JoonGraze`, triggers `ShionSandbox` & `ShionDeathTracker` |
| **Excavator** | `Yorigami\Excavator.txt` | Freefall `LMB`, Shion high-jump apex `LMB` (10+ Bling & Smasher), Boot | `MEM_TAG_SWITCH_REQ` | `MEM_SAVE_SLOT`, `MEM_PLAYER_FORM`, `MEM_ALLOC_JOONBLING`, `MEM_ALLOC_SMASHER`, `MEM_TAG_SWITCH_REQ` | Manages Shion high jump & fall immunity, strips chute if configured, spawns `FX_ShionJumpHito`, arbitrates aerial tag dive, triggers SFW explosion & shockwave |
| **Shion Jump Hitodama FX** | `Yorigami\FX_ShionJumpHito.txt` | Spawned by `Excavator.c` during Shion high jump | None | `MEM_PLAYER_FORM` | Renders centered 4-layer Mother Flame & 3 orbiting teardrop flames, manages smooth 350ms alpha crossfade, restores alpha 255 on landing/ledge hang |
| **Money Danmaku** | `Yorigami\Danmaku.txt` | `Y + G` toggle, Bullet impacts | `MEM_DANMAKU_TOGGLE`, `MEM_DANMAKU_CASH_SPENT` | `MEM_ALLOC_DANMAKU`, `MEM_SHION_HANDLE` | Triggers `FX_ShionMoneyDanmaku`, `FX_JoonFlames`, `FX_ShionFlames` |
| **Pestilence Fever** | `Yorigami\Fever.txt` | `Y + C` active cast | None | `MEM_ALLOC_FEVER`, `MEM_SHION_HANDLE` | Spawns cash pickups, forces ped flee tasks |
| **Street Shakedown** | `Yorigami\Shakedown.txt`| Aim + `Y` on ped | `MEM_LAST_EXTORTED_PED` | `MEM_ALLOC_SHAKEDOWN`, `MEM_ACTIVE_MARK` | Cooperates with `Mark.txt`, drops cash/weapons |
| **High-Roller Mark** | `Yorigami\Mark.txt` | Free-roam timer | `MEM_ACTIVE_MARK` | `MEM_ALLOC_SHAKEDOWN`, `MEM_LAST_EXTORTED_PED` | Sets radar & 3D overhead markers, communicates with `Shakedown.txt` |
| **Drip Entourage** | `Yorigami\Entourage.txt`| Aim + `G` (recruit) / `N` (dismiss) | `MEM_INTENTIONAL_DISM`, `MEM_SHION_RECRUITED`, `MEM_SHION_STANCE`, `MEM_PRIORITY_LOCK` | `MEM_ALLOC_DRIPWORSHIP`, `MEM_SHION_HANDLE`, `MEM_SHION_DM` | Manages player group capacity, terminates companion daemons, installs `MEM_SHION_DM`, streams `chatDismiss.c` |
| **Dismissal Watchdog**| `Shion\Chat\chatDismiss.txt`| Streamed by `Entourage.c` on Shion dismiss | `MEM_SHION_HANDLE`, `MEM_SHION_DEATH_FLAG`, `MEM_INTENTIONAL_DISM`, `MEM_PRIORITY_LOCK`, `MEM_SHION_STANCE` | `MEM_PLAYER_FORM`, `MEM_QUICK_DISM_LATCH`, `MEM_SHION_RECRUITED`, `MEM_SHION_DM` | Runs dismissal dialogue, stalker watchdog, re-recruitment rejection, cleans up actor references |
| **Midas & Lifestyle** | `Yorigami\Lifestyle.txt`| Cash pickups near player, Taxi fares | None | `MEM_ALLOC_TAXIEXT`, `MEM_ALLOC_DRIPWORSHIP`, `MEM_ALLOC_MIDAS` | Injects Sex Appeal into engine memory, vacuums pickups |
| **Debt Detonation** | `Yorigami\DebtDet.txt` | HP <= threshold while broke | None | `MEM_ALLOC_DEBTDET` | Spawns `FX_GrimBurst` and `DisarmShockwave.c` |
| **Grim Pity** | `Yorigami\GrimPity.txt` | Lethal damage while wallet <= $0 | `MEM_GRIMPITY_BURST`, `MEM_GRIMPITY_SAVES` | `MEM_ALLOC_GRIMPITY`, `MEM_SHION_HANDLE`, `MEM_LORE_PROGRESS_BIT` | Spawns `FX_GrimBurst`, `FX_GrimPity`, `DisarmShockwave.c`, streams `chatGrimPity.c` on calm |
| **Disarm Shockwave** | `Yorigami\DisarmShockwave.txt` | Streamed by `DebtDet` / `GrimPity` | `MEM_DMG_RECURSION_LCK`, `MEM_MELEE_DM` | `MEM_SHION_HANDLE`, `MEM_MELEE_DM` | Disarms/knocks down peds, breaks conversations via `0792`, spawns `FX_HexFlame`, assigns `MEM_MELEE_DM` to mission enemies |
| **Grim Pity Dialogue**| `Shion\Chat\chatGrimPity.txt`| Peacetime calm after Grim Pity save | `MEM_PRIORITY_LOCK` | `MEM_SHION_HANDLE`, `MEM_LORE_PROGRESS_BIT` (Bit 16), `MEM_PRIORITY_LOCK` | Claims Tier 3 lock, resolves concurrent friendly fire, delivers post-resurrection sister banter |
| **Misfortune & Resonance** | `Yorigami\Misfortune.txt`| 1-star wanted while unarmed/knuckles, Hostiles near player (timed via `ScanIntervalSeconds`) | None | `MEM_ALLOC_RESONANCE`, `MEM_ALLOC_MISFORTUNE`, `MEM_SHION_HANDLE` | Clears 1-star wanted, pacifies aggro'd cops in 65m radius, stumbles hostiles, spawns `FX_HexFlame` |
| **Pursuit Hexes** | `Yorigami\Pursuit.txt` | "BRIBE", Wanted level > 1 or 2 (timed via `ScanIntervalSeconds`) | `MEM_BRIBES_PAID` | `MEM_ALLOC_TRAFFICHEX`, `MEM_ALLOC_AVIATION`, `MEM_SHION_HANDLE` | Stalls cruisers, pops tires, explodes aircraft |
| **Voodoo Misery** | `Yorigami\Misery.txt` | Damage taken while broke | `MEM_DMG_RECURSION_LCK` | `MEM_ALLOC_MISERY`, `MEM_SHION_HANDLE` | Reflects damage to attacker via `0851` |
| **Player Scavenging** | `Yorigami\Scavenger.txt`| `F` near bin/cart while broke, "ADDBIN" | None | `MEM_ALLOC_SCAVENGER`, `MEM_PLAYER_FORM`, `MEM_SHION_HANDLE` | Gives health/weapons; Jo'on refuses and defers to Shion |
| **Aim Transparency** | `Yorigami\YorigamiAimAlpha.txt`| Aiming in shooting range mission | None | `MEM_PLAYER_FORM` | Toggles player alpha (`0` <-> `255`) |
| **Companion Stance** | `Shion\ShionControl.txt`| `Y + B` (Stance), `Y + Z` (Scavenge) | `MEM_SHION_STANCE`, `MEM_SHION_WEAPON_ID`, `MEM_SHION_BUSY`, `MEM_SHION_STAY_PUT` | `MEM_COMBAT_RES_MODE`, `MEM_DURGASTRA_FLAG`, `MEM_SHION_STAY_PUT` | Spawns `ShionScav.c` (clearing Stay Put), manages companion aggression |
| **Companion Combat** | `Shion\ShionCombat.txt` | Combat engagements, Pursuits | `MEM_SHION_KILLS`, `MEM_JOON_KILLS_W_SHION` | `MEM_SHION_STANCE`, `MEM_SHION_HANDLE` | Tracks companion kills, applies Misfortune Aura, Traffic Hex, Aviation Calamity, and Voodoo reflection |
| **Gear & Wallet Drain** | `Shion\ShionGear.txt` | `Y + R` on foot, Firing weapons, "DURGASTRA" | `MEM_SHION_WEAPON_ID`, `MEM_SHION_AMMO_COUNT`, `MEM_SHION_STANCE`, `MEM_DURGASTRA_FLAG`, `MEM_DURGASTRA_PREV_MODE`, `MEM_COMBAT_RES_MODE` | `MEM_COMBAT_RES_MODE`, `MEM_SHION_HANDLE`, `MEM_DURGASTRA_FLAG`, `MEM_DURGASTRA_PREV_MODE` | Exchanges weapons, deducts per-shot wallet costs, manages Durgastra mode memory, disarms on bankruptcy |
| **Death Telemetry** | `Shion\ShionDeathTracker.txt`| Shion takes damage or dies, Jo'on is wasted or busted | `MEM_SHION_DEATH_FLAG`, `MEM_SHION_KILLER_IS_JOON`, `MEM_SHION_DEATH_WEAPON`, `MEM_SHION_DEATH_IN_CAR`, `MEM_JOON_DEATH_STATE`, `MEM_JOON_BUSTED_STARS`, `MEM_JOON_DEATH_WEAPON`, `MEM_SHION_DIED_FIRST`, `MEM_TIMES_WASTED`, `MEM_TIMES_BUSTED`, `MEM_SHION_HANDLE`, `MEM_SHION_RECRUITED` | `MEM_CAR_SMASH_SIGNAL`, `MEM_SHION_HANDLE`, `MEM_PLAYER_FORM`, `MEM_SHION_DEATH_FLAG`, `MEM_SHION_RECRUITED`, `MEM_HITODAMA_X/Y/Z` | Tracks lethal damage and vehicle ejections for Shion; tracks 4-layer busts, stars, and fatal causes for Jo'on; executes cold casualty warp-out protocol and orphan ped sweep |
| **CJ Retaliation**   | `Shion\ShionRetaliation.txt`| CJ attacks or rams Shion with vehicle | `MEM_SHION_HANDLE`, `MEM_DMG_RECURSION_LCK`, `MEM_PRIORITY_LOCK` | `MEM_PLAYER_FORM` | Damages CJ or ignites vehicle, plays reaction, despawns Shion |
| **Follow & Transit** | `Shion\ShionFollow.txt` | `H` (Stay Put), `G` (Recall/Warp), `Y + P` (Place Swap), Doors | `MEM_SHION_STAY_PUT`, `MEM_SAFEHOUSE_DOOR_ID`| `MEM_PLAYER_FORM`, `MEM_SHION_BUSY`, `MEM_PRIORITY_LOCK`, `MEM_INTENTIONAL_DISM`, `MEM_SHION_DM` | Warps Shion indoors/outdoors, executes Perfect Possession swaps across foot & passenger-capable vehicles, installs `MEM_SHION_DM` during Stay Put to suppress aim-cowering, spawns Blue/Purple `FX_Warp` with `"yori_petals"` burst, streams `chatFollow.c` |
| **Vehicle Seat Sync** | `Shion\ShionVehicle.txt` | Player driving, `G` (Board/Transfer/Cycle), `H` | `MEM_SHION_STAY_PUT` | `MEM_SHION_BUSY`, `MEM_SHION_STAY_PUT` | Unpins/unlocks & warps Shion from foot or another vehicle into car seats, cycles seats, bails out on fire |
| **Target Acquisition** | `Shion\ShionCombatRedMarker.txt`| Red blips on radar, attackers on Jo'on/Shion/vehicles, standalone `'HitList'` | `'HitList' +4` (`ShionMarkerSlot`) | `MEM_SHION_STANCE`, `MEM_SHION_STAY_PUT`, `MEM_SHION_BUSY`, `'HitList' +0` | Enforces Priority 1 Mission/BGA blips > Priority 2 Self-Defense > Priority 3 Hitlist across Follow, Drive-By (`0713` with refresh guard), and Stationary Turret Mode (Foot: `05E2`/`0668`, Car: `0713` window drive-by); never fires unprovoked |
| **Squad Hitlist Menu (Standalone)** | `Hitlist.txt` (`CLEO\Hitlist.cs`) | `Y + K` on foot or in vehicle (CJ, Jo'on, or Shion) | `'HitList' +0` (`HitlistMask`), `+4` init `-1` | Optional `MEM_PRIORITY_LOCK` (via `0AAA`) | Standalone 2-page panel toggling PedTypes (`4..31`), saved per slot in `Hitlist.ini` via `0ED1` |
| **Homie Targeter (Standalone)** | `TargetMarked.txt` (`CLEO\TargetMarked.cs`) | Red blips on radar, attackers on player/vehicle/Shion, standalone `'HitList'` | None | Optional `MEM_SHION_HANDLE`, `'HitList' +0/+4` | Drives regular `$PLAYER_GROUP` homies (`0..6`) with Priority 1 Mission/BGA > Priority 2 Self-Defense > Priority 3 Hitlist (excludes Shion & `290..299`, draws conditional Hitlist marker when Shion is inactive, caches per-slot `0713` targets, manages car boarding/exits) |
| **Hunger & Food** | `Shion\ShionFood.txt` | 48h elapsed, HP < 950, `TAB` at restaurant | `MEM_SHION_HUNGRY`, `MEM_LAST_FED_HOURS` | `MEM_SHION_RECRUITED`, `MEM_PRIORITY_LOCK` | Launches `foodDiner.c` (`MEM_PRIORITY_LOCK = 4`) |
| **Dining Sequence** | `Shion\Food\foodDiner.txt`| Spawned by `ShionFood` | `MEM_LAST_FED_HOURS`, `MEM_TIMES_TREATED`, `MEM_TOTAL_CASH_GIVEN`, `MEM_SHION_HUNGRY` | None | Deducts cash, restores health/armour, resets hunger |
| **Companion Scavenge** | `Shion\ShionScav.txt` | Spawned by `ShionControl` | `MEM_SHION_BUSY` | None | Locates target, plays search anim, spawns `scavLoot.c` |
| **Hitodama Carjack** | `Shion\ShionJack.txt` | `Y + Z` in Hitodama form (via `SpawnShion`) | `MEM_SHION_BUSY`, `MEM_JACK_TARGET_CAR`, `MEM_HITODAMA_X/Y/Z` | `MEM_HITODAMA_X/Y/Z` | Swoops Hitodama to car, spawns open-seat ped (`01C8`) with `FX_Warp` + `"shion_misfortune"` burst, bails occupants/driver, drops cash, triggers `chatFollow.c` (9 & 10), dissolves back to Hitodama |
| **Scavenge Loot** | `Shion\Scav\scavLoot.txt` | Spawned by `ShionScav` | `MEM_TIMES_DUMPSTER`, `MEM_LAST_FED_HOURS`, `MEM_SHION_BUSY` | None | Resolves loot tables, heals Shion/CJ, grants weapons |
| **Sister Talk Lore** | `Shion\ShionLore.txt` | Milestone triggers (Bits 0–31) | `MEM_PRIORITY_LOCK`, `MEM_SKYDIVE_LANDED`, `MEM_LOWRIDER_DONE` | `MEM_LORE_PROGRESS_BIT`, `MEM_LORE_PROGRESS_2`, Performance ledger | Prompts `[Y/N]`, streams `loreTheater.c` |
| **Lore Theater** | `Shion\Lore\loreTheater.txt`| Spawned by `ShionLore` or `loreMenu` | `MEM_LORE_PROGRESS_BIT`, `MEM_LORE_PROGRESS_2`, `MEM_PRIORITY_LOCK` | None | Executes cutscene dialogue for Episodes 0–31, sets progress bitmask |
| **Lore Archive** | `Shion\Lore\loreMenu.txt`| "ALLORE", `ShionMenu`, or `ShionDebug` ("LORE") | `MEM_LORE_MENU_SIGNAL` | `MEM_LORE_PROGRESS_BIT`, `MEM_LORE_PROGRESS_2` | 4-page UI panel (32 episodes total) for reviewing unlocked lore episodes |
| **Safehouse Menu** | `Shion\ShionMenu.txt` | Hold `TAB` inside safehouse | `MEM_PRIORITY_LOCK`, `MEM_COMBAT_RES_MODE`, `MEM_DURGASTRA_FLAG`, `MEM_DURGASTRA_PREV_MODE`, `MEM_LORE_MENU_SIGNAL` | `MEM_SAFEHOUSE_DOOR_ID`, `MEM_DURGASTRA_PREV_MODE`, `MEM_SHION_HANDLE` | Safehouse configuration UI requiring Shion in the same interior, launches `ShionMem` |
| **Performance Review** | `Shion\ShionMem.txt` | Launched from `ShionMenu` | `MEM_SPOKEN_TOPICS_BIT`, `MEM_PRIORITY_LOCK` | Performance ledger (Kills, Fares, Wrecks, etc.) | Evaluates partnership stats across 9 interactive topics |
| **Sandbox Sensory Monitor** | `Shion\ShionSandbox.txt` | Water hose, ocean sinking, stunts, car explosions, civ punches/run-overs, flex, civilian sprees | `MEM_CAR_SMASH_SIGNAL`, `MEM_FLEX_SIGNAL`, `MEM_RAPID_SWAP_*`, `MEM_LAST_FORM_MODE`, `MEM_KILL_SPREE_*`, `MEM_LAST_KILLED_PED`, `MEM_LAST_COP_PED` | `MEM_SHION_BUSY`, `MEM_CARS_WRECKED`, `MEM_CAR_SMASH_SIGNAL`, `MEM_FLEX_SIGNAL`, `MEM_PRIORITY_LOCK` | Gates `MEM_CARS_WRECKED` on actual `0119` explosion, dispatches events to `chatSandbox.c` (`Sh_SndC`) via `0A92` |
| **Sandbox Dialogue Router** | `Shion\Chat\chatSandbox.txt` | Streamed by `ShionSandbox.cs` on sandbox event triggers (Modes 1–13) | `MEM_PRIORITY_LOCK` | `MEM_PRIORITY_LOCK`, `MEM_SHION_HANDLE` | Claims Tier 3 lock, delivers form-aware sister banter across 13 sandbox scenarios (including solo Shion spree lines) |
| **Friendly Fire Sensor**| `Shion\ShionFriendlyFire.txt`| Attacking Shion on foot, taking photo | None | `MEM_PLAYER_FORM`, `MEM_PRIORITY_LOCK`, `MEM_SHION_HANDLE`, `MEM_HITODAMA_X/Y/Z` | Detects attacks and camera shutter pulses, manages debounce, streams `chatFriendlyFire.c` via `0A92` |
| **Friendly Fire Dialogue**| `Shion\Chat\chatFriendlyFire.txt`| Streamed by `ShionFriendlyFire.c` | `MEM_PRIORITY_LOCK` | `MEM_PLAYER_FORM`, `MEM_PRIORITY_LOCK`, `MEM_SHION_HANDLE` | Claims Tier 3 lock, delivers flinch delay and weapon-specific complaints across 35+ categories |
| **Pimping Mission** | `Shion\ShionPimp.txt` | `Y + 2` in 4-door car near prostitute | None | None | Launches native mission 127 (`pimp.sc`) |
| **Hitodama Defense** | `Shion\FX_ShionHitodama.txt`| Shion in Hitodama form (`-1`) | `MEM_HITODAMA_X/Y/Z`, `MEM_SHION_PRES_HP`, `MEM_HITO_DEFLECT_TMR`, `MEM_HITO_PAIN_MUTED` | `MEM_PLAYER_FORM`, `MEM_JOON_BASE_HP/ARM` | Floats near Jo'on, suppresses flinch anims (`0ED9`) & absorbs bullet damage with purple `type 9` flash, grants unarmoured open-vehicle shield |
| **Jo'on Smoking** | `Shion\JoonSmoke.txt` | 10s idle on foot, F11 key | `MEM_JOON_CIGAR_OBJ` | `MEM_PLAYER_FORM`, `MEM_SAVE_SLOT`, `MEM_SHION_HANDLE`, `MEM_SHION_RECRUITED`, `MEM_PRIORITY_LOCK` | Manages cigarette prop attachment, animation timers, fees, withdrawal tracking, and streams `chatSmoke.c` via `0A92` |
| **Smoke Dialogue**| `Shion\Chat\chatSmoke.txt` | Streamed by `JoonSmoke.c` (Modes 0–2) | `MEM_PRIORITY_LOCK` | `MEM_PLAYER_FORM`, `MEM_PRIORITY_LOCK`, `MEM_SHION_HANDLE`, `MEM_SHION_RECRUITED` | Claims Tier 1/2 lock, delivers active smoking banter (Mode 0), withdrawal episodes (Mode 1), or broke F11 barks (Mode 2) |
| **Telemetry (Playtime)**| `Shion\ShionTrack.txt` | 60s timer, Safehouse save | Writes all telemetry to `ShionMemories.ini` | `MEM_SHION_HANDLE`, Performance ledger | Spawns `ShionTrack_World` and `ShionTrack_Missions` |
| **Telemetry (World)** | `Shion\ShionTrack_World.txt`| Driving cars, tuning, radio, casino, Unity Station Lowrider Challenge | `MEM_CASINO_LOSSES`, `MEM_CARS_WRECKED`, `MEM_MOD_CASH_SPENT`, `MEM_FAV_CAR_*`, `MEM_LOWRIDER_DONE`, `MEM_SHION_BUSY` | `MEM_SHION_HANDLE`, `MEM_LORE_PROGRESS_BIT` | Updates `ShionVehicles.ini` and `ShionRadio.ini`; manages lowrider dance companion seat relocation while shielding Pimping jobs |
| **Telemetry (Jobs)** | `Shion\ShionTrack_Missions.txt`| Sub-missions (Taxi, Medic, Fire, etc.)| `MEM_PARAMEDIC_SAVES`, `MEM_FIREFIGHT_EXTING`, `MEM_VIGILANTE_KILLS`, `MEM_TAXI_FARES`, `MEM_PIMPING_LEVEL`, `MEM_BURGLARIES` | None | Tracks sub-mission milestones with Shion |
| **Hangout Blip Markers**| `Shion\shionHangoutIcon.txt`| Proximity to hangout spots outdoors | None | `MEM_PLAYER_FORM`, `MEM_SHION_RECRUITED` | Manages map skull icons (Marker 23) |
| **Post-Death Complaint**| `Shion\Chat\chatSpawned.txt`| Companion spawned while `MEM_SHION_DEATH_FLAG == 1` | `MEM_SHION_DEATH_FLAG`, `MEM_JOON_DEATH_STATE`, `MEM_PRIORITY_LOCK` | `MEM_JOON_DEATH_STATE`, `MEM_JOON_BUSTED_STARS`, `MEM_JOON_DEATH_WEAPON`, `MEM_SHION_DIED_FIRST`, `MEM_SHION_DEATH_WEAPON`, `MEM_SHION_KILLER_IS_JOON`, `MEM_SHION_DEATH_IN_CAR` | Arbitrates Jo'on Busted/Wasted reactions with chronology sub-branches before falling back to solo Shion lethal complaints, releases Tier 3 lock |
| **Hangout Reunion**   | `Shion\Chat\chatReunion.txt`| Recruited via `Y` at ambient hangout spot | `MEM_SHION_DEATH_FLAG`, `MEM_JOON_DEATH_STATE`, `MEM_REUNION_SIGNAL`, `MEM_PRIORITY_LOCK` | `MEM_JOON_DEATH_STATE`, `MEM_JOON_BUSTED_STARS`, `MEM_JOON_DEATH_WEAPON`, `MEM_SHION_DIED_FIRST`, `MEM_SHION_DEATH_WEAPON`, `MEM_SHION_KILLER_IS_JOON`, `MEM_SHION_DEATH_IN_CAR` | Claims Tier 4 theater lock, arbitrates Jo'on Busted/Wasted trees with 3-way chronology sub-branches before falling back to solo Shion death or peacetime hangout pools |
| **Follow & Transit Vocalizer**| `Shion\Chat\chatFollow.txt`| Triggered by `ShionFollow.c`, `ShionVehicle.c`, `ShionJack.c`, `SpawnShion.cs`, or death events (Modes 0–12) | `MEM_PRIORITY_LOCK` (Modes 2, 3 & 12) | `MEM_PRIORITY_LOCK`, `MEM_PLAYER_FORM`, `MEM_SHION_STANCE`, `MEM_SAFEHOUSE_DOOR_ID`, `MEM_SHION_KILLER_IS_JOON`, `MEM_SHION_DEATH_WEAPON`, `MEM_SHION_DEATH_IN_CAR` | Delivers low-priority non-locking command barks, Perfect Possession swap barks, Hitodama Carjack launch/aftermath lines, safehouse/indoor/outdoor spatial branching, seat cycling lines, Tier 3 canopy Hitodama morph quips, and Tier 3 stance-aware death reactions |
| **Weather Banter**    | `Shion\Chat\chatWeather.txt`| Streamed by `ShionChat.c` on weather change/timer | `MEM_PRIORITY_LOCK`, `MEM_LAST_WEATHER_TIME` | `MEM_PRIORITY_LOCK`, `MEM_SHION_HANDLE`, `MEM_LAST_WEATHER_TIME` | Reads `[VehicleRoofTypes]` in `ShionVehicles.ini`, classifies open/enclosed cabins, delivers 5-group weather dialogue |
| **Debug Subsystem**   | `Shion\ShionDebug.txt` | Cheats "SHDBG", "KILLPOOR", "HUNGRY", "FOOD", "INJURED", "LORE", "KILLTHEPOOR", "TRIGGERCHAT" | `MEM_SHION_PRES_HP`, `MEM_SHION_PRES_ARMOUR`, `MEM_LAST_FED_HOURS`, `MEM_SHION_HUNGRY`, `MEM_LORE_MENU_SIGNAL` | `MEM_SHION_HANDLE` | Centralized QA harness gated by `DebugMode`, sets HP/armour, triggers hunger, opens lore archive, spawns assassin ped, tests dialogue |

---

## 9. Bundled Compatibility Patches

Optional drop-in compatibility patches are packaged under `__Compatibility Patches\` in the release archive for third-party CLEO mods that interact with `$PLAYER_GROUP` or companion AI.

### Better Group Adjustments Patch (`__Compatibility Patches\BetterGroupAdjustments Patch\`)
* **Target Mod:** *Better Group Adjustments (CLEO)* by AlvarynGTA (`https://libertycity.net/files/gta-san-andreas/237501-better-group-adjustments-cleo.html`).
* **Bundled Files:** `BGA_AutoAttack.s`, `BGA_AutoAttack.txt`, `BGA_TargetBlip.s`, `BGA_TargetBlip.txt`, `README.txt`.
* **Problem Resolved:** With `ENABLE_AUTO_ATTACK = 1` in `BetterGroupAdjustments.ini`, `BGA_AAT` (`BGA_AutoAttack.s`) unconditionally issues `05E2: AS_actor kill_actor` every 250ms and `05D3: goto_point` / `07B3: give_command 0` on reset, forcing Shion and recruited homies out of vehicles during gang wars and interrupting boarding.
* **Patch Behavior (`BGA_AutoAttack.s`):**
  1. **Shion Isolation (`model == 299`):** Continues scanning gang war targets and streaming `BGA_TargetBlip.s` red radar markers for Shion (allowing `ShionCombatRedMarker.txt` to engage marked enemies automatically), while skipping `05E2` / `0713` task overrides on model `299` so `ShionControl` Peaceful/Hostile stances remain intact.
  2. **Vehicle & Boarding Yield:** Yields combat task assignment whenever the player is inside a passenger-capable vehicle (`00DF` and `max_passengers > 0`), preventing `05E2` from pulling homies away from boarding or forcing seated passengers out of doors.
  3. **Busted/Wasted & End-of-War Guards (`:BGA_AAT_644` & `:BGA_AAT_1628`):** Gates `@BGA_AAT_1600` regrouping behind `0256: player defined` and `80DF: not actor driving` so busted/wasted teardowns and in-car gang war endings do not disrupt passengers or boarding homies, and nests `8449: not actor in_a_car` outside the non-short-circuiting `if and` block in `:BGA_AAT_1628` (preventing null-ped `0x46C` crashes on empty group slots).
  4. **Stay-Put & In-Car Shion `Aim + TAB` Virtual Slot (`BGA_AutoAttack.s` & `BGA_TargetBlip.s`):** Uses `@BGA_GetStayPutShion` to evaluate `MEM_SHION_STAY_PUT > 0`, recognizing Shion whether she is holding ground on foot (`1`) or waiting locked inside a vehicle (`2`) with an empty player group. Routes `Aim + TAB` red blips and matching-pedtype auto-retargeting through virtual slot `7` (`@BGA_AAT_4560 + 28`) while skipping `05E2` so Turret Mode handles engagement on foot or out the car window. `BGA_TargetBlip.s` (`:BGA_BLP_44`) keeps the red marker alive with an empty group as long as owner `1@` is alive Shion (`model == 299`).

---

## 10. Third-Party Assets & Credits

* **Slim Cigarette Model & Texture (`YoriModels\cigar_peds.dff` & `cigar_peds.txd`):** Extracted from *Busy Pedestrians* by **Artem.1.9.9.6** (`cigar_peds.dff` and `bm_fagprop` texture repackaged into a standalone `.txd` for `JoonSmoke.txt`).