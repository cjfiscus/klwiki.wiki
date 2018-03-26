COLORIZING TERMINAL
Tired of using other people's colors? Getting confused because your directories and .bam's are too similar in color?
Well here's how you can update your profile to have custom colors in a few quick steps. 

In your home directory
`nano .dircolors`
This is your color directory. It should tell you what is colorizable and how to use a simple set of numeric codes, like this:  
Attribute codes:  
00=none 01=bold 04=underscore 05=blink 07=reverse 08=concealed  
Text color codes:  
30=black 31=red 32=green 33=yellow 34=blue 35=magenta 36=cyan 37=white  
Background color codes:  
40=black 41=red 42=green 43=yellow 44=blue 45=magenta 46=cyan 47=white

Then there's a list of file types, which may or may not be inactivated with a #, followed by numbers from the above attribute code. You can manipulate these numbers to customize colors and other traits. 
I recommend looking through the list for your file type first and then adding it at the bottom if necessary. 


***

Are the above 8 colors not enough for you? Well you can be more specific and elaborate. 

The first number will be an attribute code, most likely 00.
Next pick append ;38;5; to that attribute code to indicate your text color to get 00;38;5; and then append your color. Pick any color code (I know that the 256 color code set works and haven't vetted other systems yet), say, DodgerBlue3 (#005fd7, or for us, 26).
That gives you 00;38;5;26

You can see DodgerBlue3 and many others at the link below.
Colors by name, number, and code:
https://jonasjacek.github.io/colors/


You can also alter your ls command in your .profile from your home directory if you wish. 
I hope to update this later with more about changing the colors of specific terminal features. 