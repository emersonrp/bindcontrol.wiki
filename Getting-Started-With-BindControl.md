So you've downloaded BindControl, and you're ready to start tinkering with keybinds for fun and profit.  Excellent, let's go!

First up, launch the program.

If you downloaded one of the binary releases, you'll just want to double-click on the program at the root of the directory -- `bindcontrol.exe` for Windows, `BindControl.app` for MacOS, or just `bindcontrol` for Linux.  You can also, of course, run the binary from the command line if you like.

If, instead, you cloned the git repository or downloaded a source code archive, it's just as easy -- assuming you have Python and wxPython correctly set up (see the instructions in the [README](https://github.com/emersonrp/bindcontrol/blob/main/README.md) for more info), you should be able to double-click on `BindControl.py` at the top level, or, at the command line, run `python BindControl.py` from inside the bindcontrol directory.

BindControl should start up, and present you with the choice to start a new profile, or load an existing one:

![BC1](https://github.com/user-attachments/assets/b369acf0-7d65-4b7b-9627-770e9038cbdd)

Assuming you didn't download a Profile from somewhere that you're wanting to use, you'll just want to click on "Start New Profile."  It'll ask you for a Profile name -- a Profile is a BindControl "document," a collection of binds that can be loaded as a group.  The typical case is that you'll want to use one Profile per character, but advanced users might end up using Profiles for different Archetypes, different specs, or as a basis for a complicated modular keybind system.  Let's start simple, and name the Profile after one of your characters.  For purposes of this document, I'm going to use "Grarr" -- my stalker from back in the day.  Enter the name, and after a short delay you'll see the BindControl UI, showing the "General" tab.

![BC2](https://github.com/user-attachments/assets/37630535-a00e-41c3-bd35-39ef54e295c8)

You can see that BindControl has loaded a few default settings, and left many open for you to set.  Your character is likely showing as a Magic Mastermind Hero, with Beast Mastery and Cold Domination.  You'll want to change these to the correct settings for your character.  Set up the Alignment, Origin, Archetype, and the various powersets and power pools appropriately, and if you're a max-level character, you might want to set up your Incarnate Powers.

![BC3](https://github.com/user-attachments/assets/72120f7a-7fba-40f5-93ef-b08e692f1438)

Go ahead and save the profile now, either from the "Profile" menu at the top, or via <kbd>Ctrl</kbd>-<kbd>S</kbd> (<kbd>Cmd</kbd>-<kbd>S</kbd> on MacOS).  Let's go see what all BindControl has to offer us!

First up, right here on the "General" tab, we have Chat Binds available.  They're preset to the game's defaults, but you can change them here to anything you want.  Let's change one of the binds, just to get a feel for how that works.  Click on the "Start Chat" button, which should currently be labeled "ENTER".  You should see the keybinding dialog pop up, ready for your input:

![BC4](https://github.com/user-attachments/assets/cbd6a03f-567a-453d-b087-b9d914d8399a)

When this dialog has keyboard focus, you can type the key, key combo, mouse click, or controller button/axis you want to bind.  The vagaries of what is and isn't possible to bind are beyond the scope of this "Getting Started" document, but feel free to tinker around with seeing what the dialog will accept.  Nothing will change until you click on the "OK" button, so play around a little.

Once you are ready to move on, hit the <kbd>DEL</kbd> key, and click the "OK" button.  You should see that the "Start Chat" button is now showing "DELETE" is selected.  This probably isn't what you want in the long run, so go ahead and click that button again, press <kbd>ENTER</kbd> in the keybinding dialog, and click "OK" again to get back where we started.


This is the core of BindControl's functionality -- selecting keyboard, mouse, and controller inputs to bind to various in-game functions.  The rest of the program has to do with creating interesting and powerful things to bind to.

Got all that?  OK, let's move on to some other general topics before we start digging into the meat of what BindControl can do.
