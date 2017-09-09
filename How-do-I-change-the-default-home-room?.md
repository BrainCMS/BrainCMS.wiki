To change the default home room for **new users** just signing up, edit the brain-config.php file located in system > brain-config.php at line 22 (by default).

    $hotel['homeRoom'] = '0'; //Set the start room when you get in the hotel

## SQL Query
    UPDATE users SET home_room = 'ROOM_ID'

## SQL Query
    UPDATE `users` SET `home_room` = 'ROOM_ID';
    ALTER TABLE `users` ALTER COLUMN `home_room` SET DEFAULT 'ROOM_ID';

## Navicat
Try: Design Table, find home_room and then change Default to the number and save.