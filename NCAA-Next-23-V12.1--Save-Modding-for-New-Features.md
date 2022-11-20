This page will discuss how to modify existing Dynasty Saves for added new features.

This page assumes users have a basic or good knowledge of DB Editing save files. You will need Madden Xtreme DB Editor to perform this activity. If your saves are within *.ps2 files, you will also need MyMC to extract saves. It's recommended to use Memory Card Folders within your emulator for ease of editing in the future.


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


# Added Conference Championship Games

