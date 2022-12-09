This page will discuss how to modify existing Dynasty Saves for added new features.

This page assumes users have a basic or good knowledge of DB Editing save files. You will need Madden Xtreme DB Editor to perform this activity. If your saves are within *.ps2 files, you will also need MyMC to extract saves. It's recommended to use Memory Card Folders within your emulator for ease of editing in the future.

Please perform these mod changes AFTER the national championship game but BEFORE entering the off-season. This is the most sure-fire time in a dynasty to make the mods work without issues.

# Expanded Transfer Activity

The NEXT 23 V12.1 and newer has modified game code that allows up to 1524 transfers per season! Now, this is unlikely to ever hit this amount, but this code change helps balance out transfers across the entire 120 team league instead of focusing it all on the top of the alphabet. In addition, we opened up the restrictions for transfer in general to expand transfers from normally 30 in the original game to about 50 or 60 in the V12 to quantities in the hundreds in V12.1 and newer! 

This guide will show you how to modify your save to enable this transfer activity. If you are starting a new save from 12.1 and newer, this is already built-in and not necessary.

First off, download this CSV file. It is used to modify your dynasty save.

[TRAN.csv](https://github.com/h4wduk3n/NCAA06Next/files/10050856/TRAN.csv)

1. Open your dynasty save in DB Editor, and load the TRAN table. This is located near the end of the save database.

2. In DB Editor's top menu, click CSV, then IMPORT. 
![image](https://user-images.githubusercontent.com/24241868/202930340-b2645918-8f50-45c0-b2b8-9a5955dbf373.png)

3. Find the TRAN.CSV file from above, and select it. This will import the TRAN table in your save with 1524 rows of 0's.

4. Now, highlight every row in the TRAN table, by clicking on the very top row, holding SHIFT, and scroll down and choose the bottom row. Every table should be highlighted BLUE now.

5. Right click on your mouse, and select DELETE RECORDS.
![image](https://user-images.githubusercontent.com/24241868/202930413-60c2c224-c5af-4bc6-8339-18dfc81013e9.png)

6. The table should be clear now. At the bottom of DB Editor, the Capacity should read 1524.
![image](https://user-images.githubusercontent.com/24241868/202930427-220c3602-65b0-466a-ab78-d6e3a171a6c5.png)

7. Save the database, and you're ready for transfer activity!


# Reduction of Conferences

One thing you can do, and this is not required, is to reduce the two independent conferences into one. In the NCAA NEXT 23 mod, there is an Independent conference with Notre Dame in it, and an independent conference with Army in it, by default. We have discovered a way to reduce this into one Independent conference with some DB manipulation.

**Modifying Conference Structure**

The first step is to modify the conference structure for the league.

1. In DB Editor, open your dynasty save, and go to the CONF database table. 
2. Find the second independent table. It should have the CGID column as "14".
3. Change the LGID column cell from "0" to "1". You can also rename the conference name (CNAM) to something else if you want.
4. Save.

**Modifying Team alignment**

The next step is to align teams to the conferences.

1. In DB Editor, open your dynasty save, and go to the TEAM database table. 
2. Find Army, and change their CGID column cell to "5". 5 is the conference ID for true independents. It should read as 14 by default in the Next mod.
3. After you do this, pick any Div 1AA team, such as Air Force (first team on the list), and change their CGID to 14.
4. Save.

Since we are only updating independents here, there is no need to worry about scheduling conflicts, so you are now ready to load your save file up in the game and continue to play!


# Added Conference Championship Games  **UPDATED Dec 8, 2022**

One of the new features in NCAA NEXT 23 v12.1 is the addition of 2 new bowl games. These are hidden by default, but allows users to add up to two more bowl games or conference championship games to the dynasty save file. This example will show you how to add the Mt West and American Conference Championship games to the Dynasty.

First off, this only works if you have divisions set-up. In the NEXT mod, each G5 conference has 10 teams, so we will want to divide the conferences into 2 5-team divisions in this example. Choose how you want to set that up in advance!

**NEW UPDATE** 

Unfortunately through my own playing, I did discover a bug I did not see previously because I was running a college football playoff scenario. If you don't use Playoffs, there is a scheduling bug that will occur if you do this to the first two bowl games (BIDX 0 and 1). The last two championship game home teams will auto schedule to these bowls too, along with their normal bowl game! To circumvent this, you need to delete the two rows with BIDX 0 and BIDX 1 completely. This will shrink the bowl portion of the season down by 2 games, but its a trade-off you have to consider. You can choose any 2 bowls to remove, but make sure BIDX 0 and 1 are the ones removed, and you renumber accordingly.

**Creation of Divisions**

1. Open up your dynasty in DB Editor, and load the DIVI table.
2. This table has the list of divisions (DGID) with their associated conferences (CGID).
3. Right click in the table, and choose ADD RECORDS to add new divisions. You will need 2 per conference, and there's a max of 4 additional in this mod.
4. After you do this, you will need to fill in the blank cells with values. You can use my example below as a guide to what to put here:

![image](https://user-images.githubusercontent.com/24241868/202930842-afb8d689-f327-452b-9d63-9cb1cdbb1324.png)

If you want to use different conferences, you can reference the CONF table for the CGID of each conference. By default:
* American/Big East = 3
* Conf USA = 4
* MAC = 7
* Mt West = 9
* Sun Belt = 13
* WAC = 14

5. Save.

**Editing Teams Database**

The next step is to change the division values for each team. 

1. Go to TEAM table.
2. Hopefully you have written down your division layout for each team by now, and its referenced DGID division number.
3. Now you will find each team name in the TEAM table, and go to the DGID column, and change the DGID value from "15" to the appropriate DGID value you are customizing from above.
4. Once you are done, check it twice, and then save!

**Adding the Bowl Games**

The final step is to add the conference championship games to the database! To do this go to the BOWL table.

1. Go to BOWL table. Its the very first database in the save.
2. Right click and add one or two records, depending on how many championship games you want to add.
3. Use my image below for help on the values to input.

![image](https://user-images.githubusercontent.com/24241868/202930637-dd358771-25f5-405a-ab99-c5728e5b48c9.png)

For reference:

BCI1 and BCI2 is the conference ID. That is why 3 and 9 are used. Leave BCR2 as 1. That is the conference ranking value. You want the two division winners to play so leave it at 1. 

the UTID value is the trophy. In this case, Mt West is 8 and American is 5. The table below is reference:

![image](https://user-images.githubusercontent.com/24241868/202931159-d91accfc-a43e-4151-9ace-c843a3580bfe.png)

You can change the Stadium (SGID) by looking up the stadium value in the STAD table.

The rest of the values, you should just use what I have by default, unless you know what you're doing. 


# Adding the Oregon Duck Mascot to Existing Saves

Open up your save in DB Editor.
Locate the TEAM table database.
Find Oregon, and then go to the column called MSID. Change the value from 255 to 5.
Miami will share this mascot. If you don't want Miami to look like The Duck, you can remove the textures in Mascot folder, or change their MSID to 255.

# Stadium Cannons Animation

This is included in the mod for new games and dynasties. If you have an existing dynasty, you can remove it by opening up your save in DB Editor.
Go to STAD table.
Export to CSV.
Open up the CSV, and go to the 3rd or 4th column called STCA.
Change every value in this column to 0.
Save, and then reimport into the STAD Table in DB Editor.
Save.

