# How to install NCAA NEXT on an Xbox Series S/X console

There's 2 options for installing emulators (specifically PCSX2 in this instance) on an Xbox console: Dev Mode and Retail Mode. Dev Mode requires signing up for a Microsoft Developer account ($19).

## Retail Mode instructions 
1. **Install DurangoFTP**: Open Microsoft Edge and navigate to https://gamr13.github.io/. There should be a link to install DurangoFTP there. This will take you to the Xbox Store App and allow you to install Durango FTP.
2. **Install PCSX2**: Open Microsoft Edge and go to https://tinyurl.com/sadz66br. This should open the Xbox Store App and allow you to install XBSX2 (the UWP PCSX2 app).
3. **Download NCAA 06 NEXT release**: Download the latest NCAA 06 NEXT release onto your computer and then open in file explorer.
4. **Add your Xbox as a network location on your PC**: Open DurangoFTP on your Xbox and click start. Next, open file explorer on your computer and navigate to This PC. Click the Computer tab at the top then select Add a network location. Click Next on the wizard then select Choose a custom network location and next again. Enter ftp://XBOX.local:port (where port is the port number in DurangoFTP, ex mine is ftp://XBOX.local:8081) under Internet or network address. Your Xbox should now display under Network Locations in File Explorer. If you have issues then try one of the other addresses you see in DurangoFTP such as the IP Address. You can also just enter ftp://XBOX.local:port into the address in file explorer, but I like to add it as a network location for easier access.
5. **Copy necessary files onto your Xbox**: Navigate into your Xbox network location on your PC and navigate to the Q/Users/UserMgr0/AppData/Local/Packages/12234PS2Lover69.XBSX2.XboxSeries_837xfqmjkxtmy/LocalState folder. Your folder name could be different from this, but it should be similar if you installed the version linked above. Copy your PS2 bios into the Bios folder, your NCAA Football 06 iso into the games folder.
6. **Copy NCAA NEXT onto your Xbox**: Open the NCAA NEXT zip file you downloaded above. Copy the textures folder from NCAA 06 Next onto your Xbox under LocalState. You should have /LocalState/Textures/SLUS-21214 now on your Xbox. Also, copy the file inside xbox memcard from NCAA NEXT into the Memory Cards folder on your Xbox, overwriting all files. Also, you can copy over the pnach file over to the cheats folder on your Xbox if you would like to get rid of the need for interlacing.
7. **Turn on Texture Replacements**: Edit the PCSX2.ini file under the inis folder to turn on texture replacements. I had to copy the file over to my machine, edit with notepad & save, then copy back over. Search for LoadTextureReplacements and change false to true.
8. **Enjoy** 🙂 

## Helpful links:
* Video tutorial for setting up XBSX2 Emulator: https://www.youtube.com/watch?v=ZVQHdagP8j0
* For PCSX2 UWU version, how to enable 2nd controller, and other PCSX2.ini tweaks: https://www.youtube.com/watch?v=JIo6FSKo4YA&t=6s
* Updated Dev Mode Guide (as of 6/28/2022): https://youtu.be/_qnmacyWjO0

## Tips:
* **Fix screen tearing**: Edit the PCSX2.ini file and update vsyncEnable to 1 instead of 0.