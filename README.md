# Foxglove extension registry

A public registry for [Foxglove extensions](https://docs.foxglove.dev/docs/visualization/extensions/introduction/). Extensions here are available for install within
Foxglove under the extension settings.

## Adding your extension to the registry

1. Write your custom Foxglove extension, starting with our [create-foxglove-extension](https://github.com/foxglove/create-foxglove-extension) tool.
1. Run `yarn package` in your extension to package it up into a .foxe file.
1. Publish your .foxe file somewhere public. We recommend [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) alongside your code.
1. Open a PR in this repo to update `extensions.json` and this `README`'s "Extensions" section with your extension information.
1. Once we merge your PR, users will be able to discover your extension by browsing within Foxglove.

# Extensions

- [2D orientation](https://github.com/CourchesneA/foxglove-orientation-panel) - Visualize 2D orientation from ROS imu or quaternion messages
- [2D VEX Panel](https://github.com/Daniel-Alp/foxglove-vex-2d-panel) - Visualize 2D paths on a VEX field in real-time
- [3D Tiles](https://github.com/kubojion/foxglove-3d-tiles) - Photorealistic 3D map visualization and interactive waypoint publishing for ROS 2
- [Apollo Cyber Record](https://github.com/XiaoJiaoYaZi/foxglove-cyber_record-extension) - Read Apollo Cyber RT `.record` files with embedded protobuf schemas
- [Autoware Foxglove Extensions](https://github.com/tier4/AutowareFoxgloveExtensions) - Support for Autoware message types
- [Bar Display](https://github.com/laszloturanyi/foxglove-bar-display-extension) - Customizable bar display for scalar values with configurable min/max ranges, colors, orientations, and advanced fill behaviors
- [Battery level indicator](https://github.com/Lynxdrone/foxglove-battery-extension) - Compact battery level indicator
- [Behavior Tree](https://github.com/polymathrobotics/foxglove_extensions/tree/main/behavior-tree) - Visualization and information on Behavior Trees for robotics applications
- [Blank Panel](https://github.com/foxglove/blank-panel-extension) – Add a little space to your layout
- [Button](https://github.com/adityakamath/foxglove_extensions/tree/main/button) - Configurable toggle/push button that publishes std_msgs/Bool on a topic or calls a std_srvs/SetBool service on state change
- [cap](https://github.com/kylerniemann/cap) - Foxglove extension for historical ROS bag and MCAP scene search, snippets, camera previews, and click-to-seek results
- [Cloudini Converter](https://github.com/facontidavide/cloudini) - Convert CompressedPointCloud2 messages into PointCloud2 messages at runtime
- [Control Extension](https://github.com/XENONFFM/foxglove-control-extension) - Foxglove panels for remote control using a gampad/joystick/keyboard.
- [Depth RVL Decoder](https://github.com/makeecat/foxglove-depth-rvl) - Foxglove schema converter that turns RVL compressed depth images into sensor_msgs/Image depth frames.
- [FFmpeg Image Transport Schema Converter](https://github.com/tier4/FfmpegImageTransportSchemaConverter) - Convert ffmpeg_image_transport FFMPEGPacket messages to foxglove.CompressedVideo for H.264/H.265/VP9/AV1 video playback
- [Flight Indicators](https://github.com/zalandemeter/foxglove-flight-indicators) - Six classic aviation instrument panels — airspeed, altimeter, attitude, heading, turn coordinator, and variometer
- [Gauge Utils](https://github.com/PuYuuu/foxglove-gauge-extension/) - Visualize vehicle data with customizable gauges: speedometer, steering wheel, and time series charts
- [Geofence Analyzer](https://github.com/hippopond/foxglove-geofence-analyzer) - Geospatial zone analysis tool for Foxglove
- [Grasp Analyzer](https://github.com/hippopond/foxglove-grasp-analyzer) - Dynamically identify semantic grasp phases (Attempt, Miss, Hold, Release) from flattened ML datasets and native ROS 2 telemetry.
- [Joint State Publisher](https://github.com/rogy-ken/foxglove-joint-state-publisher) - Publish joint state with slider UI.
- [Joystick Connector](https://github.com/zalandemeter/foxglove-joystick-connector) - Publish sensor_msgs/msg/Joy from a physical gamepad or a virtual on-screen joystick
- [Joystick/gamepad control](https://github.com/joshnewans/foxglove-joystick) - Receive/monitor/generate joystick and gamepad controls
- [Livox CustomMsg Converter](https://github.com/leonardonels/foxglove-livox-extension) - Converts livox_ros_driver2/msg/CustomMsg to foxglove.PointCloud so Livox point clouds render in the 3D panel
- [LogMessageViewer Panel](https://github.com/flypyka/foxglove-extensions) - Displays any foxglove.Log messages received during the entire displayed timeline.
- [Markdown](https://github.com/polymathrobotics/foxglove_extensions/tree/main/markdown) - Basic markdown renderer extension for documentation and notes
- [MatricDecode](https://github.com/MaticianInc/MatricDecode) - Extremely fast h.264 decoder based on WebAssembly
- [MCAP Recorder](https://github.com/qrafty-ai/foxglove_recorder_ui) - ROSBAG recorder ui with topic selection support
- [MuSHR](https://github.com/mcdoerr/foxglove-mushr-extension) – Use custom buttons with the MuShr package
- [Orientation Panel 2D](https://github.com/peek-robotics/foxglove-orientation-panel-2d) - A 2D visualization of orientation data from ROS messages with toggleable roll, pitch, and yaw displays
- [Orientation Panel 3D](https://github.com/peek-robotics/foxglove-orientation-panel-3d) - A simple 3D visualization of orientation from topics containing quaternions
- [Odometry to Pose Converter](https://github.com/comrob/foxglove-extensions-crl/tree/main/odom-converter) - Converts nav_msgs/msg/Odometry to PoseStamped and SceneUpdate with configurable per-topic 3D trail visualization
- [Plotly](https://github.com/mvi-llc/plotly-panel) - Render plotly.Plot JSON messages
- [Polygon ROS](https://github.com/fireflyautomatix/foxglove-polygon-ros) - Visualize complex polygons
- [PX4 Converter](https://github.com/foxglove/px4_converter) - Extended visualization of PX4 messages in Foxglove panels
- [Parameter Editor](https://github.com/RobotX-Workshops/foxglove-params) - View and adjust ROS parameters of any type with sliders, checkboxes and numeric inputs, without a separate rosbridge server
- [ROS2 Graph](https://github.com/polymathrobotics/foxglove_extensions/tree/main/ros2-graph) - Visualization and information on nodes, topics and other ROS2 Graph data (requires running [Graph Monitor](https://github.com/ros-tooling/graph-monitor))
- [ROS2 Parameters](https://github.com/danclapp4/ros2-parameter-extension) - Interact with ROS2 Parameters
- [ros2_medkit Diagnostics](https://github.com/selfpatch/ros2_medkit_foxglove_extension) - Turn ROS 2 failures into structured faults on a SOVD entity tree, over the ros2_medkit gateway
- [SidewaysTeleop](https://github.com/rscova/foxglove-sideways-teleop-extension) – Use an Xbox controller to control a robot
- [String Panel](https://github.com/Ry0/foxglove-string-panel) - This extension displays the string data of std_msg/String or std_msg/msg/String on the panel.
- [Teleop Twist Keyboard](https://github.com/usedhondacivic/foxglove-teleop-twist-keyboard) - A foxglove version of the ROS teleop_twist_keyboard node, used to publish Twist messages based on keyboard control.
- [Virtual Joystick](https://github.com/yulong88888/foxglove-nipple) - Easier to use twist topic publisher
- [Webcam](https://github.com/joshnewans/foxglove-webcam) - Republish webcam data into ROS
- [WrenchStamped Panel](https://github.com/Ry0/foxglove-wrench-stamped-panel) - This extension displays the string data of geometry_msgs/WrenchStamped.msg or geometry_msgs/msg/WrenchStamped.msg on the panel.
