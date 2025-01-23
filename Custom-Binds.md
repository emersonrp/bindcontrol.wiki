The Custom Binds tab is where much of the deeper power of BindControl lives.  Here, it's possible to make intricate binds, possibly multi-step, that perform approximately any function that's possible within the confines of the game's [slash commands](https://homecoming.wiki/wiki/List_of_Slash_Commands).  Let's take a look at the top of the tab:

![image](https://github.com/user-attachments/assets/a31851f7-9045-4a97-91d2-2513fdeabd11)

As you can see, there are three types of binds we can create here, "Simple Binds" which bind a single keypress to a series of one or more slash commands to be executed sequentially;  "Complex Binds" which can be thought of as a series of Simple Binds executed in rotation on multiple presses of a keybind; and "Buffer Binds" which can set up a keybind to buff each of your teammates and pets with one or more buffs using repeated presses of a single key per target.

Check the blue "Help" buttons to the right of each "New Bind" button for more information.

## Simple Binds

Let's get right into it, and make a new Simple Bind.  Click the "New Simple Bind" button, and you'll be prompted for a name for your bind.  Each bind needs a unique name, but it can be as descriptive as you like, so something like "Full Supergroup Mode" is not unreasonable.  Let's use that name in our example.  Type in the name and press <kbd>Enter</kbd>.

![image](https://github.com/user-attachments/assets/a81a6c35-33b1-4f2c-8950-d9058f7728ed)

BindControl has now added a new Simple Bind to your list of Custom Binds.  It's not configured yet, so the "Bind Contents" and "Bind Key" fields are highlighted in red.  We need to get both of those filled out in order to make the bind work.

First, the "Bind Contents" field.  See the little "gear" icon to the right of it?  That will launch PowerBinder, which is a tool for creating a list of slash commands to execute when the Bind Key is pressed.  PowerBinder has a lot of features, and we're not going to look at all of them right now, but later you should check the PowerBinder wiki page (_under construction_) for all the details on what it's capable of and how to use it.

Let's poke the PowerBinder button to open PowerBinder:

![image](https://github.com/user-attachments/assets/7172179f-b451-4180-b833-203420104da2)

The PowerBinder dialog consists of a list of steps to be performed when the Bind Key is pressed.  You can add any number of steps, within certain limits imposed by the game.  To add a step, you select the type of step you'd like to add by selecting something from the "Add Step" picker at the top.  Our bind is going to be for the purpose of entering Supergroup Mode with flair and panache, so let's start adding steps.

Pop up the "Add Step" picker, and select "Supergroup Mode" from the list.  It'll pop up a little dialog to configure this step:

![image](https://github.com/user-attachments/assets/eb3066a6-a9d6-44d0-a284-6de3606f2c8d)

We want this bind to put us into supergroup mode, so let's pick the "On" radio button, and click "OK."

You'll see that PowerBinder has added a step to the list:

![image](https://github.com/user-attachments/assets/62bbf9f9-c95a-4a5a-bd31-484bd462cd1f)

The read-only text field at the bottom shows what the contents of the keybind will be once PowerBinder is closed.  Currently it just contains the one command "sgmodeset 1" but let's add a couple more steps to make it interesting.  Click the "Add Step" picker again, and this time select "Costume Change."  For this step, you can select which of your character's costumes you'd like to switch to, and specify an optional costume-change emote:

![image](https://github.com/user-attachments/assets/d9f38697-a249-4d8e-9979-d1bade4a361b)

Let's change to our fourth costume, and use the "Fireworks" emote.  Set up the pickers appropriately, and click "OK" to add the step.

![image](https://github.com/user-attachments/assets/48bcccb1-b41c-4997-b9a9-6ae6c9bb0492)

Now we see the two steps we've added in the list.  The buttons on the right side of the dialog let you delete steps, move them up or down in the sequence, and edit the ones that are configurable.  Let's add one more step before we finish with PowerBinder.  Once more, click the "Add Step" picker, and choose "Window Color."  You should see a color-picking dialog:

![image](https://github.com/user-attachments/assets/7e571651-c1cc-4679-84e2-7b88afe6f5db)

This step enables us to change the overall color of the game's windows and UI.  The border around the box on the left shows what color the picker is currently set to.  Let's say your supergroup colors feature green.  Set the dialog's sliders to R: 0, G: 255, B: 0, A: 255, and take a look at the border of the box:

![image](https://github.com/user-attachments/assets/b094ec59-b15a-4a40-b23a-30de746bd101)

Go ahead and click "OK" to add this step.

![image](https://github.com/user-attachments/assets/25806501-fb0a-4d09-8773-12a471a00fca)

Now we can see our three steps in the list.  At the bottom, the Bind String is displayed: "sgmodeset 1$$cce 4 CCFireworks$$windowcolor 0 255 0 255" -- this is the actual set of commands that will be run when we press our Bind Key.  Let's go ahead and set that up and try it out.  Click "OK" on PowerBinder to get back to the Custom Binds tab.

![image](https://github.com/user-attachments/assets/474fb585-efa1-431a-b4fd-18b01ecc3da3)

You can see that the Bind Contents field now contains the commands we set up with PowerBinder.  You can click on the PowerBinder button at any point to edit your steps.  _(NOTE: you can edit the Bind Contents field directly.  This is intentional, but not recommended -- any changes you make to the field will be overwritten the next time you open PowerBinder.  A future release of BindControl will make this field read-only.)_

The only thing left to do is set up a Bind Key.  Let's make this Simple Bind use Ctrl-S -- go ahead and click the Bind Key Button, and hit <kbd>CTRL</kbd><kbd>S</kbd>.  Click "OK" and you should be ready to try out your bind!

If you haven't done so in a bit, go ahead and save your Profile so you don't lose any work.

Then, click the "Write Binds" button to write your binds out.  If you haven't read the [Getting Started with BindControl](https://github.com/emersonrp/bindcontrol/wiki/Getting-Started-With-BindControl) guide yet, go ahead and check that out for more details about using the Key Binding dialog and the Write Binds button, and how to load your binds into City of Heroes.

Go ahead and load your binds (using the Binds Reset key, or by pasting the supplied "/bindloadfile..." text into the chat input in-game).

And now, let's try it out!  Hit <kbd>CTRL</kbd><kbd>S</kbd>.  Your character should change into Supergroup Mode, changing to your fourth costume with the "Fireworks" emote, and the color of the on-screen window should change to green.

### What next?

We have an exciting and fun way to get into Supergroup Mode now, but eventually we'll want to get back into normal mode.  Let's take a look at the buttons to the right of our new Simple Bind:

![image](https://github.com/user-attachments/assets/d0bd354e-8dc3-4b3c-b9e4-f90a9d1642fc)

With these buttons, you can delete, rename, or duplicate a bind.  Instead of starting a new bind from scratch to get back out of Supergroup Mode, let's click the bottom button to duplicate this bind.  You'll be prompted to name the new bind -- let's call it "Exit Supergroup Mode."

![image](https://github.com/user-attachments/assets/6276b01a-bb06-46f0-9d5a-525e6beb4da4)

And just like that, we have two Simple Binds.  BindControl will leave the Bind Key blank when it duplicates a bind, so we'll need to assign that later, but first, let's open PowerBinder using the "gear" icon, and change around our three steps.

![image](https://github.com/user-attachments/assets/03a4381a-d50d-48ba-97db-11e39fcd6334)

This should look familiar -- it's, of course, a duplicate of the existing bind's PowerBinder configuration.

You can select a step and click the "Edit" button to change it, or just double-click the step in the list.  Let's make the following changes:

* SuperGroup mode to "Off"
* Costume Change to costume 1, no emote
* Window Color back to the game default (R: 36, G: 145, B: 255, A: 255)

Once you're done, click "OK" and you should see the changes in the new bind.  Let's poke the "Bind Key" button, and assign it Ctrl-O.

![image](https://github.com/user-attachments/assets/84c6dc63-50ab-4cd1-bfd1-8c7968b726d0)

Go ahead and save your Profile, "Write Binds," reload them into the game, and test it.  You should now be able to enter and exit Supergroup Mode, with the changes in costume and UI color, with those two keybinds.

And that's Simple Binds.  Of course, we've just touched on PowerBinder's possibilities -- there's a lot more to it, which we'll explore in a separate page.  But that's the general idea:

* Create a Simple Bind
* Configure the Bind Contents using PowerBinder
* Assign a Bind Key
* Write Binds and load them into the game
* Profit
