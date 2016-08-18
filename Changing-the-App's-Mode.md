# appMODE
This app has four different possible mode configurations.
* **bacheditorMODE** - only Editors
* **bachperformerMODE** - only Performers
* **mainMODE** - Everything, no audio playback
* **allMODE** - Everything + Audio playback, album buttons

These settings have influence throughout different aspects of the applet.

This variable is actually set within the HTML, making it easy to get to. Early on in the HTML, about line 37, should be a line that reads "var appMODE = ___". You can change the variable to one of the four modes listed above.

# urlPrefix
The line just below this is **urlPrefix**. When hosting the files online, all the URLS that are auto generated (everything except for the CSS and JS files listed in the HTML) build within this URL. Within this directory, it will expect to find files under bachWTC1.

The file hierarchy goes like this:
* urlPrefix
  * bachWTC1
    * scores
      * editor last name
        * "Bach_WTC1_Fugue_0_Major_SCORE_Bartok.png"
    * editor last name
      * "Bischoffportrait.jpg"
    * performer last name
      * "Fischeralbum.jpg"
      * "Fischerportrait.jpg"
      * mp3
        * "Bach_WTC1_Fischer_Fugue_0_Major (P1).mp3"