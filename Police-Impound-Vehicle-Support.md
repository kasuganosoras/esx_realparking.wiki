This script is support [esx_policejob](https://github.com/ESX-Org/esx_policejob/) police impound vehicle, you need to modify the esx_policejob script to make it compatible.

1. Edit __[esx]/esx_policejob/client/main.lua__
2. Find __[function ImpoundVehicle(vehicle)](https://github.com/ESX-Org/esx_policejob/blob/master/client/main.lua#L1555)__
3. Modifiy it like this:
```lua
function ImpoundVehicle(vehicle)
	TriggerEvent("esx_realparking:impoundVehicle", vehicle)
	ESX.Game.DeleteVehicle(vehicle) 
	ESX.ShowNotification(_U('impound_successful'))
	CurrentTask.Busy = false
end
```
4. Save and restart your server