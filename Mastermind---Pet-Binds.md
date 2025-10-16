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

<b>BUT</b> you still need to rename your pets in-game to match.  You can do this by hand if you like.  If you're like me and like automating things, you can select a keybind that will do the renaming for you.  As you can see, I've picked <kbd>SHIFT</kbd><kbd>R</kbd> as the "Rename Pets" key.  Now, once I've written my binds out and loaded them in-game, all I have to do is summon all of my pets (very important), and then press <kbd>SHIFT</kbd><kbd>R</kbd> and they'll all be instantly named to match your BindControl configuration.  Again, this is just a convenience, and you can do the renaming by hand if you prefer.

There are two other things to notice on this page.

First, the by-name selection keys along the bottom.  As you can see, I've filled them out with <kbd>F1</kbd> - <kbd>F6</kbd>.  These simply select your pets by name, as advertised.

Second, the "Mastermind Level" slider at the bottom right.  This will configure the various binds to work with fewer pets if your Mastermind is of a lower level and doesn't have access to one or more of your possible pets yet.  If your Mastermind already has access to all possible pets, you can just leave this slider at the maximum and not think about it again.