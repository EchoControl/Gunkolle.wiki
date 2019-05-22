# Setting up 
1. Make sure Nox is in 1280x720 and has fixed window size. Also restore window size, just in case.
2. This settings in Girls Frontline MUST be unchecked 
   * Skill cut-in animations
   * Heavy damage protection
   * Auto-resupply
# Config.ini
As current state only allows us to do very few things, the only params you should change are:
`Doll1=`[Exhausted dragger, should be in first position in 1 echelon. Will be changed to Doll2 and resupplied on map]
`Doll2=`[Second dragger, should be fully supplied]
`AMD=0` [0 for Nvidia, 1 for AMD and others]
List of available dolls can be found in /pics/DollList, make sure to write pic name without extension and "Profile".
Like this:
`Doll1=M4SOPMODII`
`Doll2=FAL`

If it tells "Could not find DollList\**%Doll%**, exit and redo config.", just change first doll. 

If after running the Gunkolle.ahk you can't find the window change `LastXS=` , `LastYS=` values to 0 both.

If you want to resend AutoBattle, make sure to turn it on in config.

## Original wiki: https://github.com/dice4321/Gunkolle/wiki#

### No need to setup A macro

