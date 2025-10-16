The Mastermind / Pet Binds tab might be missing from your Profile -- that's because you're not a Mastermind!  This tab only shows up for Mastermind Profiles, and is hidden for everyone else.  But since you're here, let's assume you have a Mastermind and you're checking out the binds.

<img alt="Mastermind / Pet Binds" src="https://github.com/user-attachments/assets/56c60716-1eb8-47f6-95ca-8975a0952cd6" />

This is how the page will look for a fresh Mastermind Profile for a Mastermind whose Primary powerset is Mercenaries.  Look at the top, and you'll see six name fields, pre-filled with the default names of the Mercenaries pets.  As you can see, four of the fields seem to be in an error state.  Let's talk about pet names for a minute.

### Pet Names

BindControl has several different Mastermind bind schemes or styles, each with a different flavor and playstyle.  In order for many of the more fiddly bits of many of these bind styles to work, they need your pets to be named uniquely.

City of Heroes, when matching against a pet name for selection and commands, uses substring matching.  That is to say, if you have pets named Inky, Blinky, Pinky, and Clyde, if you try to give a by-name command to Inky, all of Inky, Blinky, and Pinky will respond to it, because all of their names <b>contain</b> the letters "inky" somewhere.  This is hard-coded into the game and is outside of BindControl's control.

So, in order to be able to give commands by-name to your pets, it's important that they have unique names.  "Unique" in this context means just that there's <b>some</b> way to differentiate a given pet from all the others.  You could name your Mercenary pets "Soldier1" through "Soldier6" and that'll work fine because each of them has at least one character unique to its name, in this case, the 1-6 at the end of the names.  Sense?

BindControl can help you work out unique names.  If you have a name that can't be identified uniquely, it'll be highlighted in red.  You can play around with a set of possible pet names, and once BindControl has cleared the red from all of the name fields, you're all set.

Let's look at what that might look like:

<img alt="Unique Pet Names" src="https://github.com/user-attachments/assets/2c9326cf-ed8e-4978-8e81-8f6c13a6ad34" />

As you can see, we renamed one of the Soldiers to "Grunt" and one of the Spec Ops to "Spy" and now none of the fields is red.  Success!

<b>BUT</b> you still need to rename your pets in-game to match.  You can do this by hand if you like.  If you're like me, though, and like automating things, you can select a keybind that will do the renaming for you.  As you can see, I've picked <kbd>SHIFT</kbd><kbd>R</kbd> as the "Rename Pets" key.  Now, once I've written my binds out and loaded them in-game, all I have to do is summon all of my pets (very important), and then press <kbd>SHIFT</kbd><kbd>R</kbd> and they'll all be instantly named to match your BindControl configuration.  Again, this is just a convenience, and you can do the renaming by hand if you prefer.

There are two other things to notice on this page.

First, the by-name selection keys along the bottom.  As you can see, I've filled them out with <kbd>F1</kbd> - <kbd>F6</kbd>.  These simply select your pets by name, as advertised.

Second, the "Mastermind Level" slider at the bottom right.  This will configure the various binds to work with fewer pets if your Mastermind is of a lower level and doesn't have access to one or more of your possible pets yet.  If your Mastermind already has access to all possible pets, you can just leave this slider at the maximum and not think about it again.

### Mastermind Bind Style

Most of the bottom of the page is dedicated to a tabbed interface allowing you to choose one (or none) of the possible Mastermind bind styles.  Let's go over the styles one-by-one.  Note that selecting one of the tabs activates that bind style in your profile, and those binds will be written out to your bind files.

#### No Binds

<img alt="No Binds" src="https://github.com/user-attachments/assets/d3b3ed87-aa59-46fe-b176-2a7df14f4229" />

This is the default for a new Profile.  Selecting this tab means that no further binds will be added to your bindfiles beyond any that you set up in the Pet Names box at the top, that is to say, the by-name selection binds and/or the "Rename Pets" bind.  If you don't want to do anything fancy, just select this tab and call it good.

#### Sandolphan Binds

<img alt="Sandolphan Binds" src="https://github.com/user-attachments/assets/19abdf89-b914-4a65-9a71-833dff7d442e" />

The Sandolphan binds have been around since City of Villains was in beta in about 2006.  They're a set of binds that are traditionally used with the number pad, and they let you select pets by power level, as well as individually with previous / next binds.  Once individual pets or groups are selected, additional binds let you give orders to the selected pets, including changing stances, attack, go-to, and stay.  The pets can optionally give feedback on these selections and commands via one of several channels, and their chattiness can be toggle with a keybind.

Note that the game only allows you to have one thing <b>targeted</b>, which is different from these binds' concept of what pets are <b>selected</b>.  Some of the binds will switch your target, usually if the selection command picks a single pet, but, for instance, "Select Minions" will prep all of your minions to accept orders from the binds without changing your target.

Also of note:  the Sandolphan binds let you designate any combination of your pets to be <a href="https://homecoming.wiki/wiki/Mastermind_Strategy#Bodyguard">Bodyguards</a>, and to be set into Bodyguard Mode (Defensive / Follow) with a single keypress.  This is useful for high-damage situations where the Mastermind wants to spread the damage around instead of face-tanking it.

#### qwy Numpad Binds

<img alt="qwy Numpad Binds" src="https://github.com/user-attachments/assets/e4c0465f-b026-4eaa-b51d-7a6434539db7" />

The qwy Numpad Binds are an evolution of the Sandolphan binds, posted to the Homecoming Forums in 2020 by user qwy.  They offer very fine-grained and powerful control of individual pets and groups using the number pad plus the various mod keys.  Because of the complexity of the system, BindControl doesn't allow arbitrary customization of the bind keys.

The table in the center of the screen shows what the keys will do, alone and with the various mod keys.  The selector across the top will just change the informational table to show the slightly different effects / commands that the keys have depending on which pets are selected.

#### qwy PetMouse Binds

<img alt="qwy PetMouse Binds" src="https://github.com/user-attachments/assets/906ac626-b184-4e8d-996c-fe5c9c02730d" />

The qwy PetMouse binds are a later development from Homecoming Forums user qwy, offering a much simpler mouse-centric set of controls, and featuring an optional popmenu to get at deeper and more complicated functionality quickly and simply.  Selection and commands are done almost exclusively with the mouse, and the use of the <kbd>2</kbd> and <kbd>4</kbd> keys, as well as the accelerator keys that are part of the popmenu, mean that it's possible to do most of what a Mastermind wants in the course of normal gameplay while rarely moving their hands from the <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> home position and the mouse.

The "Install Popmenu" button at the top will be available if you have set up your Game Directory correctly in the Preferences Dialog.  Installing and using the Popmenu is <b>highly</b> recommended, as it makes lots of extra functionality quickly and readily available, so going to the Preferences Dialog and setting up your Game Directory is a worthwhile exercise.

Although it's possible to rebind this scheme to whatever keybinds you like, the default ones are highly recommended, at least to get used to the system at first.