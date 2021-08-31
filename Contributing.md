# Contributing
### This wiki page is only for those that wish to contribute to *Intergalactic*, if this isn't you, turn back.

Contributing to *Intergalactic* is simple, and doesn't require too many steps.

However, it still has several steps to follow:
1. Clone the repository through `git`. Don't have git?, get it [here](https://git-scm.com/).
    * Once you've cloned the repository, run `git submodule update --init --recursive` in order to restore all submodules.
2. Open `Intergalactic.sln` and build the `Intergalactic` project. You can run it in your IDE if it's convenient as well.
3. Once running it, the program will ask you for a root folder. Enter the root repository folder (in my case, it's `C:\Users\xxlen\Documents\Repositories\Intergalactic` for reference).
4. Then type in "`setup`" for the option and "`modded`" for the setup type. This initiates a full workspace setup.
5. It will then ask you for *Outworlder*'s location, enter the path to *Outworlder*'s `Assembly-CSharp.dll` file (i.e. `C:\Program Files (x86)\Steam\steamapps\common\Outworlder Playtest\Outworlder_Data\Managed\Assembly-CSharp.dll`). Make sure there's no quotation marks wrapped around the path!
6. After this, it will begin decompiling, which will take a while. It may also take some time to copy over all the files to two different folders when applying patches.
7. Once the process is done, enter the `Modded` folder and open the `.csproj`. Then make any edits you wish.
8. Now that you've made edits, you'll want to generate patch files for us to use. Do this by opening the `Intergalactic` program once more, providing the root folder specified earlier, and enter "`diff`" this time, followed by "`modded`".