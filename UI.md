# Page content

[Workflow of menus](https://github.com/Bekun67/Super-Soukoban/wiki/UI#workflow-of-menus)

[HUD analysis](https://github.com/Bekun67/Super-Soukoban/wiki/UI#hud-analysis)

[Sprite Sheet of all the UI elements](https://github.com/Bekun67/Super-Soukoban/wiki/UI#sprite-sheet-of-all-the-ui-elements)

[Links](https://github.com/Bekun67/Super-Soukoban/wiki/UI#links)

# Workflow of menus

When starting the game, the first thing the player will encounter is the intro animation.
After that animation the user will find the start screen, where he will find the following options:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/titulo.png?raw=true)

![](https://github.com/Bekun67/Super-Soukoban/blob/main/select.png?raw=true)

[Example of the whole main menu](https://github.com/Bekun67/Super-Soukoban/blob/main/menu.png?raw=true)

ス-パ- そうこばん
たいせん そうこばばん
そうこばんエヂット

We will focus on the first option, which translates to: "Super Soukoban", as the other options are for entering the 1vs1 mode and the level editior (respectively).

When pressing this option the following menu will be the one of the levels, in which different sections will appear:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-niveles1.png?raw=true)

Specifically, the top section is about the different "worlds" and their respective 50 levels, the first "world" being こてしらべ which translates to "trial" and the last one being なんかい which translates to "difficult to understand".
Next to all the names appears the word コ-ス-, which translates directly to "course".

![](https://github.com/Bekun67/Super-Soukoban/blob/main/levels.png?raw=true)

This section here is the level selector, as mentioned before, each world has 50 different levels that increase in difficulty.

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-nube.png?raw=true)

This little cloud says the following:
ブタン で むずかしい コ-ス-
Accompanied by a finger pointing to the right, with the R for "right".

![](https://github.com/Bekun67/Super-Soukoban/blob/main/mano.png?raw=true)

(This pointing finger is reused in every selection screen of the game)

The above text translates to the following: "Button of difficult courses", indicating that to the right are the more complicated levels. 
When scrolling towards that direction, appears on the opposite side a little cloud pointing to the other direction, in which you can read the following:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-nube2.png?raw=true)

ブタン で やさしい コ-ス-
Which directly translates to: "Button of easy courses", thus indicating to us that the worlds closest to that direction are the easiest.

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-niveles2.png?raw=true)

When a world is selected, a section with the name of the world appears between the two clouds.

The following appears at the bottom of the screen and below the levels: 

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-niveles3.png?raw=true)

And when pressed, the screen will move downward to reveal a small keyboard:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/boton-selector-niveles-nombre.png?raw=true)

This keyboard appears to change the player's name to the user's liking.

[Example of the whole level selecition menu](https://github.com/Bekun67/Super-Soukoban/blob/main/Captura%20de%20pantalla%202024-03-10%20175914.png?raw=true)

When choosing a level, the player will be taken to the next level screen where the next hud appears:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/hud.png?raw=true)

This indicates things like the stage number, the limit steps, and the steps that the player has done, the limit steps increase as the game progresses, adapting to the difficulty of each level but still being a challenge.

![](https://github.com/Bekun67/Super-Soukoban/blob/main/menu-pausa.png?raw=true)

The game pause menu contains the following options:
もうちど やりなおす: Retry.
セレクトヘもづろ: Select mode.
もはんかいとうを みる: See solution.
おわる: Exit.

If the player completes the level the following message will appear:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/ganar.png?raw=true)

Which translates to "Very good! Excellent!"

And from there to the next menu:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/submenu-ganar.png?raw=true)

Which reads: "Next level?"
And the options: "Yes" or "No".

On the contrary, if the player loses, the following image will appear:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/perder.png?raw=true)

Which translates to: "Slow. Try again" and the player is transported back to the beginning of the level again.


# HUD analysis

The hud in the level is just the rectangle that appears in the corner of the screen that we have already shown.

![](https://github.com/Bekun67/Super-Soukoban/blob/main/hud.png?raw=true)

It indicates the stage that you are playing, the number of steps that you have currenly walked and the limit of the level.

For recreating the text we have exported every number to implement it afterwards in our future recreation, as you can see here:

![](https://github.com/Bekun67/Super-Soukoban/blob/main/numeros.png?raw=true)

The box has a subtle transparency but this will be added in the recreation as this one has to be fully transparent. The box also changes its position to the left corner if your character gets too close to it.


# Sprite Sheet of all the UI elements

![](https://github.com/Bekun67/Super-Soukoban/blob/main/spritesheet%20ui%20bien.png?raw=true)


# Links

Everything in this page was analyzed and exported through playing and taking screenshots of the playable version in browsers of the game, in [RetroGames](https://www.retrogames.cc/snes-games/super-soukoban-japan.html) once again.