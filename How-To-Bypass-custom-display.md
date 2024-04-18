[Display](https://community.bistudio.com/wiki/Display) or interface such as Map, Inventory or Zeus, you may find official list here [IDD List - Arma 3](https://community.bistudio.com/wiki/Arma_3:_IDD_List). Autorun rework will use `LEON_Autorun_displayAllow` variable, you may make mission way by [init.sqf](https://community.bistudio.com/wiki/Event_Scripts#init.sqf) or difference between player by [initPlayerLocal.sqf](https://community.bistudio.com/wiki/Event_Scripts#initPlayerLocal.sqf)

### What type of value do I need put inside the array?
IDD Number such as 0 or 10

### Basic IDD list
* 12 - map
* 160 - uav terminal
* 312 - zeus
* 314 - camera
* 602 - inventory
* 632 - team switch
* 60492 - spectator

### Which display will bypass in default?
Map

### Example
```sqf
LEON_Autorun_displayAllow = [12]; // this will bypass the map interface
```
