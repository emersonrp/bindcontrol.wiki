If you're using BindControl on MacOS or Linux, you're running City of Heroes via Wine, whether that be via the MacOS Homecoming launcher, or using something like Island Rum or Lutris.  In any case, we're going to assume for now that you have the game installed and working already -- this is just instructions for how to integrate BindControl with your existing Wine-powered City of Heroes install.

As you probably understand, filesystem paths from inside Wine are relative to a "C: drive" located in a directory somewhere on the host machine.  BindControl will need to know where this "C: drive" is, in order to write the bind files someplace that City of Heroes can find them.

Let's take a look at the Preferences dialog:

![image](https://github.com/user-attachments/assets/410bae00-1723-4957-a4b0-19c36da3a68b)

If you got here from the "Getting Started" guide, you'll notice that the Preferences dialog is different from the Windows version.  It has an additional field, "In-Game Binds Directory".  Let's discuss the difference between that field and the "Base Binds Directory".

* **In-Game Binds Directory**: this needs to be set to the Windows path, inside Wine, where you want your bindfiles to live.  The default is `C:\coh\` and you are strongly encouraged to keep that default.  Keeping that path as short as possible will avoid many frustrating problems later on when working with more advanced features of BindControl, and `C:\coh\` is about as short as can sanely be achieved.

* **Base Binds Directory**: this should be set to the host machine's path that corresponds to the path in the "In-Game Binds Directory" field.  As you can see in the screenshot, on my machine this is `/home/emerson/.wine/drive_c/coh/` -- the `coh/` directory at the root of the "C: drive" that Wine uses when running programs.

You'll need to work out where your City of Heroes install is -- the Homecoming installer and Island Rum and Tequila and Lutris and so forth all put things in different places, but you want to find the `drive_c/` directory for your install, and then (assuming you kept the default In-Game directory), point the "Base Binds Directory" at `drive_c/coh/`.  You might need to create the `coh/` directory by hand first.

Additionally, once you've found your Homecoming installation, you can fix up the "Game Directory" field at the top of the dialog, which is probably highlighted in red, assuming you haven't done this exercise before.  Point it at the directory where Homecoming itself is installed.  Note that this is not the Windows/Wine path, but the path on the host machine.

If you're having trouble finding your Homecoming installation, here are a few places to try, but this list is far from comprehensive:

| Installer | Possible Path | Notes |
| --- | --- | --- |
| Homecoming Installer - MacOS | <pre>Macintosh HD/Applications/coh/</pre> | This is the correct location for the "LaunchCat" installer that seems to be the current Homecoming MacOS offering. |
| Lutris - Linux |  <pre>$HOME/Games/Homecoming</pre> | Right-click on the game in Lutris, and select "Configure".  The path will be found in the "Game Options" tab. |
| Island Rum - Linux | <pre>/usr/local/games/coh/</pre> | |

And once you have this all set up, you're done -- you shouldn't ever need to touch these preferences again unless you move your City of Heroes installation.