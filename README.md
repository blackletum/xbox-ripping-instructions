# xbox-ripping-instructions


Using the instructions from here:

https://gamebanana.com/mods/581777

I ended up ripping the xiso with Noesis:

https://richwhitehouse.com/index.php?content=inc_projects.php&showproject=91

using this plugin:

https://github.com/XeNTaXTools/XeNTaXTools-Legacy/blob/main/archive/xntx_6253_tex_Half-Life2_Xbox_xtf.zip

then I used xzptool:

https://github.com/craftablescience/xzptool/releases

to convert the .xz_ files to .xzp files

then I used vpkedit:

https://github.com/craftablescience/VPKEdit/releases

to extract the files to my computer. 

___

XBOX VTF files aren't VTF files at all, they're XTF, and therefore need converted:

https://developer.valvesoftware.com/wiki/XTF

Afterwards I had a hell of a time trying to figure out how to get MareTF to convert any of these files in the command line by recursively going through folders to no avail.

I struggled with vtfTrans-rs a bit:

https://github.com/smb123w64gb/vtfTrans-rs

but eventually I got it to work by going into the folder where I extracted it and then used this command line to convert to 7.4:

`cd D:\Development\XBOX-HL2-MATS-VTF`
`for /r %f in (*.xtf) do "C:\Programs\vtfTrans-rs\vtfTrans-rs.exe" -v "%f" "%~dpnf.vtf"`

then I purged all the XTF files from the repo so it's VTF files only. I left VMTs and etc in the folders, however. 



