# Changelog

## V0.4.1

- Frostbite tooltip in combat is no longer called poison.
- Strip weird symbols from mute status.

## V0.4.0

- Adds support for better random start mod.

## V0.3.9

- Shift+g to check monolith now works in and out of combat.

## V0.3.8

- The added calcified ember announcement has been restored.
- During the pre-battle screen, you can once again press f to toggle trials. The old mod used to be more permissive about this, we now explicitly have to opt into doing so.

## V0.3.7

- The Inscryption event is once again properly handled.

## V0.3.6

- A card now holds the clan it comes from in its buffer.
- Likewise, we now also include whether the given unit is a banner unit in its buffer.

## V0.3.5

- We now should in full support the new punished DLC.

## V0.3.4

- Fix the checklist softlock after winning a run.

## V0.3.3

- Fixed the tutorial lockup for draggable cards.
- Added the before/after/between units terminology, on by default, instead of spawn points.
- We now do say whether some part of a card was new again, but you can turn this off in settings.
- We now allow for rebindings of mod keys.
- Event kinds are back; no more artifact spam! Or well, you can turn it off now.

## V0.3.2

- We now always show branch choices even if their UI is not active instead of taking the hint from the game, which should prevent mouse mode from interfering.
- We no longer say the word new on cards if their value changed.

## V0.3.1

The mod has been rebuilt from the ground up. We expect some regressions, though not too many. Most things should read the same. Some notable highlights.

- The mod's own menu is now Ctrl+Shift+M (was Ctrl+M).
- F1 lists only the keys that do something on the current screen and control; Enter on a row runs it.
- Ctrl+Shift+A turns the mod's navigation off and hands the keyboard and controller back to the game, and on again.
- Battle: Shift+Down jumps to the hand (was G), Shift+Up to the top panel, Ctrl+1 to Ctrl+9 to a floor, and Shift with a card's key (Shift+1 to Shift+0) reads that card.

## V0.2.3

- Fixed battle speeds not being announced when you press `n` in combat (Kridikal).

## V0.2.2

- Added home/end to jump to beginning/end of lists. This should help with that huge mutator list (Corax).

## V0.2.1

- Added `p` to check moon phase
- Added the first version of the verbosity announcement configuration system. Would love some feedback on it, as the game itself is not terribly intuitive/consistent with what is in what category. We'll likely need to refine this, but we can't know until the community shows its support (or lack thereof)

## V0.2.0

- Fixed a bug where your focus would be stuck after opening settings on rewards screen. You could have gotten yourself unstuck by hitting tab, but you don't have to anymore (QgSama). Silly Unity focus restore.
- Updated existing Chinese translation (QgSama)

## V0.1.9

- We now pick up character chatter with all the related events turned off by default so as to reduce spam. They do, however, go into the new monster quotes buffer so you can review them at your leisure (Boing).
- We now clear any focus one has on room abilities. This should hopefully fix the rare cases of room abilities activating instead of cards (Boing).
- Try and suppress the transient unlock screen briefly shown even when you don't have anything new unlocked. This should get rid of announcements like new clan unlocked (Boing).

## V0.1.8

- Events are now less verbose (Camlorn), e.g.: gold +10 without including total.
- Multiple people asked to disable wrapping in creature lists. It has been done. Additionally, an auditory beep plays whenever you cross from allies to enemies and vice versa.

## V0.1.7

- Floors now read their effects (if any) alongside capacity when requested with `b`, defaulting to name only when just being scrolled over (Matrheine).
- We now announce changes in moon phases as an event (Matrheine). You could previously see it if you go to the top panel above the floor with your pyre, but hopefully it's faster now.
- The train depot screen now reads, although from my investigation its... quite bare. I'm happy to be corrected, however.

## V0.1.6

- In soul savior, pressing `m` while having the HUD open puts you onto your first soul. An odd choice of key, but you can rebind this if you wish (although do note that this is a native game action).
- In the HUD screen, bosses are now collapsed to a horizontal row as opposed to participating in vertical navigation.
- By popular demand/confusion, artifacts read out their primary effects without having to go to the buffer to see them. They do not, however, describe their tooltips, so if you want to see what something like `quick` does you still have to look in the respective buffer.
- Souls now go through the presentation buffers during run preview in case you forgot and want to also remind yourself of their info.
- The skip button is now labeled when equipping souls. I wasn't aware that was an option even. No idea why you'd want to do that, but now you can.
- We no longer register the transient confirm button on soul equip screen, so no more weird vertical cycling in the first column (I don't think people even use confirm since souls equip upon selecting a card).
- The HUD screen is now treated as, well, an actual screen. The game doesn't do that but hopefully we do now, so pressing tab should work anywhere the game allows it to (previously it was a custom opt-in. Seemed like a great idea at the time. It wasn't).
- Slightly rearranged soul savior region selection menu so that region modifier is now its own item rather than being lumped in with rewards.

## V0.1.5

- The mod should respect user's selected language now and not require an explicit language switch
- Added revised Chinese localization by QgSama

## V0.1.4

- The game has been machine-translated into all the languages it supports. Contributions with improvements on that front are welcome.
- We now have an installer! You can grab it from the latest releases page (chaosbringer216)
- Corrected pyre sprite localization to say Pyre health as opposed to just Pyre.
- Story event choices now include all of the available rewards for a particular choice rather than stopping at the first one. This allows one to, e.g., see the Dominion's Eye blight before it's added to their deck. Fortunately this was never a huge deal, but at least it's fixed now.
- Passive artifact effects like purified soul shard no longer spam you when they get triggered (Matrheine).
- Settings tabs are now visible as actual buttons. They probably should have been like this in the first place. You could reach other tabs with brackets, but the game never tells you that fact. This makes them more consistent with screens like soul savior, too.

## V0.1.3

- Card grids no longer allow you to vertically slide down to the next nearest item in a future row (whoops?).
- In combat, pressing page up/down also has the same effect as pressing your arrow keys. The game already had those controls, and it was strange they disagreed (ogomez92)
- When setting up a run, it is now possible to view a clan's experience progress to the next level (ogomez92)
- Creature abilities now collapse both the name and description into one buffer entry (Chaosbringer216)
- Spawn points now announce if there's a unit at that location. This should make it easier to figure out who your summoned unit will be spawned in front of so you don't have to remember quite as much.

## V0.1.2

- Continue tinkering with tutorial screens. All of them are accessible now, we just forgot about the one special covenant case

## V0.1.1

- Make the starting settings screen read. The author may or may not have opened the game over six months ago so he had to wait for a user to run into that one.
- Fixed controllers not interrupting themselves when you scroll through items
- Made some tutorial popups accessible. Hungry dialogues were eating keys!
