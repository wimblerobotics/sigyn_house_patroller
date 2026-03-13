# AI_CONTEXT.md — sigyn_house_patroller

This file provides context for AI coding assistants working in this repository.

## Package Purpose

`sigyn_house_patroller` is a comprehensive ROS 2 package for autonomous house monitoring 
and security patrol using behavior trees, advanced threat detection, and intelligent 
navigation. The system performs systematic room-by-room patrols, monitors for threats 
(battery issues, temperature anomalies, door states, changes), and provides notifications 
when issues are detected.

## Repository Structure

```
sigyn_house_patroller/
├── AI_CONTEXT.md              # This file
├── CMakeLists.txt             # Build configuration (ament_cmake)
├── package.xml                # ROS 2 package manifest
├── README.md                  # User-facing documentation
├── LICENSE                    # Apache-2.0
├── action/
│   └── PatrolToWaypoint.action  # Patrol action definition
├── config/
│   ├── behavior_trees/        # XML behavior tree definitions
│   ├── patrol_config.yaml     # Main configuration (email, thresholds, etc.)
│   ├── rooms.yaml             # Room definitions and door locations
│   └── waypoints.yaml         # Waypoint database for navigation
├── include/sigyn_house_patroller/
│   ├── behavior_tree/         # Behavior tree node headers
│   └── core/                  # Core system headers
├── launch/
│   ├── all_nodes.launch.py           # Launch all components
│   ├── patrol_manager.launch.py     # Main patrol manager
│   ├── behavior_tree_manager.launch.py
│   └── [other component launches]
├── msg/
│   ├── PatrolStatus.msg       # Current patrol state
│   ├── RoomIdentification.msg # Room identification info
│   ├── SystemHealth.msg       # System health metrics
│   └── ThreatAlert.msg        # Threat detection alerts
├── src/
│   ├── behavior_tree/         # Behavior tree node implementations
│   ├── core/                  # Core system implementations
│   │   ├── patrol_manager.cpp
│   │   ├── waypoint_manager.cpp
│   │   ├── navigation_coordinator.cpp
│   │   └── threat_detection_manager.cpp
│   ├── nodes/                 # Individual monitoring nodes
│   └── sigyn_house_patroller_node.cpp  # Main entry point
└── srv/
    ├── GetRoomInfo.srv        # Query room information
    └── SetPatrolMode.srv      # Set patrol operational mode
```

## Core Components

### Patrol Manager
Central orchestrator that coordinates waypoint navigation, threat detection, and patrol 
modes (IDLE, FULL_PATROL, ROOM_INSPECTION, EMERGENCY_RESPONSE).

### Waypoint Manager
Manages waypoint sequences from waypoints.yaml, including room-based navigation and 
waypoint optimization.

### Navigation Coordinator
Interface to Nav2 stack for autonomous navigation with recovery behaviors.

### Threat Detection Manager
Coordinates multi-modal threat detection:
- Battery level monitoring
- Temperature anomaly detection
- Door state monitoring
- Visual change detection

### Behavior Tree Manager
Implements robust decision-making using BehaviorTree.CPP for complex patrol logic and 
fallback behaviors.

## Custom Messages

### ThreatAlert.msg
Published on `/threat_alerts` when threats are detected.

### PatrolStatus.msg
Published on `/patrol_status` with current patrol state and progress.

### SystemHealth.msg
Published on `/system_health` with system performance metrics.

### RoomIdentification.msg
Room identification information for navigation context.

## Configuration Files

### waypoints.yaml
Defines navigation waypoints across rooms (living room, kitchen, bedrooms, bathroom, etc.)
with position, orientation, dwell time, required sensors, and priority.

### rooms.yaml
Defines room boundaries, normal conditions (temperature, humidity), typical threats,
and door locations with expected states.

### patrol_config.yaml
Main configuration including:
- Patrol timeouts and navigation parameters
- Email notification settings (SMTP)
- Emergency response settings
- Battery and temperature thresholds
- Frame IDs and topic names

## Dependencies

- ROS 2 Jazzy
- Navigation2 (Nav2) stack
- BehaviorTree.CPP v3
- PCL (Point Cloud Library)
- OpenCV (cv_bridge)
- sqlite3
- Standard geometry, sensor, and navigation messages

## Launch Patterns

The package can be launched with individual components or all at once:

```bash
# Launch patrol manager only
ros2 launch sigyn_house_patroller patrol_manager.launch.py

# Launch all components
ros2 launch sigyn_house_patroller all_nodes.launch.py
```

## Coding Standards

- **Style**: Google C++ Style Guide
- **License**: Apache-2.0
- **Headers**: All source files must include SPDX-License-Identifier and copyright
- **Naming**: PascalCase for classes, snake_case for functions/variables
- **Documentation**: Doxygen-style comments for public APIs

## Integration with Sigyn2

This package is part of the Sigyn2 robotics platform and integrates with:
- Nav2 navigation stack
- sigyn_notifier for alert notifications
- Standard Sigyn robot hardware (sensors, battery monitoring)
- AMCL localization and costmap layers

The package is designed to be launched independently when house patrol functionality 
is needed, rather than being part of the main robot bringup.
