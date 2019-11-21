These are some quick steps to deploy ILIAD cititrucks in a new environment. 

1. Placing Kollmorgen Reflectors:
    1. Place them around 1.5 from floor (i.e. the end of the reflector should be around that height). Not critical height, just ensure they are in the center of the FOV of the laser.
    2. Place them vertically, use a bubble level to ensure that. This is more critical.
    3. Location is not that critical, just choose places with good visibility (at least 3 reflectors visible from any location).
    4. Buy good dual side tape to guarantee they stay fixed.

2. Surveying with Vehicle application
    1. Connect to vehicle
    2. Press "Vehicle" and then read parameters from vehicle.
    3. "Start Position" Ideally set it to make reflectors always in positive coordinates. If you get errors during surveying, try just using default start position. 
    4. "Start Surveying"
    5. Start moving the vehicle around slowly, around 200-300mm/s and smooth, without sudden turns.
    6. When driven around the area and gotten all reflectors you just stop the recording.
    7. Optional optimizations (removing high error detection in red, rotate map ..)
As far as I know, now it should be active. 

3. Recording data for map building:
    1. Start ILIAD system with tmule configuration `iliad-robot-minimal.yaml`. This one does not need coordinator and allows move the robot with a remote controller or manually:
       `tmule --config iliad-robot-minimal.yaml launch`
    2. Start recording launch file to get a rosbag with minimum number of necessary topics:
        `roslaunch iliad_launch_system record_4_mapping.launch robot_id:=5  descriptor:=robotlab`
    3. Start moving the vehicle around slowly, around 200-300mm/s and smooth, without sudden turns.
    4. When environment is covered thoroughly, stop everything. Your rosbag file should be at `~/ros` with the name starting with the value you put on "descriptor" argument (e.g. `robotlab_2019-11-19-11-29-35.bag`)

4. Building your NDT maps:
    1. Start `graph_map` bag processing launcher (don't forget final slash in folder path):
    `roslaunch graph_map mapping_citi_velo16.launch run_bag:=true robot_id:=5 path:=/home/manolofc/.ros/ file_1:=robotlab_2019-11-19-11-29-35.bag`
    2. When bag playing is finished, call services to save maps:
    `rosservice call /graph_node/save_map "{}"`
They will be stored at: `graph_map/maps/` with default names `ndt_map.MAP occupancy_map.pgm  occupancy_map.yaml`
    3. If maps are correct, move the default files to a more meaningful location, like at `iliad_launch_system/maps/`. YAML file has a full path for the pgm file, that you should change to a relative one.

Now you're ready to create your own ILIAD scenario.
