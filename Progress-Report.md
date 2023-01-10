*   Name ideas
    *   Code: Elysium

*   New screens for the stats page
    * [X] Goals
    * [ ] Inventory
        * [ ] Communicator item 
            * [ ] Mail function
            *  [ ] Player notes section, block of text user can edit
                * [ ] Game can also append messages to it automatically
            * [ ] Attachments, like images
                * [ ] Images can be opened in a semi-fullscreen view
                    * [ ] 512x512 Surface?
                    * [ ] First one from the story, a map of the entire city
        * [ ] In the function for picking up items, if over weight limit, “drop” item
* [ ] Story
    * [ ] Have a nod to Why didnt they make a tiny robot that could just fly in instead of a whole human
    * [ ] Start with Kara, later join Markus after tutorial, then find hybrid ally in city perimeter 
* [ ] Combat system
    * [ ] Each participant has a Delay Time float counter
        * [ ] When DT is 0, that char acts
        * [ ] Then the next lowest DT acts, subtracting their DT from all partipants
        * [ ] And each action adds its own DT 
        * [ ] Repeat
        * [ ] Starting DT decided by speed, perception, some algorithm  
            while equipment weight can modify the DT gain from actions, light gear lowers DT gain
    * [ ] Damage calculation concepts
        * [ ] Pistol, Base Damage 5, Damage Range 2 (Final damage random 3-7)
        * [ ] Plus Skill calculation added to base, Weapons skill for all, Perception for ranged, Strength for melee
    * [ ] Equipment for armour
    * [ ] Actions in combat based on held items with certain properties
        * [ ] e.g. Pistol, has `combat` property
    * [ ] Move function to move to tiles on the zone
* [ ] is\_field() check for if the field is available
* [ ] Mouse wheel to scroll through items in inventory
* [ ] Intro sequence, start with fullscreen terminal, bootup sequence
* [ ] Battle scene
* [ ] Hacking scene
* [ ] Scene for trading items with arbitrary container
* [X] Dialog Box system
    * [X] function to push text to a stack, which is pulled from on the rendering to post up a message
    * [X] blocks input except for a confirm button to close and delete that message
    * [X] then check for next message on stack
    * [X] On-screen hint for there being more messages on the stack or whether it's the end
    * [ ] Instead of choices like rpgmaker, use chat
    * [ ] Prompt system, where input is highlighted and cant be dehighlighted until user inputs one of the options
    * [ ] Only while theres a prompt, disable buttons like click move too
* [ ] Need name for tavern that acts like home base
* [X] Typewriter effect on logs, draw pulls from a copy that letter by letter updates from source every second
* [ ] Need to create timer functions for triggering every second
* [ ] Make player move trigger new turn events on entities 
* [ ] List of str for perks and modifiers
* [ ] Play around with changing cursors for clickable events
* [ ] Play around with creating new Surface objects and transforming them
* [ ] Rest function, which passes a “turn” like moving does, but heals the party
* [ ] Look in to pathfinding, like click on tile to calculate how many moves to get there
* [ ] Need to implement a right click menu 
    * [ ] Concept for interacting with items in the field
        * [ ] Objects have a popup list, which contains;
            * [ ] {"text": “Examine”, “event”: “examine”}
                * [ ] Relates to the Main objects functions table
                * [ ] Passes the clicked entity as an argument
        * [ ] Separate table for creating “zones” of the screen where you can create popups in a similar way
* [ ] Move world gen in to a dynamic import class system
* [X] Add underscore to text input flashing every second
* [X] Make it only display the last X characters of input if length is over X
* [ ] Token system for logs and dialogs, e.i. {[pistol.name](http://pistol.name)} will replace with the name of the pistol object, {$[zone.name](http://zone.name)} replaces with current zone name
* [ ] Tokens for colouring text in log
    * [ ] Maybe scan for a <red> etc tag in the text when printing, replace it out, and change font colour
* [ ] Terminal input auto complete, tab takes last work and match against list of options
    * [ ] Tab needs rebinding from focus
* [ ] come up with system for rebinding keys
* [ ] More modular commands system, dict match 
* [ ] Scrolling through log
* [ ] Reinputting last used command (up down cycle through input history 
* [ ] Set var command should type check, needs same type if val not none
* [ ] Implement virtual filesystem, dict of simulated files 
    * [ ] Notes can be kept as virtual files
    * [ ] Some files exist mirroring the GUI, like fake virtual files with no content but just have custom hooks to print text, like stats, zone, goals, clock etc
    * [ ] Commands to rename, read, edit, delete, maybe allow them to disable GUI elements like goals if they delete the goals file etc
* [ ] Make sure next turn event updates a counter
* [ ] show turn counter on gui
* [ ] show current local time on GUI 
