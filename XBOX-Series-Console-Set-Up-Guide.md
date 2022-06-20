# How to install NCAA NEXT on an Xbox Series S/X console

There's 2 options for installing emulators (specifically PCSX2 in this instance) on an Xbox console: Dev Mode and Retail Mode. Dev Mode requires signing up for a Microsoft Developer account ($19).

## Retail Mode instructions 
1. **Install DurangoFTP**: Open Microsoft Edge and navigate to https://gamr13.github.io/. There should be a link to install DurangoFTP there. This will take you to the Xbox Store App and allow you to install Durango FTP.
2. **Install PCSX2**: Open Microsoft Edge and go to ms-windows-store://pdp/?productid=9PH5BSRQTCCW. This should open the Xbox Store App and allow you to install UWU station 2 AVX2 !!! (the UWP PCSX2 app). I've heard that this link no longer works, it loaded on my computer just fine, but I haven't tried on my XBOX recently. If this doesn't work, you'll have to look for it elsewhere, or go the Dev Mode route.
3. **Download NCAA 06 NEXT release**: Download the latest NCAA 06 NEXT release onto your computer and then open in file explorer.
4. **Add your Xbox as a network location on your PC**: Open DurangoFTP on your Xbox and click start. Next, open file explorer on your computer and  and navigate to This PC. Click the Computer tab at the top then select Add a network location. Click Next on the wizard then select Choose a custom network location and next again. Enter ftp://XBOX.local under Internet or network address. Your Xbox should now display under Network Locations in File Explorer. If you have issues then try one of the other addresses you see in DurangoFTP such as the IP Address. You can also just enter ftp://XBOX.local into the address in file explorer, but I like to add it as a network location for easier access.
5. **Copy necessary files onto your Xbox**: Navigate into your Xbox network location on your PC and navigate to  the Q/Users/UserMgr0/AppData/Local/Packages/60206domapps.19890EACA508A_yzhahmc55dm1c/LocalState folder. Your folder name could be different from this, but it should be this if you installed the version linked above. Copy your PS2 bios into the Bios folder, your NCAA Football 06 iso into the games folder.
6. **Copy NCAA NEXT onto your Xbox**: Open the NCAA NEXT zip file you downloaded above, and navigate to textures/SLUS-21214. Copy the SLUS-21214 folder from NCAA 06 Next into the texture folder under Local State. You should have /LocalState/Textures/SLUS-21214 now on your Xbox. Also, copy the file inside xbox memcard from NCAA NEXT into the Memory Cards folder on your Xbox, overwriting all files.
7. **Turn on Texture Replacements**: Edit the PCSX2.ini file under the inis folder to turn on texture replacements. I had to copy the file over to my machine, edit with notepad & save, then copy back over. Search for LoadTextureReplacements and change false to true.
8. **Enjoy** 🙂 

## Helpful links:
* How to enable 2nd controller, and other PCSX2.ini tweaks: https://www.youtube.com/watch?v=JIo6FSKo4YA&t=6s
* Dev Mode Guide: https://www.youtube.com/watch?v=cVwBS4eagF4&t=409s

## Tips:
* **Fix screen tearing**: Edit the PCSX2.ini file and update vsyncEnable to 1 instead of 0.