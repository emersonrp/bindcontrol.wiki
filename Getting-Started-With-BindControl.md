So you've downloaded BindControl, and you're ready to start tinkering with keybinds for fun and profit.  Excellent, let's go!

First up, launch the program.

If you downloaded one of the binary releases, you'll just want to double-click on the program at the root of the directory -- `bindcontrol.exe` for Windows, `BindControl.app` for MacOS, or just `bindcontrol` for Linux.  You can also, of course, run the binary from the command line if you like.

If, instead, you cloned the git repository or downloaded a source code archive, it's just as easy -- assuming you have Python and wxPython correctly set up (see the [instructions in the README](https://github.com/emersonrp/bindcontrol/blob/main/README.md#running-from-source) for more info), you should be able to double-click on `BindControl.py` at the top level, or, at the command line, run `python BindControl.py` from inside the bindcontrol directory.

BindControl should start up, and present you with the choice to start a new profile, or load an existing one:

![BC1](https://github.com/user-attachments/assets/b369acf0-7d65-4b7b-9627-770e9038cbdd)

Click on "Start New Profile."  It'll ask you for a Profile name -- a Profile is a BindControl "document," a collection of keybinds that can be loaded as a group.  The typical case is that you'll want to use one Profile per character, but advanced users might end up using Profiles for different Archetypes, different specs, or as a basis for a complicated modular keybind system.

Let's start simple, and name the Profile after one of your characters.  For purposes of this document, I'm going to use "Grarr" -- my stalker from back in the day.  Enter the name, and after a short delay you'll see the BindControl UI, showing the "General" tab.

![BC2](https://github.com/user-attachments/assets/37630535-a00e-41c3-bd35-39ef54e295c8)

You can see that BindControl has loaded a few default settings, and left many open for you to set.  Your character is likely showing as a Magic Mastermind Hero, with Beast Mastery and Cold Domination.  You'll want to change these to the correct settings for your character.  Set up the Alignment, Origin, Archetype, and the various powersets and power pools appropriately, and if you're a max-level character, you might want to set up your Incarnate Powers.

![BC3](https://github.com/user-attachments/assets/72120f7a-7fba-40f5-93ef-b08e692f1438)

Go ahead and save the profile now, either from the "Profile" menu at the top, or via <kbd>Ctrl</kbd><kbd>S</kbd> (<kbd>Cmd</kbd><kbd>S</kbd> on MacOS).  Let's go see what all BindControl has to offer us!

## The Keybinding Dialog

First up, right here on the "General" tab, we have Chat Binds available.  They're preset to the game's defaults, but you can change them here to anything you want.

Let's change one of the binds, just to get a feel for how that works.  Click on the "Start Chat" button, which should currently be labeled "ENTER".  You should see the keybinding dialog pop up, ready for your input:

![BC4](https://github.com/user-attachments/assets/cbd6a03f-567a-453d-b087-b9d914d8399a)

When this dialog has keyboard focus, you can type the key, key combo, mouse click, or controller button/axis you want to bind.  The vagaries of what is and isn't possible to bind are beyond the scope of this "Getting Started" document, but feel free to tinker around with seeing what the dialog will accept.  Nothing will change until you click on the "OK" button, so play around a little.

Once you are ready to move on, hit the <kbd>DEL</kbd> key, and click the "OK" button.  You should see that the "Start Chat" button is now showing "DELETE" is selected.  This probably isn't what you want in the long run, so go ahead and click that button again, press <kbd>ENTER</kbd> in the keybinding dialog, and click "OK" again to get back where we started.


This is the core of BindControl's functionality -- selecting keyboard, mouse, and controller inputs to bind to various in-game functions.  The rest of the program has to do with creating interesting and powerful things to bind to.

Got all that?  OK, let's move on to some other general topics before we start digging into the meat of what BindControl can do.


## The Preferences Window

Let's make sure a few things are set up correctly before we get to the fun part.  From the "Profile" menu, select the "Preferences" menu item:

![BC5](https://github.com/user-attachments/assets/fe2a7d6f-6849-42fa-99cc-9cac81700db8)

The top two entries have to do with your Homecoming installation.  If your game is installed at the standard location, C:\Games\Homecoming, everything will look fine.  If your game is installed somewhere else, the top "Game Directory" field will probably be highlighted in red.  In this case, go ahead and hit the little "..." button to the right of the field and select the directory where Homecoming is installed.  Also, make sure the "Game Language" picker is correct for your game install.

The "Base Binds Directory" field selects where BindControl is going to write your keybind files.  Because of limitations in the game client, it's recommended to keep this path as short as possible.  For this reason, keybinds are often kept at C:\coh\.  Another, slightly less optimal place, might be C:\Games\binds\.  Pick any place that suits you, but know that if you store the keybinds at C:\Users\username\Games\Homecoming\keybinds\ or something, you'll end up with frustrating errors later when using some of BindControl's features.

The "Binds Reset Key" is an important thing to know.  Some of the more complicated features of BindControl, like the Speed on Demand binds, do a lot of heavy lifting behind the scenes on every keypress.  Sometimes because of network lag or CPU spikes or other ephemera, the keybinds can get into a confused state.  The Binds Reset Key will reset all of the keybinds to a known-good state, and stop all movement.  <kbd>CTRL</kbd><kbd>R</kbd> is the default.

Each of the other checkboxes and fields on the "General" tab alter the behavior of BindControl in minor ways.  Hovering over the checkboxes and fields will show tooltips with more information, or check the Manual (under the "Help" menu) for more detailed information.  For now, I recommend you leave them set to the defaults.

The other two tabs, "Controller" and "Debug" can be left alone for now.  Check the Manual for more information on what's in there.

Go ahead and hit "OK" to apply any changes you made and close the Preferences Dialog.

## The Button Bar

At the bottom of the main window, you'll see three buttons:

![BC6](https://github.com/user-attachments/assets/b6dc1382-ee20-4fd1-9e11-5ee3962b94ea)

* In the center, the "Write Binds" button is the most important button in BindControl.  Pressing this will write out this Profile's configured keybinds to the appropriate directory, ready to be loaded into the game.  Doing this takes almost no time, and has no downside, so you should feel free to iterate -- tinker with your Profile (save often!), Write Binds, load the binds into the game, test, repeat.  You can do this without even closing the game with judicious use of <kbd>ALT</kbd><kbd>TAB</kbd>.  You'll be poking this button a lot.

* To the left, the "Set Binds Location" button will let you choose the specific directory where BindControl will save this profile's keybinds.  Unless you're doing a lot of fiddling around with directories and Profiles and so forth, you probably will never need to mess with this.

* To the right, the "Delete All Binds" button will clear all of BindControl's files out of the Profile's Bind Location.  This can be useful if you end up disabling some binds that you were previously using and want to keep your Bind Location clean.  BindControl will only delete files that it writes, so if you end up keeping other files in your Binds Location, they *should* be safe, though this might not be the best practice.  In any case, "Delete All Binds" will remove the keybind files, and then a subsequent "Write Binds" will put a fresh copy out there.  You might never use this, but it's there if you want it.

## Moving Ahead

And that's how it works -- you configure your Profile, and then "Write Binds" and load them into the game.  It's a simple workflow, but there's a lot of depth to the things that are possible in the various tabs BindControl has.  Let's go ahead and start looking at each tab.  Feel free to skip over any that don't seem interesting to you.
