![BC3](https://github.com/user-attachments/assets/72120f7a-7fba-40f5-93ef-b08e692f1438)

If you started with the [Getting Started with Bindcontrol](https://github.com/emersonrp/bindcontrol/wiki/Getting-Started-With-BindControl) guide, you've seen the General tab already, but let's go over it in more depth.

## Powers Box

![image](https://github.com/user-attachments/assets/80b8958e-9e43-47aa-b9f5-920ca610732b)

The Powers box is where you set up the basic information about the character this Profile is being used for.

* The "Alignment" and "Origin" pickers are basically cosmetic, decorating the "Profile" box to make it easier to see at a glance which character you have loaded.
* The "Archetype" picker sets up a lot of things throughout the UI and functionality of BindControl.  It informs what powers are going to be available when selecting powers for more complicated keybinds.  We'll get into that more in the "Custom Binds" tab, but for now, be sure you have at least the "Archetype" picker set up correctly.
* The "Primary" and "Secondary" pickers also inform which powers are available in the deeper parts of the BindControl UI, as well as setting up various defaults for Mastermind pets and so forth.
* Similarly, the "Epic" and "Power Pool" pickers help BindControl decide what powers to make available for binding.  The "Power Pool" pickers don't all need to be filled in, of course, if your character doesn't have four Power Pools -- just set it up to match your actual power picks.

## Incarnate Powers Box

![image](https://github.com/user-attachments/assets/78705e90-6b63-411e-8826-c2010fe787cc)

IF your characters is max-level, you'll want to fill in the Incarnate Powers you usually have slotted.  This, again, will inform BindControl of what powers to make available for binding, down in the Custom Binds tab and other places.

_(NOTE:  In a future revision of BindControl, it's planned to make reslotting sets of Incarnate Powers possible with keybinds, and this UI will change at that point.  For now, BindControl assumes you use one set of Incarnate powers all the time.  It's in principle possible to make multiple Profiles that differ only in their Incarnate Power picks, and switch between them with keybinds.  We'll cover this in the discussion of the Custom Binds tab.)_

## Typing Notifier

![image](https://github.com/user-attachments/assets/bad1c619-e0bd-4e6e-b1d4-6435b4922917)

The Typing Notifier is a small quality-of-life hack for when you're chatting with friends and teammates.  If enabled, the "Start Chat" bind will place an idle message, "typing" by default, over your character's head when you start a new chat.  This can often alleviate confusion when someone goes idle for a short while, by letting everyone around know that they're currently typing something, not afk or disconnected.

If you enable the Typing Notifier, "Start Chat" becomes "Start Chat (with Notifier)" -- this is the only keybind that currently supports the Notifier, though it's possible other binds will support it in a future release of BindControl.

![image](https://github.com/user-attachments/assets/cd775851-a3b5-409c-bfe1-82559f4e98bf)

## Chat Binds

![image](https://github.com/user-attachments/assets/4b402064-f0a3-44d1-8de9-324debe533cd)

These binds are initially set to the game's default settings for them, but you can change them here if it suits you.  They include:

* **Start Chat (optionally with Typing Notifier)**:  this will activate the chat input, ready for you to type into the currently-selected chat channel.  The Typing Notifier will display over your head, if it's enabled.
* **Start Chat (with "/")**:  this will activate the chat input and pre-fill it with a single "/".  This function is usually bound to the "/" key, so that you can start typing in slash commands directly, instead of having to activate chat and then type the initial "/" of the slash command.  This saves just one keystroke each time but is a nice quality of life function for people who use slash commands a lot.
* **Begin Emote**:  Similarly, this activates the chat input and pre-fills it with "/em", speeding up the entry of freeform emote strings.  RP players like this bind a lot.
* **AutoReply to incoming /tell**: this will start a /tell back to the last person that sent you a /tell.  This makes private chats simpler and quicker.  Remember to make sure your reply is going where you think it is -- it's easy to forget or not notice who actually sent you the last /tell you received.  Recall also that some keybinds will send you a /tell from yourself!
* **Send /tell to current target**:  Just what it says, this will start a private /tell to whomever you have targeted.
* **Pop up QuickChat menu**:  The QuickChat menu is the popup menu that appears when you click on the little "speech bubble" icon at the right of the chat input field, that contains a hierarchical menu of emotes, as well as menu items for adjusting your character's notoriety.

![Quickchat2](https://github.com/user-attachments/assets/0c281477-6281-4ebe-8e38-44f3b5e18fb8)
