The Popmenu Editor allows you to work with custom [Popup menus](https://homecoming.wiki/wiki/Context_menu) that are capable of doing anything that can be done with slash commands.  Custom Popmenus can be installed in with the game's data files and triggered with a [slash command](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)) or via a macro button.

They can be used to trigger commands, but also have features for enabling and disabling menu items based on certain conditions, such as the availability of a given power, or whether a given badge or accolade has been awarded.  This allows for interesting features like, for instance, an in-game badge collecting checklist.

Many sophisticated and helpful popmenus exist [out in the wild](https://forums.homecomingservers.com/topic/20987-the-consolidated-list-of-popmenus/) and can be found by searching historical and current City of Heroes forums and fansites.

Let's take a look at the editor:

![image](https://github.com/user-attachments/assets/45c3dd39-7e29-40a5-b820-228ac09cc31f)

As you can see, the editor contains a basic set of instructions for use, but we're going to get more deeply into it here.  Let's look at the various parts of the editor.

_(**NOTE**:  if you didn't come here from the [Getting Started with BindControl](https://github.com/emersonrp/bindcontrol/wiki/Getting-Started-With-BindControl) guide, it's possible, even likely, that you have a banner at the top of the instructions telling you that you haven't set up the game's location in the BindControl preferences.  Click the button on the right of the banner to open the Preferences dialog.  You'll want to set up the location of your Homecoming install in the top field.  Check the Getting Started guide for more info.)_

## Menu List

![image](https://github.com/user-attachments/assets/80911e3b-6fb9-47ce-ac18-880be2cded10)

This is the list of menus that are installed to your game directory.  Unless you've worked with popmenus before, this list is likely to be empty.  Nonetheless, let's look at a few things about the list for future reference.

You can see in the screenshot each menu is listed in _italics_.  This indicates that BindControl has not yet loaded the menu into the editor.  Click on any menu item to load the menu.  For very large menus, this might take a little while.

As we'll see later, any menu in **bold** text contains unsaved changes.

## Menu List Buttons

![image](https://github.com/user-attachments/assets/6c1c59ff-6448-4bd0-817a-9a851811cba4)

* **Create New Menu**:  this will start a new popmenu from scratch.  The editor will ask you for a name for the new popmenu.  Once you've given it the name, it will put the menu into the Menu List and select it for editing.
* **Import Menu File to Game Dir**:  this will install a new popmenu from a menu file.  You can find menu files in various forums and fan sites.
* **Delete Menu from Game Dir**:  this will delete a popmenu from the Menu List and from the game directory.  This can't be undone -- if you want to reinstall it, you'll need to re-import it or rebuild it from scratch.  Be careful!

## Popmenu Buttons

![image](https://github.com/user-attachments/assets/d2d1cf2c-2225-4f9d-9c1e-4b017b1253b5)

You can see in the above screenshot that we've clicked on the "BadgeList" popmenu, in the list on the left, and so now it's loaded into the editor.  Up top you can see three buttons:

* **Test "BadgeList"**:  this will pop up the editable popmenu.  We're going to get to that in a moment when we discuss actually editing menus.
* **Write Menu**:  this will write the current state of the menu back to the file in the game directory, ready to be used in-game.  This will overwrite the existing file.
* **Generate Macro**: this will display a short string of text for you to paste into the game, which will create a macro button in a free spot on one of your power trays that will trigger the popmenu:

![image](https://github.com/user-attachments/assets/17f3795d-dc43-4667-a249-f30a04b4be7c)

## Editing Popmenus

In order to edit a popmenu, you click on the Test button at the top.  The popmenu will pop up, and you can navigate it just like you would a real one in-game.  Left-clicking on the popmenu items won't actually do anything, but is harmless.  Here's how it looks when you're exploring a popmenu:

![image](https://github.com/user-attachments/assets/115021ae-a0bb-46af-a8b2-6bb37992d271)

At any point, you can right-click on a menu item to pop up a context menu:

![image](https://github.com/user-attachments/assets/3b57c26c-06b7-4700-8249-053d9e270d2e)

Here, the "Apocalyptic" menu item has been right-clicked, and the context popup will affect it.  On the context menu:

* **Edit**: this will open a small editor dialog, which will be different depending on the type of menu item.
* **Delete**: this will remove the menu item completely.
* **Move Up** / **Move Down**: these are for rearranging items within the menu.
* **Insert**: this will allow you to insert a new menu item after the one you've clicked on.  We'll discuss the various types of menu items next.

## Popmenu Items

Popmenus can have several different types of items in them.  As an overview:
* **Submenu**: a named item which will pop up a separate submenu to the right.  The submenu can contain any menu items you like, including additional layers of submenus.
* **Title**: a line of bold text, useful for labeling submenus or related groups of menu items.  Clicking on a title does nothing.
* **Divider**: a horizontal line in the popmenu, typically for separating groups of related items.
* **Option**: a named item that, when clicked, will execute a given slash command, such as activating a power or changing costume.
* **LockedOption**: similar to an **Option**, but able to check certain conditions to decide whether the menu item is enabled to be clicked on.  Conditions can include whether a given power is on cooldown, whether a given badge is owned by the character, and more.  We'll discuss this in greater depth below.

Let's look at what these look like in-game:

![image](https://github.com/user-attachments/assets/866e9c3f-056a-4046-8312-c6b071200458)<br>
<sup>(source: <https://forums.homecomingservers.com/topic/25097-topic-replaced-commands-popmenu-including-long-range-teleport-available-zones/>)</sup>

At the top of the main menu is a **Title** entry, "Commands" -- you can see that it's bold/heavy text and centered.  Directly below that is a **Divider**, showing as a thin horizontal line.

Going down from there are a number of **Submenu** items, with the little &#9654; on the right side indicating there are subitems.  The "Fast Travel" submenu is selected, and its submenu is popped up to the right.

The right side submenu is composed of **Option** and/or **LockedOption** items, separated by a couple of **Divider** items.

You can see that the **Submenu**, **Option**, and **LockedOption** items can have hotkeys defined for them, which are in white text to distinguish them from the light-blue of the normal text.  Pressing one of those keys while the popmenu is showing will activate that item, either displaying a submenu, or running the slash command associated with an **Option** / **LockedOption**.

Addiionally, **LockedOption** items can have icons associated with them, as you can see in the submenu.

## Options and LockedOptions

As you can see, Options and LockedOptions contain most of the useful and interesting functionality of popmenus.  Let's look at how the editor works with them.

When you use the right-click menu to insert a new Option, or to edit an existing one, you'll get a small editing dialog.  Here's an example of an Option being edited:

![image](https://github.com/user-attachments/assets/150076de-2387-4c45-9883-e58a074b3e7c)

The Name of the Option is "Ouroboros Portal".  This is how it will appear in the popmenu.  The "&" before the initial "O" turns that letter into a hotkey, so in this case, when the menu is open in the game, you can either click on the menu item to activate it, or just hit the <kbd>O</kbd> key.  You can put the "&" before any letter in the name.

The Value of the Option is the slash command that will be run, in this case, "PowExecName Ouroboros Portal".  Note that you don't put the initial "/" before the slash command.  When you click on the item, or press its hotkey, it will be just as if you'd typed "/powexecname Ouroboros Portal" into the chat field.

That's all there is to Options - a Name and a Value, with an optional hotkey.  Let's move on to LockedOptions.

![image](https://github.com/user-attachments/assets/d306098f-7ecc-449f-9b63-a37c4951fab8)

There's a lot more going on here, though each particular LockedOption usually doesn't use much of it.  Let's look at each of the fields that are available here:

* **DisplayName**: this is just like the Name field for an Option -- it's what will appear in the menu.  Using "&" to define a hotkey is supported.
* **Command**: this is identical to the Value field for an Option.  When the LockedOption is clicked, whatever is in this field will be executed as a slash command.
* **Icon**:  the internal name of any of the [thousands of in-game icons](https://homecoming.wiki/wiki/Macro_image_(Slash_Command)).  If set, this will put the specified icon on the left side of the menu item, as you saw in the above screenshot.

"But wait, there's no Command there!"  That's right.  This LockedOption doesn't actually do anything.

LockedOptions are "Locked" because they can check several different conditions to determine whether the menu item is enabled or disabled.  In this case, the "Badge" field contains "VanguardCoOpTF" which is the internal name of the "Apocalyptic" badge.  If the character has this badge, the menu item will be enabled, otherwise it'll be disabled.  This means that with this popmenu, it's possible to browse a giant organized list of badges in-game, and see at a glance which ones have been earned and which ones still need to be worked on.

If there were a Command in this LockedOption, it would only be able to be activated if the character had earned the "Apocalyptic" badge.

Make sense?  Let's look at the remaining fields, which determine whether the LockedOption is enabled or disabled:

* **Authbit**: a legacy condition, having to do with purchases at the NCSoft Store.  BindControl supports it so that old popmenus continue to work with the editor.  On Homecoming servers, this condition is always True for [any valid value](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)/List_of_Authbit_Identifiers).
* **Badge**: checks whether the character has earned the given badge.  The internal name for the badge needs to be used, which can be [looked up online](https://homecoming.wiki/wiki/Settitle_(Slash_Command)/listing).
* **RewardToken**: checks if the character has earned one of a set of [emotes earnable in-game](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)/List_of_RewardToken_Identifiers).
* **StoreProduct**: a legacy condition, having to do with purchases at the Paragon Store.  BindControl supports it so that old popmenus continue to work with the editor.  On Homecoming servers, this condition is always True for [any valid value](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)/List_of_StoreProduct_Identifiers).
* **PowerReady**: checks a given power as to whether it's ready, ie, if the power is not currently on cooldown.  Uses the internal power name, which you'll need to [look up online](https://cod.uberguy.net/html/index.html).
* **PowerOwned**: checks whether the character has the named power.  Again, uses the internal power name.

The "search" buttons to the right of each field will open your webbrowser to the appropriate page for looking up possible values for that field.

At least one condition must be specified.  (If you don't need an enable / disable condition, you'd be better off using just an Option.)

So that's LockedOptions -- a name, one or more conditions describing whether the menu item is enabled or disabled, and optionally an icon and/or a command to be executed.  There's a lot of fiddliness in there about needing to use the game's internal names of things, but all of these are available online in the Homecoming wiki, among other places.

## Further Reading

There are a number of online resources for exploring what's possible with popmenus.  Also, popmenu files are just specially-formatted text files, so they can be opened up with a text editor of your choice.  Examining the innards of existing popmenus is a great learning exercise.

Some good resources I've found online:
* [Popmenu (Slash Command) at homecoming.wiki](https://homecoming.wiki/wiki/Popmenu_(Slash_Command)) - a great high-level discussion of the capabilities of popmenus and the format of the files.  Contains a fairly thorough description of the minutiae of LockedOptions.
* [The Consolidated List of Popmenus](https://forums.homecomingservers.com/topic/20987-the-consolidated-list-of-popmenus/) -- this was linked above, but in case you missed it, this thread contains many useful and interesting popmenus that the community has created.
* [Shenanigunner's CoX Technical Reference Guide](https://www.shenanigunner.com/#TechGuide) -- (PDF format) a fantastically in-depth discussion of just about everything about the arcana of the game's interface.  Contains sections on keybinds, macros, popmenus, and more.  Highly recommended for those curious about this sort of thing.