The Inspiration Popper binds can set up keybinds that will trigger use of a type of inspiration -- Damage, Health, etc -- without regard to location in the inspiration tray.  These binds will try to trigger any of the inspirations in the type, trying from largest to smallest, or smallest to largest, per your preference.  Let's look at the tab:

![image](https://github.com/user-attachments/assets/60d2b0f8-8660-498a-a8eb-d7a37cbcda2a)

There's a lot going on here, so let's break it down one section at a time.

## Use Order

![image](https://github.com/user-attachments/assets/66de0c77-43b2-4533-940b-65db00f69f7c)

The "Use Order" section enables using the binds for Largest-First and/or Smallest-First.

As an example, you can see in the top screenshot that Grarr has <kbd>SHIFT</kbd><kbd>S</kbd> bound to the "Large Inspirations First" Health Key.  Hitting <kbd>SHIFT</kbd><kbd>S</kbd> will result in the game trying to activate a "Resurgence" inspiration from the character's inventory.  If there are none, it will then try to activate a "Dramatic Improvement" inspiration, and failing that, a "Respite" inspiration.  The one keystroke will try all three, in that order, until it succeeds in activating one or runs out of things to try.

The "Small Inspirations First" keys will do the same thing, except in the opposite order -- it will try to activate the smallest inspiration first, and keep trying larger ones until it succeeds or fails.

You can enable either or both sets of binds.

## Options

![image](https://github.com/user-attachments/assets/fbfa5799-6a2a-434a-9855-0769ace8df95)

The "Options" section has a couple of options that affect the behavior of all of the configured Inspiration Popper keys.

"Use Super Inspirations" allows the keybinds to consider the maximum-power Super Inspirations in the list of inspirations it will try.  This means that Grarr's <kbd>SHIFT</kbd><kbd>S</kbd> Largest-First Health keybind would start with the "Perfect Health" inspiration, before moving on to the rest of the possibilities.  This option is for those who prefer to keep these more rare and valuable inspirations out of the automatic rotation and use them manually when needed.

"Enable self-/tell feedback" will have the character /tell themselves that one of the keys was pressed.  This is intended to provide useful on-screen feedback during combat.  By default, this is on, and the chat bubbles are color-coded according to the inspiration type.  You can turn this checkbox off if you find this behavior spammy or otherwise irritating.

The chat colors can be customized per-key, as we'll see shortly.  If you want to get back to the default color coding, the "Color-coded" button will reset all of the chat colors.

## Dual / Team Tabs

![image](https://github.com/user-attachments/assets/5812796d-b0bf-468a-920a-d290defe70cf)

The Single / Dual / Team / Dual Team tabs will display further keybind buttons for using the rarer dual and team inspirations.  It's in principle possible to have 44 different keybinds devoted to the Inspiration Popper to activate various types and classes of inspirations.  You probably won't end up using them all, but they're all there in case you want to use at least some of them.

## Keybind Rows

![image](https://github.com/user-attachments/assets/b9809139-dd73-43a2-9380-7218c42a7fb0)

The rows of keybinds are fairly self-explanatory.  There's a keybind button to select the key you'd like bound.  To the right, you can customize the chat bubble colors for that key by clicking on one of the colored squares.  At the far-right, the "Example Text" displays approximately what the chat bubble coloration will look like in-game.  As mentioned before, the "Color-coded" button in the Options section will revert all chat colors to the default by-inspiration-type color scheme.
