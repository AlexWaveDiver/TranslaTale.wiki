# Adding glyphs to a font - by [Epic3lite](https://github.com/Epic3lite)
###### And putting them to use in undertale
This is one looong ride, so buckle up cuz you're gonna be here for a while :)
 
1. Get FontForge ([its free :)](https://fontforge.github.io/en-US/downloads/))
2. Follow the glyph repack instructions in TranslaTale ([here](http://puu.sh/neS8K/b26ca808a7.png))
3. Start up GameMaker Studio and FontForge
4. In GameMaker find & open the UTFonts file you downloaded from the glyph repack wizard ([should look like this](http://puu.sh/neSum/fda49b6792.png))
5. [Open the Fonts folder and Double-click the font you wanna edit](http://puu.sh/neVCZ/ee3ab96fb1.png) and start typing in your special characters. If they [appear in the same style](http://puu.sh/neSTk/7f2b138831.png) as the font, great **you can skip to step 9** (you might wanna increase the size of the font to make it easier to see but remember to put the original font size back!)
6. If they [do not appear in the same style](http://puu.sh/neSYM/dea4774b96.png) then go to fontforge and [find the font](http://puu.sh/neTaQ/74552c92e4.png) (In C:/Windows/Fonts and usually called the same name as the font*)
7. Now It's time to get creative: Find the letters you want to add and copy the style of the font to your new characters: For example I'll make the ũ character.
8. Try to copy as much as you can from the original font (Unless you are making something like Russian / Japanese characters it shouldn't be too hard) In my ũ example I can copy the u from the alphabet and the ~ from the ñ character already there. If you need more help google fontforge tutorials.
9. [Open the font in fontforge and] [Look for the last letter that you need in your font](http://puu.sh/neWWj/a2a2f3eaee.png) and click on it. [Look at the number](http://puu.sh/neVXz/8d96ca73fc.png) of the character and remember it / write it down somewhere, we **will need** it later.
10. Once you're done making the characters change the font name unless you want to override the original font ([here](http://puu.sh/neUTH/17e238f4c1.png) then [here](http://puu.sh/neV0C/45def5bcd1.png))
11. [Generate](http://puu.sh/neV7P/665bee8bca.png) a [.ttf version](http://puu.sh/neVl0/20d66bbe2b.png) of the font and [install](http://puu.sh/neVwe/0c4b8befd8.png) it.
12. Go back to GameMaker and open up the font again. Select the new font, if you made a new one and test out your brand new characters. If everything works, they should look just like you made them.
13. Remember that number i was talking about in step 9? [Click the plus](http://puu.sh/neWpH/daf89f7c49.png) and type that number in [here](http://puu.sh/neWwO/e54346a4a3.png)
14. Repeat steps 5 to 13 for all the fonts
15. Make an [application installer](http://puu.sh/neXEd/707ea7669d.png) and install it so it can generate [a data.win file](http://puu.sh/neXJL/08424240b6.png).
16. Use the glyph / project repack wizard from TranslaTale to get a data.win for undertale, and replace the new data.win with the one already in undertale.
 