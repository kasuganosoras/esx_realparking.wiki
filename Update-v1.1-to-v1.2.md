The 1.2 version is added the parking card support, player can free parking if they have the parking card.

If you are using 1.1 version, please follow this to update:

1. Download 1.2 version (In the [release page](https://github.com/kasuganosoras/esx_realparking/releases))
2. Extract the files
3. Use the new files to replace the `client/main.lua` and `server/main.lua`
4. Execute this in the database
```
INSERT INTO `ets`.`items`(`name`, `label`, `limit`) VALUES ('parkingcard', 'Parking Card', -1);
```
If you using ESX 1.2.0 version, please execute this:
```
INSERT INTO `ets`.`items`(`name`, `label`, `weight`) VALUES ('parkingcard', 'Parking Card', 1);
```
5. Restart the server