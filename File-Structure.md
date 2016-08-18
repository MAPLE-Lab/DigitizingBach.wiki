The CSS and JS files are split into pieces purely for organization.

## CSS
* **bachmain** - Background and main elements (intro text, Logo, titles, location of portraits and captions, album buttons, click and hover effects
* **extrabuttons** - Extra menu buttons (Stop play button, Auto button, Cue Visualization, Piece Number select)
* **menulevels** - Placement of menu, Fugue and Prelude, Keyboard wrapper,
* **pianokey** - Keyboard itself, entirely in CSS. This is separated out so that it's easy to inject elsewhere.
* **scatterplot** - Everything about the dropdown scatterplot under Cue Visualization
* **scoredisplay** - Score images and Editor tabs on the right-hand side
* **tempoplot** - Tempo plot on the bottom right, placement for the HTML canvas drawings, etc
* **screen_370** - Removes performer/editor caption on really small screens.
* **screen_550** - Mobile-version styling!

## Javascript
1. Initial Setup
  * **I-pre**
  * **I**
2. Data Injection
  * **II-Pieces**
  * **II-Scores**
3. Controls and Functionality
  * **III**
4. Final Settings
  * **IV-Hotkeys**
  * **IV-Init**
