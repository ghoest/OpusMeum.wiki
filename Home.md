 Opus Meum is a little program that I've worked on over the last several years.  
 It's a simple gui that is intended to be helpful in performing repetitive tasks, by using a variety of plug-ins.  The tasks are defined using a (very) simple markup in a template file.

 If you have Tcl and  TWAPI installed on your computer, you should be able to double click the “OpusMeum.tcl” file to start the program.


ActiveTcl https://www.activestate.com/products/activetcl/

MagicSplat Tcl https://www.magicsplat.com/tcl-installer/index.html (includes \TWAPI)

TWAPI https://twapi.magicsplat.com/

If you don't have tcl installed (and do not want to install it), drag and drop the “OpusMeum.tcl” file onto a TclKit that includes twapi.

 The File menu has just open and exit.  (I personally haven't had a big enough need for a save/load... it's for doing tasks after all)
 The Tools menu will list out the PuTTY sessions it finds in your registry under Tools->PuTTY.
 The Find menu has a simple search function and a Table of Headers.  The table is based on loaded template.
 The Help menu has three choices, the first is the help for the program, the second contains a bit of info on the original code I copied the help system from and the last is just some version info.

Use 'File->Open' to load a file

A {header} is centered and underlined.  By using the “Table of Headers”, you can jump to a point in the template... mostly useful in larger templates.

A {command} section is light gray.
	→ left click to copy the content to the clipboard and set to the slightly darker gray (to act as a visual aid to let you know you've clicked this one). The linefeed at the end is removed/trimmed.
	→ middle click to bring up an edit box (that should be self explanatory).
	→ right click to clear your clipboard and set the shade to the lighter gray (… for when I go “whoops, not that one”)

A {copy} section is sort of bronze/gold. 
It's like the command section, but uses a different color and does not have an edit function.  I would use these in cases where I really wanted to use a command as is (ie 'systemctl start sshd') or to hold a code snippet that I would edit where I pasted it.

The {mail} section is a light yellow.
This will open up the default mail client and pre-populate it with the information in the block.  Only the first line (To) is required.

The {example} section is in blue.  I use these just to to make a visual difference... usually I would put expected output from some command here exactly as it appeared (ie. the output from nmap against my server)

A {warning} section has red font. … it does nothing other than appear visually different.

A {link} section, looks like a good old web link, opens the link in the default web browser.

A {plink} section starts as orange; it specifies a saved PuTTY session name and one or more lines to run as a 'script' as input from the plink command.
The first left click will run it in the background and set the color to dark gray until the command completes... when completed, the color changes to either red (failure) or green(success) depending on the exit value of the last command.  The second left click will bring up a window containing the output.
Double right-clicking will reset the section back to the original state.