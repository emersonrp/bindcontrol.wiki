The Custom Binds tab is where much of the deeper power of BindControl lives.  Here, it's possible to make intricate binds, possibly multi-step, that perform approximately any function that's possible within the confines of the game's [slash commands](https://homecoming.wiki/wiki/List_of_Slash_Commands).  Let's take a look at the top of the tab:

![image](https://github.com/user-attachments/assets/a31851f7-9045-4a97-91d2-2513fdeabd11)

As you can see, there are three types of binds we can create here, "Simple Binds" which bind a single keypress to a series of one or more slash commands to be executed sequentially;  "Complex Binds" which can be thought of as a series of Simple Binds executed in rotation on multiple presses of a keybind; and "Buffer Binds" which can set up a keybind to buff each of your teammates and pets with one or more buffs using repeated presses of a single key per target.

Check the blue "Help" buttons to the right of each "New Bind" button for more information.

Let's get right into it, and make a new Simple Bind.  Click the "New Simple Bind" button, and you'll be prompted for a name for your bind.  Each bind needs a unique name, but it can be as descriptive as you like, so something like "Full Supergroup Mode" is not unreasonable.  Let's use that name in our example.  Type in the name and press <kbd>Enter</kbd>.

![image](https://github.com/user-attachments/assets/a81a6c35-33b1-4f2c-8950-d9058f7728ed)

BindControl has now added a new Simple Bind to your list of Custom Binds.  It's not configured yet, so the "Bind Contents" and "Bind Key" fields are highlighted in red.  We need to get both of those filled out in order to make the bind work.

First, the "Bind Contents" field.  See the little "gear" icon to the right of it?  That will launch PowerBinder, which is a tool for creating a list of slash commands to execute when the Bind Key is pressed.  PowerBinder has a lot of features, and we're not going to look at all of them right now, but later you should check the PowerBinder wiki page (_under construction_) for all the details on what it's capable of and how to use it.

Let's poke the PowerBinder button to open PowerBinder:

![image](https://github.com/user-attachments/assets/7172179f-b451-4180-b833-203420104da2)

The PowerBinder dialog consists of a list of steps to be performed when the Bind Key is pressed.  You can add any number of steps, within certain limits imposed by the game.  To add a step, you select the type of step you'd like to add by selecting something from the "Add Step" picker at the top.  Our bind is going to be for the purpose of entering Supergroup Mode with flair and panache, so let's start adding steps.

Pop up the "Add Step" picker, and select "SG Mode Toggle" from the list.  You'll see that PowerBinder has added a step to the list:

![image](https://github.com/user-attachments/assets/4902bcab-ca9d-4ade-a415-6a5723ae2cf2)

The read-only text field at the bottom shows what the contents of the keybind will be once PowerBinder is closed.  Currently it just contains the one command "sgmode" but let's add a couple more steps to make it interesting.  Click the "Add Step" picker again, and this time select "Costume Change."  This time, PowerBinder shows a small dialog you can use to configure this step.  In this case, you can select which of your character's costumes you'd like to switch to, and specify an optional costume-change emote:

![image](https://github.com/user-attachments/assets/d9f38697-a249-4d8e-9979-d1bade4a361b)

Let's change to our fourth costume, and use the "Fireworks" emote.  Set up the pickers appropriately, and click "OK" to add the step.

![image](https://github.com/user-attachments/assets/da2e346a-0402-4c9e-bc1c-4cebe8430dc6)

Now we see the two steps we've added in the list.  The buttons on the right side of the dialog let you delete steps, move them up or down in the sequence, and edit the ones that are configurable.  Let's add one more step before we finish with PowerBinder.  Once more, click the "Add Step" picker, and choose "Window Color."  You should see a color-picking dialog:

![image](https://github.com/user-attachments/assets/7e571651-c1cc-4679-84e2-7b88afe6f5db)

This step enables us to change the overall color of the game's windows and UI.  The border around the box on the left shows what color the picker is currently set to.  Let's say your supergroup colors feature green.  Set the dialog's sliders to R: 0, G: 255, B: 0, A: 255, and take a look at the border of the box:

![image](https://github.com/user-attachments/assets/b094ec59-b15a-4a40-b23a-30de746bd101)

Go ahead and click "OK" to add this step.



