# Guiding Principles
* black and white, with colors for elements
* abstract, symbol-driven representation of the battle
    * icons are integrated into rules text
* less relevant information is hidden until focused
   * select unit, tile or effect to bring relevant information to foreground
       * precisely one thing selected at any time
            * swap between tiles on the battlemap, player options, tooltip and nothing
       * lightweight tooltip first
       * then expand tooltip into fullscreen info
   * toggleable layers
        * light levels
        * vision by side
        * threatened zones
   * distinct modes for different uses, if more are added (i.e. editing)
* minimal animation
* controllable with keyboard-alone or mouse-alone
   * rebinds, but no layout shuffling

# Action flow

## Your Turn
1. Select action type
2. Select action
3. Configure action
4. (Optional) Inspect tiles or creatures
    1. Go to 3.
5. Confirm action.
6. Go to 1 unless out of actions.
7. End turn. 

## Others' Turn
1. Inspect environment.
2. Respond to triggers.

# Layout
* __dialog__ in center top
* __battlemap__ in center
   * shows characters, environment and tile effects
   * isometric (or maybe top-down) view
   * zoomable
   * scrollable
* __action history__ on left
   * outcomes pop up in top center, then collapse into the action history
   * Subject -> Verb -> Object grammar
       * With numbers for rolls and damage
   * rewind feature
       * can be used to reverse actions until either dice are rolled or your turn ends
       * non-reversible 
   * actions types highlighted when selected
   * creatures highlighted when selected
* __turn order__ on right
   * shows when effects are removed
       * inset under start or end of turn
       * ongoing effects listed at top, with inset number if multiple rounds remaining
   * does not show turns past end of round
   * creatures highlighted when selected
   * effects highlighted when tile is selected that has them
* __actions__ on bottom left
   * movement remaining on far left
   * end turn on far right
   * collapsable arrays by action-type
       * scrollable
       * rearrangeable
   * greyed out when not available
* __tooltips__ and __chat__ share bottom right
   * chat shown, except when tooltip using instead
   * tooltips always show hotkeys
* __utilities__ go in the very bottom right
    * menu
    * character sheet
    * campaign log
* __details__ pulls up full screen display 
    * panel of art on left
    * affixes and statistics on right; some info obscured for players

# Tile Information
* custom runes for each character
    * hollow or solid center to allow for status display
    * fixed, unique colors 
         * thin black / white lining on tiles to allow glow
    * runes glow in different colors based on side of combat
    * relative life totals show via luminosity of runes
* statuses in the center, shrinking to fill a constant circle
    * number of stacks show in bottom right corner of icon
* ground effects shown as glowing tile edges, with interspersed colors for multiple effects
* tiles are "raised" slightly when focused, showing details

# Prompts
* when you would take an irreversible action
* when you end your turn with unspent actions
* when you would provoke an attack of opportunity
* when you have the option to block or take an attack of opportunity
* some way to use Resolve after rolls

# Symbols Needed
* character (100)
* statuses (20)
   * conditions
   * afflictions
   * other statuses
* common environment objects (20)
   * unexplored
   * special terrain types (displayed as textures)
       * water
       * difficult terrain
       * opaque and transparent, partial and full obstructions (including walls)
   * doors
   * chests
   * other interactables
* specific actions 
   * core actions (30)
   * class actions (20 * 10 = 200)
   * affix-granted actions (20)
* each skill (20)
* action types (major, minor, reaction) (3)
* gear types (arms, armor, trinket, misc) (4)
* d20 to confirm action (1)
* Resolve (1)