# Overview
Starting to work on the character tracking page. [Issue #5](/ninjawithkillmoon/gloomhaven-thearcanelibrary/issues/5).  

## Requirements

### Overall functionality
* Add characters
* Remove characters
* Select a character to view/edit details
* Display the character card for each character

### Character Data Entry
* Name : string
* Class : enum
* XP : int
* Gold : int
* Items : list of purchased items
* Notes : long string
* Battle Goal checks: int 
* Ability Cards Unlocked : list of cards
* Perks : list of perks achieved

### Character Displayed Info
* Level : based on XP
* Hit Points : based on Level
* Hand Size : based on character class

### Future Enhancements
* List of enhanced cards (link to card type, type of enhancement)
* Named card "load-outs":
  * Name of load-out (e.g., "Strong melee against single", "Manipulation", "Many small targets", etc.)
  * List of cards in this load-out
  * Notes about the load-out : long string