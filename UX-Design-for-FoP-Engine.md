# Guiding Principles
* black and white, with colors for elements
* abstract, symbol-driven representation of the battle
    * icons are integrated into rules text
* less relevant information is hidden until focused
   * select unit, tile or effect to bring relevant information to foreground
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

# Layout
* action history on left
   * outcomes pop up in top center, then collapse into the action history
   * rewind feature
       * can be used to reverse actions until either dice are rolled or your turn ends
       * non-reversible 
   * actions types highlighted when selected
   * creatures highlighted when selected
* round order on right
   * shows when effects are removed
       * inset under start or end of turn
       * ongoing effects listed at top, with inset number if multiple rounds remaining
   * does not show turns past end of round
   * creatures highlighted when selected
   * effects highlighted when tile is selected that has them
* battlegrid in center
   * shows characters, environment and tile effects
   * zoomable
   * scrollable
* player options on bottom left
   * movement remaining
   * collapsable action-type arrays
       * scrollable
       * rearrangeable
   * greyed out when not available
* tooltips and chat share bottom right
   * chat shown, except when tooltip using instead
   * tooltips always show 
   * settings icon at all times
* detailed info pulls up full screen display with art
* combat option details take over player options space at bottom

# Prompts

# Tile Information
* custom runes for each character
    * hollow to allow for statuses
    * fixed, unique colors
    * quick distinction between sides of conflict
        * what should this be?
    * relative life totals show via luminosity of runes 
* statuses in the center, shrinking to fill a constant circle
* stacks of statuses show in bottom right corner of icon
* tiles are "raised" slightly when focused, showing details
* ground effects shown as glowing tile edges, with interspersed colors for multiple effects

# Symbols needed
- character
- statuses
   - conditions
   - afflictions
   - other statuses
- common environment objects (abstract)
   - opaque and transparent, full and complete obstructions
   - doors
   - chests
   - traps?
- specific actions
   - core actions
   - class actions
   - affix-granted actions
- action types (major, minor, reaction)
- gear types (arms, armor, trinket, misc)
- !dice, just use text
- !element, use color instead