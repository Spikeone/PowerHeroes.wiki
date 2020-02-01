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
