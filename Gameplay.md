
_Note:  The Gameplay page has been redesigned somewhat, and this page needs updating.  Most of the information, though, is still useful._

The Gameplay tab contains several sets of possible keybinds that affect core areas of gameplay -- the power trays, teammate and pet selection, and some helpful functions that didn't belong anywhere else.  Let's take a look:

<img alt="Gameplay Tab" src="https://github.com/user-attachments/assets/f3fef1c2-0c3a-4705-8947-993c021f9582" />

## Power Tray Buttons

<img width="706" height="228" alt="Power Tray Buttons" src="https://github.com/user-attachments/assets/e0b31dce-75e1-4dfc-bb04-024bce1d5c33" />

The Power Tray Buttons section at the top allows you to rebind the keys that are used to trigger the icons in the first three trays, as well as in the server tray.  Most people aren't going to use this, as they're used to and happy with the default binds that the game assigns to these trays, but BindControl lets you reassign individual keys or whole rows, just in case you want to do this.

In order to turn on the binds for a given tray, you need to activate the checkbox on the left of that tray.  Once you've done that, you can click each individual tray / slot button and assign it directly, or you can use the "Fill" button on the right of each row to fill the slots with the numbers <kbd>1</kbd>-<kbd>0</kbd>.  If you hold down one of the mod keys (<kbd>SHIFT</kbd> or <kbd>CTRL</kbd> or <kbd>ALT</kbd>) while clicking the "Fill" button, you'll fill the slots with, for instance <kbd>ALT</kbd><kbd>1</kbd> - <kbd>ALT</kbd><kbd>0</kbd>.  In this way, you can reassign which mod key triggers each row quickly and easily.

Also at the right are buttons to bind keys for the "next tray" and "previous tray" functionality for each of the three power trays that do that.

There's a whole UI / UX juggle that needs to happen if you do this, so if you're planning to change around your power tray keys, make sure the "Keybind Profile" picker at the bottom of the section matches what you have chosen in the "Keybinding" options in City of Heroes.

The "Keep Existing / Default Tray Binds" checkbox is for advanced use, and you'll probably want to leave it unchecked.  You can click on the blue Help button to the right of it to get a fuller explanation of what's going on there.

## Combined Team / Pet Select

<img width="405" height="359" alt="Combined Team / Pet Select" src="https://github.com/user-attachments/assets/d4c03d3e-8704-4a1d-9a6f-8721775b5ce3" />

The Combined Team / Pet Select binds allow you to assign keys to each party "slot" and select among teammates and pets with that key.  This works with the "Team / Pet Select Mode" picker to define how these keys act.

For instance, if you choose the Select Mode "Teammates, then pets", and then assign <kbd>F1</kbd> to "Select First Team Member / Pet" then pressing <kbd>F1</kbd> would first select your first teammate, then the next press would select your first pet.  Subsequent presses will continue to rotate between the two.  You can choose teammates first, pets first, teammates only, or pets only, making this a flexible and easy way to select members of your party directly.

## Team Select

<img width="281" height="351" alt="Team Select" src="https://github.com/user-attachments/assets/b359b26b-c07f-4da5-bf3b-3a79d9ca0128" />

The Team Select binds are a bit more complicated to set up and use, but are extremely useful if your playstyle involves selecting each member of your team in rotation.  The core of the binds are "Select Previous Teammate" and "Select Next Teammate" which will cycle through your party in either direction, wrapping around at either end.

In order to do this, the binds need to be made aware of how many people are in your team.  The "Increase Team Size" and "Decrease Team Size" binds will alter the binds' idea of how many people are in your team.  For instance, if you were playing solo, and join a team with four other people, you'd press the "Increase Team Size" key four times, to let the binds know you're in a five-member team now.

Also, optionally, the binds can be set up to skip over you in the Next / Previous order, if you're just wanting to buff or heal your teammates and not yourself.  In order to do that, you'd use the "Increase Team Position" and "Decrease Team Position" keys, which let the keybinds know which position in the party is you.  For instance, if you were in third position in the party list, you'd press the "Increase Team Position" key three times -- you start out in "No Spot" -- which would then let the binds know you are in the third spot.  The "Select Next Teammate" key would then, on successive presses, select Teammate 1, Teammate 2, skip to Teammate 4, Teammate 5, then back around to Teammate 1.  This feature is optional and a little bit fiddly.  If you don't use those keybinds, you'll remain in "No Spot" and will not be skipped over at all.

To keep you from needing to count and keep track, the binds will give you feedback as you change things, via a self-/tell:

![image](https://github.com/user-attachments/assets/bd9e3ede-7c6b-477a-bc42-5264ceb46878)

Finally, the "Reset Team Rotation" key will return the binds to thinking you are solo, and in "No Spot", which is useful when you leave a group or just want to reset the scheme and reconfigure it.

## Miscellaneous Helpful Binds

<img width="247" height="352" alt="Miscellaneous Helpful Binds" src="https://github.com/user-attachments/assets/a431f95f-e964-4d23-b477-bb0356304612" />

This section features a grab-bag of a few interesting things you might want to bind a key to.

* **Assist Target**: changes your target to whatever your current target is targeting.
* **Show Coordinates**: displays your character's current in-game coordinates in the chat window.
* **Interact**: activates / interacts with the current target, similar to left-clicking on it.
* **Main Menu**: opens the main menu.
* **Release to Hospital**: release to the hospital if you are defeated.
* **Return to Game**: closes all "non-essential" windows.
* **Sheathe Weapons**: puts away any drawn weapon.
* **Try to get Unstuck**: tries to free your character if you are stuck on map geometry.
* **Answer Yes to Dialog**: closes any yes/no dialog as if you had clicked the "Yes" button.
* **Answer No to Dialog**: closes any yes/no dialog as if you had clicked the "No" button.