# EW Multi-Embodiment Agent Collaboration

A demo by **Eastworld Robotics** of three robots with different bodies (a humanoid, a ground rover and a quadrotor drone) completing one delivery from end to end. The task runs from a 3D printer indoors to a person outdoors. All three run the **same perception and autonomy stack**: a vision-language model (VLM) plans the task, and LiDAR-inertial SLAM handles localization and mapping. Each embodiment uses their underlying controller for locomotion/ loco-manipulation / obstacle avoidance.

## Demo
> [!NOTE]
> This video is a curated demonstration of what the system can achieve autonomously in a prepared setting. It is not representative of performance in out-of-distribution or in-the-wild scenarios.


[![Demo preview](assets/demo_preview.gif)](EW_DEMO.mp4)

Click the preview to view the full video: [`EW_DEMO.mp4`](EW_DEMO.mp4)

## Architecture

The stack follows the a slow "System 2" that reasons and a fast "System 1" that acts. Everything above the controller is shared across all three robots.

```
           task (natural language)
                     │
┌────────────────────▼─────────────────────┐   shared
│  System 2: orchestration                  │
│  • reads the live camera frames           │
│  • reasons about the scene and obstacles  │
│  • picks and parameterises skills         │
│    e.g. navigate_to_goal, precision land  │
└────────────────────┬─────────────────────┘
                     │ skill calls / goals
┌────────────────────▼─────────────────────┐   shared
│  System 1: perception and navigation      │
│  LIO SLAM (Livox LiDAR + IMU)             │
│  • real-time 6-DoF state estimate         │
│  • dense 3D point-cloud map               │
│  • goal tracking and obstacle avoidance   │
└────────────────────┬─────────────────────┘
                     │ motion commands
┌──────────────┬─────▼────────┬─────────────┐   per platform
│ G1 humanoid  │ AgileX Scout │ Holybro X500│
│ whole body   │ differential │ PX4 flight  │
│ controller   │ drive        | controller  |
|              | controller   │             │
└──────────────┴──────────────┴─────────────┘
```

- **System 2 (orchestration):** each robot takes a task in natural language and reasons over its onboard camera feed.
- **System 1 (perception and navigation):** LiDAR-inertial odometry (LIO) and mapping give each platform a drift-resistant pose and a 3D map. The map is built live from Livox point clouds and works indoors, through lifts and outdoors.
- **Controllers:** the shared layers send motion goals down to each robot's own controller: legged locomotion on the humanoid, a wheeled base on the rover and flight control on the quadrotor.
