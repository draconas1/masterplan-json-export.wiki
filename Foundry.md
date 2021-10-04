# Exporting
The exporter has 3 modes: 
1. Export entire project, 
1. Export selected plot point encounter 
1. Export the selected plot point and all its subplots.  

Check that their names end with "for foundry" if not, select the option to flip between foundry and roll20

All will cause a popup window to appear with 2 text windows, one of which contains a huge block of json and the other is an note display about problems.  The Foundry json is extremely different from the roll20 json, make sure you have the right one!

The problem display indicates things that the parser was unable to resolve so you can tweak the json manually.  The most common of these is due to an issue how masterplan derives the damage block of a power - searching for the word "damage" and so putting a bunch of text in the damage section of a non damaging power than nevertheless mentions the word "damage" in its description.  Read the message and if it looks like the sort of power where you are not expecting damage then everything will be fine.

# Importing
You need to install my 4E tools module for foundry: https://github.com/draconas1/foundry-4e-tools  

Go there, read the instructions

I may at some point merge the repos but for now they are separate

