# Content   

[Folder structure](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#folder-structure)   
[Events](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#events)   
[Actions](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#actions)   
[Numeric Constants](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#numeric-values)   
   
# Folder structure   
The folder structure is frankly easy. The following explains each folder and it's use.
   
| Level 1 | Level 2 | Level 3 | Desription |   
| :------------- |:------------- | :-----| :----- |
| CAMPAIGN | | | This is the base folder containing all campaigns shown in the campaign screen |
| | Folder | | This is the folder that contains all files for an campaign. Do not use spaces but instead underscores, they are replaced in the game. |
| | | Description.dat | This file contains the description shown for your campaign. You have 12 lines with 27 characters each. Only the first 12 lines are read |
| | | Mapfile.smf | This is a mapfile. Missions are ordered by name, thats why you should prefix them with numbers. The first 3 letters of every mapfile are removed when loading them. Do not use spaces, use underscores instead, they are replaced in the game. |
| | | Mapfile.msf | This is a map script file. They need to have the same name as the corresponding map. |
   
For the example:
| Level 1 | Level 2 | Level 3 | Desription |   
| :------------- |:------------- | :-----| :----- |
| CAMPAIGN | | | Basefolder |
| | AN_EXAMPLE | | Campaignfolder. Resulting in the name "An Example" ingame |
| | | Description.dat | Contains the description shown when the campaign is selected |
| | | 01_THE_BEGINNING.smf | This is the first map shown in the selection screen. It's shown as "The Beginning" |
| | | 01_THE_BEGINNING.msf | This is the scriptfile loaded for the map 01_THE_BEGINNING.smf |
| | | 02_TO_BATTLE.smf | This is the second map shown in the selection screen. It's shown as "To Battle" |
| | | 02_TO_BATTLE.msf | This is the scriptfile loaded for the map 02_TO_BATTLE.smf |
| | | 03_SWEET_HOME.smf | This is the third map shown in the selection screen. It's shown as "Sweet Home" |
| | | 03_SWEET_HOME.msf | This is the scriptfile loaded for the map 03_SWEET_HOME.smf |

[Home](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#content)   

# Scripting
## Events

[Home](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#content)   
TODO
## Actions
Actions are actions that can be taken uppon events. Every action has an action group assigned as first parameter. This one is used as external ID which you can use for reference.   
    
**ADD_ARMY**    
This function adds an army for any player. Please note that you have to provide valid player IDs and a valid combination of set armies.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| PlayerID | This is the ID of the player this army is added for. Uses values from 1 (human) to 4 | 1 |
| Melee | This indicates weather the army has a melee division or not. Use 0 for no, 1 for yes | 0 |
| Range | This indicates weather the army has a ranged division or not. Use 0 for no, 1 for yes | 0 |
| Horse | This indicates weather the army has a horsemen division or not. Use 0 for no, 1 for yes | 1 |
| X | X-Position the army should be added | 5 |
| Y | Y-Position the army should be added | 5 |   
   
**ADD_BUILDING**    
This function adds a building for any player. Please note that you have to provide valid player IDs and a valid value for the state.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| PlayerID | This is the ID of the player this army is added for. Uses values from 1 (human) to 4 | 1 |
| BuildingID | This is the numeric ID for building, see reference for further information | 3 |
| State | This indicates the state of the building. Any value < 0.0 results in 0.0, any value > 1.0 results in a a finished building | 0.3 |
| X | X-Position the building should be added | 5 |
| Y | Y-Position the building should be added | 5 |   
   
**ADD_WARE**    
This function adds a wares for any player. Please note that you have to provide valid player IDs and a valid value for the ware.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| PlayerID | This is the ID of the player this army is added for. Uses values from 1 (human) to 4 | 1 |
| WareID | This is the ID of the ware that should be added, see reference for further information | 1 |
| Amount | This is the numeric amount of a ware that should be added | 100 |   
   
**GAME_LOSE**    
This function shows the lose window. It's not possible to continue the game after!    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |   
   
**GAME_WIN**    
This function shows the win window. It's possible to continue the game after.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |   
   
**SET_EVENT_STATE**    
This function can be used to set an event state. You can either enable or disable an event. If an event state is actually changed, the `ON_EVENTS_MET` event is checked and possibly triggered!    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| EventID | This is the ID you set for the event | 12 |
| State | This is the state the event should have. Use 0 for disabled and 1 for enabled | 0 |   
    
**SET_NAME**    
This function changes the name of a player.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| PlayerID | This is the ID of the player the name is changed. Uses values from 1 (human) to 4 | 2 |
| Name | This is the new name of the player. | The enemy |   
   
**SET_WARE**    
This function sets the ware amount of the player ignoring any current stock.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| PlayerID | This is the ID of the player the name is changed. Uses values from 1 (human) to 4 | 2 |
| WareID | This is the ID of the ware that should be added, see reference for further information | 1 |
| Amount | This is the numeric amount of a ware that should be set | 55 |   
   
**SHOW_TEXT**    
This function shows a text window to the player. It has 12 lines with up to 67 characters. If the window is to narrow, multiple pages will be shown. Linebreaking is done automatically, but you can also use " \n " (with leading and tailing spaces) to force a linebreak.    

| Parameter     | Description   | Example  |
| :------------- |:------------- | :-----|
| ActionGroup | This is your ID for referencing this event | 1 |
| Text | This is the text that is shown | I'm showing a nice text here, \n \n \n \n but I like 4 new lines as well! | 

[Home](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#content)    
   
## Numeric values
The game uses numeric values for building IDs and for ware IDs which you can find in the following tables.   

**Ware IDs**   

| Value     | Description   |
| :------------- |:-------------|
| <1 | Invalid! |
| 1 | Gold |
| 2 | Wood |
| 3 | Food |
| >3 | Invalid! |   
   
**Building IDs**   

| Value     | Description   |
| :------------- |:------------- |
| <0 | Invalid! |
| 0 | HQ |
| 1 | HOUSE_SMALL |
| 2 | HOUSE_MEDIUM |
| 3 | HOUSE_LARGE |
| 4 | FARM |
| 5 | FIELD |
| 6 | WELL |
| 7 | MINE |
| 8 | SAWMILL |
| 9 | BARRACKS |
| 10 | ARCHERRANGE |
| 11 | Stable |
| 12 | TOWER |
| >12 | Invalid! |   
   
**Player IDs**   

| Value     | Description   |
| :------------- |:------------- |
| <1 | Invalid! |
| 1 | Human player |
| 2 | AI#1 |
| 3 | AI#2 |
| 4 | AI#3 |
| >4 | Invalid! |   
    
**State**   

| Value     | Description   |
| :------------- |:------------- |
| <=0.0 | Set to 0% |
| 0.0 < n < 1.0 | Percent of the building state |
| >=1.0 | Set to done |

[Home](https://github.com/Spikeone/PowerHeroes/wiki/Mission-reference#content)   