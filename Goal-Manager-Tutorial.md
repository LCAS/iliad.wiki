## Adding the goal manager in the launch system
The goal manager should run in the coordinator PC.

Ideally a new pane should be created in: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage/-/blob/master/tmule/iliad-coordinator.yaml, 
with the launch file required from https://github.com/LCAS/iliad/tree/master/iliad_goal_manager/launch.

Example:
```
- name: goal_manager
  panes:
  - roslaunch iliad_goal_manager pallet_load_unload_demo.launch
```
## Goal manager parameters
- `mode`: [0] click and point mode just (bypassing all functionalities, no gui launched),  [1] mission mode (aka normal mode loading all the fancy stuff)

- `orders_file`: path to the xml file containing the pallet orders coming from the ACTOR software. File example:  https://github.com/LCAS/iliad/blob/master/iliad_goal_manager/config/OPTLoading_XMLoutput_20201208153254704.xml

- `parsed_orders_file`: json file containing the parsed order information with the missions created. This parameter is not needed if the `"orders_file"` parameter is been given, the node already parses the file internally and saved the out as `"order_file"_parsed.json`. This was created as an alternative to provide the goal manger a custom set of mission without relying on an xml order file. Example of parsed_orders_file created manually for pallet picking demo: https://github.com/LCAS/iliad/blob/master/iliad_goal_manager/config/pallet_load_unload_orders_parsed.json

- `orders_times_file`: json file specifying the requested starting time for each order. If no file is provided or no time is provided for a certain order, the order is put to the queue as soon as it reaches its turn. The times provided (in seconds) are relative to the time when the `Start orders` button is pressed. Example of file providing starting times for certain orders: https://github.com/LCAS/iliad/blob/master/iliad_goal_manager/config/OPTLoading_XMLoutput_20201208153254704_times.json

- `item_location_file`: json file containing a dictionary that translates the item/product location to the corresponding warehouse semantic location/shelf name. Extra locations that do not need a change such as `home_robotX` should be added here too. Example: https://github.com/LCAS/iliad/blob/master/iliad_goal_manager/config/orkla_item_locations.json

- `locations_coordinates_file`: json file containg a dictionary that translates the semantic location/shelf name (defined in the previous file) into geometric coordinates [x,y,yaw]. Example: https://github.com/LCAS/iliad/blob/master/iliad_goal_manager/config/orkla_location_coordinates.json

- `locations_frame_id`: name of frame where all the previous coordinates are based one. Example: `map_laser2d`

## GUI
![Goal manager GUI](https://user-images.githubusercontent.com/22871605/115374676-f8841600-a1c4-11eb-9471-e9e34e8c70ad.png)
1. Check the files loaded are correct.
2. Click the `Reload list` button to check the robots that are available.
3. Select the robot(s) that you want to use to perform the orders by clicking on top of their names in the `Robots available` list.
4. Select whether you allow exploration activities or not while doing the orders (this can be changed in real time after the orders are started).
5. Click on the `Start orders` button.
6. After starting the orders, the program will check the starting time for incoming order, and add them to queue list as its time arrives (setting all times to 0, means that as soon as the `Start orders` is pressed, all the orders are put in the queue). The program will assign queued orders to a robot as soon as it is free.
7. `Abort all orders` button cancel all the current goals and orders and goes back to the initial state.
8. The `Skip current order` and `Abort current mission` allow to perform the mentioned actions on the selected robot from the `Active robots` list.








