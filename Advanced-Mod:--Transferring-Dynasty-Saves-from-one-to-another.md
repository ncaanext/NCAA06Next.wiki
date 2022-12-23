# Introduction

This is an advanced mod that helps users port their existing in-progress dynasty to a new one. The main use case would be to use this with our NCAA 06 NEXT Modernization Game with new conference structures. The idea of this is to export all the important data from the existing save, and then transfer it to a brand new save file. This works best if you create a save from your existing dynasty at the beginning of a new season. 

THIS ONLY WORKS IF THE SAME TEAMS ARE IN THE OLD AND NEW DYNASTIES! If there are different teams the following things may need to be done and may be limited:
* -New teams wont have players to start, but will fill-in players in off-season.
* -Old teams will literally not be in your conference anymore
* -You will need to edit COCH database table so the new teams have coaches and old teams do not.

# Software Required

Madden Xtreme DB Editor
MyMC PS2 Memory Card Manager

# How To

1. In the existing dynasty, create a save at the beginning of the season. You may need to play or sim through the offseason and stop at the beginning of the new year to make this save. Once the save is done, close the game and emulator.

2. Start MyMC, and find the memory card file, and EXPORT the dynasty save file in psu format.

3. Start Madden Xtreme DB Editor and load the dynasty save psu file.

4. Select each of the following tables, and EXPORT the tables to a folder.

Tables are listed in order of appearance, top to bottom
* DCHT (Depth Charts)
* EASP (EA Sports Players)
* GOPT (Game Options/Settings)
* MCOV (Magazine Covers)
* OSPA (not sure what this is)
* PSDE (DE Player Stats)
* PSKI (Kicker Player Stats)
* PSKP (Punter Player Stats)
* PSOF (Offense Player Stats)
* PSOL (OL Player Stats)
* PSRC (Player Rankings?)
* PSRN (Player Rankings?)
* SEAI (Season Number)
* HEIS (Heisman Candidates)
* PLAY (Players Database)
* AAPL (All-Americans)
* TRAN (Transfers)

5. Now, create a new dynasty save using the new desired dynasty config. Also make sure this is at the beginning of the year.

6. Again, export the dynasty save file using MyMC, and then load it in Madden Xtreme DB Editor, as previous.

7. Go to each of the tables in Step 4, and IMPORT the data that was exported in Step 4.

8. Save the file in DB Editor.

9. Using MyMC, re-load the memory card, and Import the new saved PSU file. You may need to delete the old file from the memory card first.

10. Start the game and load the save and check to see if everything worked!

11. It's recommended to sim a full season and see if everything worked out before diving into playing games for real.