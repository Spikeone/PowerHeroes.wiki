# Folder structure
TODO
# Scripting
## Events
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