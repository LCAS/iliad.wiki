
# ILIAD Robots
Currently in ILIAD we have the following robots with these configurations:

| robot_id  | type      | sensors                                    | Location | Notes               |
| -------- | ----------- |-------------------------------------------- | ---------- | --------------------- |
| robot1 | cititruck | safety_laser <br> nav_laser                     | ORU      |                     |
| robot2 | cititruck | safety_laser <br> nav_laser                     | ORU      |                     |
| robot3 | bt_truck  |                                            | ORU      |                     |
| robot4 | cititruck | safety_laser <br> nav_laser <br> velodyne_16 <br> kinect2 | UoL      | Onboard PC with GPU |
| robot5 | cititruck | safety_laser <br> nav_laser <br> velodyne_16 <br> kinect2 | UoL      | Onboard PC with GPU |
| robot6 | bt_truck  |                                            | Pisa     | Manipulator onboard |
| robot7 | cititruck | safety_laser <br> nav_laser                     | ORU      | Snowwhite           |

# Robot naming
Robots are identified by robot_id field, which follows the convention "robot"+[0-9]. This is used also as namespacing prefix.

# Sensors
These are the sensors used in robots:

| name |  Description | 
|------|--------------|
| kinect2 | Microsoft Kinect One |
| safety_laser | Sick 300 (tipically on floor) | 
|nav_laser |Kollmorgen laser |
|velodyne_16| 16 beams velodyne|
|asus|  Asus Live Pro camera   |
|realsense| Intel RealSense camera  |

# Topics
### Robot-local topics
Topics specific to a robot must be prefixed following the following convention:
`/[robot_id]/[submodule]/`

Currently we have the following submodules:
- sensors
- control
- planning
- localization
- perception
- perception_internal

So, for example, robot1 should have its topis in the following categories:
```
/robot1/sensors/
/robot1/control/
/robot1/planning/
/robot1/localization/
/robot1/perception/
```
A possible list of topics in robot1 would be:
```
/robot1/control/controller/commands
/robot1/control/arm_controller/...
/robot1/planning/generate_path_iliad/iliad_smp/graph
/robot1/sensors/safety_laser
/robot1/sensors/nav_laser
```


### Fleet-level topics
These topics are common to all robots, so no robot prefixing. We contemplate the following submodules:

- coordination
- gazebo [in simulation] 
- tf
- maps

A possible list of fleet-level topics would be:
```
/maps/map_2d_laser
/maps/map_velodyne
/maps/map_planning
/tf
/gazebo/models
/coordination/...
```

# TF frames

Like topics, tfs related to a robot have to be namespaced. For example, for robot1 
- robot1/base_footprint
- robot1/base_link
- robot1/odom
- robot1/map

Sensor tfs use the name of the corresponding sensor with the suffix "_link":
```
safety_laser on robot1 → /obot1/safety_laser_link
```
### List of frames:

| tf | parent | publisher | description |
| ----- | ---- | ----- | ----- |
|world| [none] | [none] | one reference to rule them all 
|map_planning| world | manual transform? |  |
|map_2dlaser| world | ? |  |
|map_velodyne| world | manual transform? |  |
|robotX/odom| map_2dlaser/map_velodyne | amcl/reflector | depends on initial pose robot pose on the map  |
|robotX/base_footprint| robotX/odom | controller |  |
|robotX/base_link (and beyond)| robotX/base_footprint | urdf |  |