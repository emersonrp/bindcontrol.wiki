The Popmenu Editor allows you to work with custom [Popup menus](https://homecoming.wiki/wiki/Context_menu) that are capable of doing anything that can be done with slash commands.  Custom Popmenus can be installed in with the game's data files and triggered with a [slash command](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)) or via a macro button.

They can be used to trigger commands, but also have features for enabling and disabling menu items based on certain conditions, such as the availability of a given power, or whether a given badge or accolade has been awarded.  This allows for interesting features like, for instance, an in-game badge collecting checklist.

Many sophisticated and helpful popmenus exist out in the wild and can be found by searching historical and current City of Heroes forums and fansites.

Let's take a look at the editor:

![image](https://github.com/user-attachments/assets/90a8fe14-9b85-4c4b-8d99-0cd01527169d)

As you can see, the editor contains a basic set of instructions for use, but we're going to get more deeply into it here.  Let's look at the various parts of the editor.

_(**NOTE**:  if you didn't come here from the [Getting Started with BindControl](https://github.com/emersonrp/bindcontrol/wiki/Getting-Started-With-BindControl) guide, it's possible, even likely, that you have a banner at the top of the instructions telling you that you haven't set up the game's location in the BindControl preferences.  Click the button on the right of the banner to open the Preferences dialog.  You'll want to set up the location of your Homecoming install in the top field.  Check the Getting Started guide for more info.)_

## Menu List

![image](https://github.com/user-attachments/assets/1c51bbf7-c137-4162-93ca-b3f633a3482f)

This is the list of menus that are installed to your game directory.  Unless you've worked with popmenus before, this list is likely to be empty.

Nonetheless, let's look at a few things about it.  As you can see in the screenshot, all of the menus are listed in _italics_.  This indicates that BindControl has not yet loaded the menu into the editor.  Click on any menu item to load the menu.  For very large menus, this might take a little while.<sup id="a1">[1](#f1)</sup>

## Menu List Buttons

![image](https://github.com/user-attachments/assets/6c1c59ff-6448-4bd0-817a-9a851811cba4)

* **Create New Menu**:  start a new popmenu from scratch.  The editor will ask you for a name for the new popmenu.  Once you've given it the name, it will put the menu into the Menu List and select it for editing.
* **Import Menu File to Game Dir**:  install a new popmenu from a menu file.  You can find menu files in various forums and fan sites.
* **Delete Menu from Game Dir**:  delete a popmenu.  This will delete the menu from the Menu List and from the game directory.  If you want to reinstall it, you'll need to re-import it.




<hr>
<small><b id="f1">1</b>: There exist out "in the wild" some menus that are fantastically large, with tens of thousands of nested menu items.  Because of limitations imposed by Windows, BindControl would freeze or crash if you tried to import these.  Accordingly, BindControl will warn if you try to load a menu that's too large.  You can go ahead and try to load it at that point, but you're not likely to be delighted by the results.</small>