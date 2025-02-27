I've decided to create a complete install guide for [Juan's "Barrett SSRS Grenade Launcher"](https://www.moddb.com/addons/barrett-ssrs-grenade-launcher) mod, since some people have trouble installing. Hopefully this guide will help those who couldn't make the mod work previously.

I have done the steps described below in a completely fresh Anomaly install and it worked flawlessly.

## Installation steps
1. Download and install latest modded exes from here: [themrdemonized/xray-monolith](https://github.com/themrdemonized/xray-monolith?tab=readme-ov-file#read-the-instructions-please) v2025.2.25 used
    - Also download/extract the `Source code (zip)`. It does not matter where you extract it because you will need it for later.
    - Run game with (Delete shader cache ticked)

![image](https://github.com/user-attachments/assets/d020f090-4b89-4bd3-bb72-5b40c191759b)

2. Install [BaS](https://www.moddb.com/mods/stalker-anomaly/addons/boomsticks-and-sharpsticks) ⚠️**DO ONLY STEP 1 FROM THEIR INSTALLATION GUIDE**⚠️ 
    - Run game with (Delete shader cache ticked)
3. Replace `gamedata` folder with the one from the previously downloaded `Source code (zip)`. Overwrite everything if asked.
 
![image](https://github.com/user-attachments/assets/56c47a00-acb4-4536-8764-4e59daa5315a)

4. Install `Barrett SSRS Grenade Launcher` via MO2 from -> [ModDb direct download link](https://www.moddb.com/addons/start/286339) or [ModDb mod page](https://www.moddb.com/addons/barrett-ssrs-grenade-launcher)
5. Run game in debug and spawn in the gun to test it. (G.A.M.M.A. users you guys might get `uni_anim_core` crash. Check bottom of the page for a fix)

## Q&A Troubleshooting
* Q: **Animations and sounds play, but gun shoots nothing. What's wrong?**
* A: The engine class probably didn't register. This can happen due to multiple reasons.

    - `class_registrator_modded_exes.script` is missing from `Anomaly\gamedata\scripts` folder. Make sure you have it. You can find it in the downloaded `Source code (zip)` you downloaded as part of step one.

* Q: **When opening inventory it crashes immediately with the following error message:**

**`153\gamedata\scripts\z_item_icon_info.scripts:386: attempt to index local 'bar_pos' (a nil value)`**

* A: This stems from a mod for which I don't know the exact name sadly. It's the one responsible for this weapon part health display feature:

![image](https://github.com/user-attachments/assets/af5a6857-3eb7-41d3-817e-7266581e539b)

Now I had this error pop it's head up when developing the modded exes and I'm pretty sure it was solved by simply replacing the `Anomaly\gamedata` folder with the one downloaded as part of step 1.

* Q: **Whenever I shoot my GL it randomly unscopes and I don't know why.**

* A: You my friend probably have the [Weapon Cover Tilt (WCT)](https://www.moddb.com/mods/stalker-anomaly/addons/weapon-cover-tilt-inertia) mod installed. Check this section out [Weapon Cover Tilt fix for SSRS](https://github.com/Bence7661/stalker-ssrs-user-manual/edit/main/README.md#weapon-cover-tilt-fix-for-ssrs)

***

## G.A.M.M.A. known issues for Juan's guns & fixes
**Disclaimer:** This part is basically ripped straight from Juan's DC mod postings pinned messages.

* Q: **I get `uni_anim_core` crash when trying to load game:**

* A: Delete the "scripts" folder of the gun you installed that's giving you the problem. or download [this](https://drive.google.com/file/d/1A_7xn5r_R7re4XFzyqkTOWSsMoZL-oBZ/view?usp=sharing) patch (this fix was not made by me. I will not disclose the name of the original creator for privacy reasons.) and put it at the bottom of your load order.

* Q: **My ammo counter is missing! What do?**

* A: Delete the "scripts" folder of the gun you installed that's giving you the problem.
