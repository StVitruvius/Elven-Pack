The Elven Package
-----------------
Version 1.0

A Mod for Baldurs's Gate II


Table of Contents
-----------------
I   - Introduction
II  - Installation
III - Uninstallation
IV  - The Mod and what it does
V   - Compatibility
VI  - Known Issues
VII - Support
IIX - Changes
IX  - Thanks


I   - Introduction
------------------
The Elven Racial Pack aims to add more variety to Elven players by adding Elven-specific Kits, Items,
quests ect.


II  - Installation
------------------

To install this mod, unzip the file to your BG2 directory. The default path would be
something like:

c:\Programs\Black Isle\Baldur's Gate II

There should now be the following files and directories in your BG2 directory:

elven_pack\ 		[A new directory containing mod-files and backup-files]
setup-elven_pack.exe	[The program installing the mod]

To install the mod, open the file setup-elven_pack.exe and follow the on-screen instructions.


III - Uninstalling
------------------

To uninstall the mod, simply reopen setup-elven_pack.exe and follow the instructions.
The WeiDU installer will automatically recreate the original game files from the directory
/elven_pack/backup when uninstalling.


IV  - The Mod and what it does
------------------------------

This mod adds kits for Elves characters and some custom portraits and sounds to
Baldur's Gate II.

Bladesinger:
        Elves with a special talent in magic, martial arts, singing and dancing are sometimes trained in this special style
        of combat. The Bladesinger relies mostly on spells effecting their melee capability, but should none regardless not be
        underestimated. They can become as potent a mage as any other elf.
        This is a Fighter/Mage Kit. As you cannot create a Multi Class Kit, I've created a Fighter Kit,
        that once the game starts changes your class to a Fighter/Mage.

        The Kit bonuses are as follows:

	Advantages:
                   - +1 THAC0 and +1 damage at first level
                   - +1 AC at first level and each sixth level afterwards
                   - Gains a "Defensive Spin" at first level and each fourth level afterwards
                   - Gains an "Offensive Spin" at first level and each fourth level afterwards

        Disadvantages:
                    - +2 Casting Speed
                    - Receives NO spells at the beginning of the game
                    - Cannot become proficient in two-handed weapons or missile weapons before after the game starts
                    - Has a very limited use of weapons
                    - Must be a Sun or a Moon Elf



        Defensive Spin: Lasts 24 seconds granting -1 AC per level not exceeding -10, but roots the
                        character to the spot.
        Offensive Spin: In a 24 second duration, this spin grants the Bladesinger a +2 to hit, +2
                        damage and an extra attack. Further, all attacks deals maximum damage.

Elven Knight:
        Elven Knights are chosen from the elite of the elven fighters. They are chosen for their skill at arms,
        loyalty and their virtue. Trained in fighting both orcs and Srii-Tel'Quessir (Drow) they're expected to readily
        answer the call of their liege and maintaining a strict moral code.

        This is a Fighter Kit with the following bonuses:

        Advantages:
                   - +1 to hit and damage every third level
                   - Gains Favoured Enemy: Orc
                   - Gains Favoured Enemy: Elf

        Disadvantages:
                   - Must be of Good Alignment
                   - Must be Elf
        
Wilderness Runner
        There are rangers, and then there are rangers. Elves are uniquely connected with the rhythms of the forests, some more 
        deeply than others. Only those who have chosen to become rangers may elect to become more fully part of the forest. 
        They are called Wilderness Runners.

        Advantages:
        - Gains ability to set traps at 1st, 6th 11th level etc.
        - Gains ability to Track at 1st level

        Disadvantages:
        - -2 to Reaction adjustment
        - Must be of Good Alignment
        - Must be an Elf

Spellfilcher
        This mage/thief is adept at breaking into wizards domiciles to purloin magical goods, particularly spellbooks and rare 
        spell components. Through a strange inner talent, the spellfilcher has an amazing ability. Role. When there is a 
        magical trap to be disarmed or magical treasure to be gotten, the Spellfilcher is the one to do it. Trained from her 
        early years, the Spellfilcher uses an innate magical ability to locate and disarm traps that would victimize another.

        Advantages:
        - Can use Detect Magic 1/day pr. level
        - Can use Identify 1/day pr. 4 levels
        - +10 % to Find Traps at 1st level
        - +5 % to Find Traps at 5th, 9th, 13th level ect.

        Disadvantages:
        - Must be an Elf
        
Huntsman
        Although some call them bounty hunters, the Huntsmen know better. Their chief joy in life is the hunt, and they have 
        trained themselves in the ways of life: fighting and stealth. A Huntsman is at home both the city and the wilderness. 
        His job is to track down errant wrongdoers and bring them to justice. He can be good, evil, or neutral; he may 
        ethically bring criminals to face the law or hunt them just for the money. Whether he is goog or not good, his 
        motivation is more the thrill of the hunt than material gain.

        Advantages:
        - +10 % to Move Silently
        - +10 % to Hide in Shadows

        Disadvantages:
        - -2 to Reaction adjustment
        - Must be an Elf

Infiltrator
        The Infiltrator is the very model of an elf scout. Whether in urban or wilderness situations, the Infiltrator is the 
        master of stealth and disguise. When elves need quick and reliable information with a minimum of fuss, they call on an 
        Infiltrator. The Infiltrators' motto is "If it's a secret, it's not." Sometimes, the Infiltrator will gain information 
        simply for the sheer joy of knowing it. Although this is a typically elven trait, only the Infiltrators go to such an 
        extent to learn a secret.

        Advantages:
        - +10 % to Lockpicking at 1st level
        - +10 % to Find Traps at 1st level
        - +5 % to Move Silently at 1st, 5th, 9th level ect.
        - +5 % to Hide in Shadows at 1st, 5th, 9th level ect.

        Disadvantages:
        - Must be an Elf

Elven Paladin
      This is still purely a test Kit!


V   - Compatibility
-------------------
I know the mod is compatible with both SoA and ToB. I've until now only tested using these two.


VI  - Known Issues
------------------

1. The Spellfilcher Kit: The Spellfilchers bonuses are added twice at character generation. 
This is due to the Thief-kit adding bonuses for the different levels when creating the character. When the game starts, and the script changes the Thief to a Mage/Thief, the Thief-level is set to "0". As the player levels up, all the level-dependend bonuses are added again.


VII - Support
-------------
In case of bugs, suggestions, comments or anything else, I can be contacted on the forums of Gibberlings3.net
by searching for St_Vitruvius.


IIX - Changes
-------------

v1.0  - Proof reading. 

v0.97 - Updated WeiDU to support BG:EE, BG2:EE and SoD.

v0.96 - Added Casting Speed penalty to the Bladesinger Kit
      - Corrected AC bonus for the Bladesinger Kit: Now only gaining +1 pr. 6/th level (not +2)  and it stacks with armor
      - Added Spellfilcher Kit
      - Added Wilderness Runner Kit
      - Added Huntsman Kit
      - Added Infiltrator Kit
      - Added option to choose which Kits to install


IX  - Thanks
------------
Without help and inspiration from all the various modding communities, this mod would never have been possible.
A special note should go to the modders behind TDD, as they had allready created a Bladesinger Kit for their mod. My version
is inspired by their work, though the result is different.

Aditionally I would like to express my sincerest appreciation to all the users of the G3-forums, as they've been the most
bothered with all my silly questions.