# BSScene (BulletSim Physics Scene)

## Overview

`BSScene` is the primary physics scene implementation for the BulletSim physics engine in Akisim. It provides realistic physics simulation including collision detection, rigid body dynamics, constraints, and terrain physics. This module serves as the interface between OpenSim's scene management and the Bullet Physics library.

## Location

- **File**: `src/OpenSim.Region.PhysicsModule.BulletS/BSScene.cs`
- **Namespace**: `OpenSim.Region.PhysicsModule.BulletS`
- **Interfaces**: `PhysicsScene`, `IPhysicsParameters`, `INonSharedRegionModule`

## Core Functionality

### Physics Engine Integration

- **Bullet Physics**: Integrates with Bullet Physics library (managed or unmanaged versions)
- **Multi-threading**: Supports running physics simulation on separate thread
- **Performance**: Optimized for real-time simulation with configurable parameters
- **Cross-platform**: Works on Windows, Linux, and macOS

### Simulation Features

#### Rigid Body Dynamics
- Full 6-DOF (degrees of freedom) physics simulation
- Mass, inertia, and material property simulation
- Collision response and momentum conservation
- Gravity and external force application

#### Collision Detection
- Broad-phase and narrow-phase collision detection
- Collision callbacks for script events
- Collision filtering and groups
- Continuous collision detection for fast-moving objects

#### Constraints and Joints
- Hinge joints, ball-socket joints, slider constraints
- Spring and damping parameters
- Breakable constraints with force limits
- Vehicle constraints for complex behaviors

#### Terrain Physics
- Heightfield-based terrain collision
- Dynamic terrain updates
- Water level simulation
- Mesh-based terrain support

## Architecture

### Core Components

#### Physics Objects Management
```
PhysObjects (ConcurrentDictionary<uint, BSPhysObject>)
├── Avatars - Character physics bodies
├── Prims - Scene object physics bodies
└── Terrain - Ground collision meshes
```

#### Collision Tracking
- `ObjectsWithCollisions`: Active collision tracking
- `ObjectsWithNoMoreCollisions`: Collision end events
- `CollisionLock`: Thread-safe collision processing

#### Update System
- `ObjectsWithUpdates`: Objects requiring property updates
- `UpdateLock`: Thread-safe update processing
- Taint system for deferred operations

### Threading Model

#### Simulation Thread
- Optional separate thread for physics computation
- `m_updateWaitEvent`: Synchronization with main thread
- `PhysicsEngineLock`: Critical section protection

#### Taint System
```
Taint Operations Queue:
├── _taintOperations - Pre-step operations
├── _postTaintOperations - Post-taint operations
└── _postStepOperations - Post-step operations
```

## Configuration Parameters

### Timing Parameters
- `m_maxSubSteps`: Maximum physics sub-steps per frame
- `m_fixedTimeStep`: Fixed time increment for physics
- `NominalFrameRate`: Target simulation frame rate
- `LastTimeStep`: Actual time step duration

### Performance Tuning
- `m_maxCollisionsPerFrame`: Collision processing limit
- `m_maxUpdatesPerFrame`: Update processing limit
- `PhysicsMetricDumpFrames`: Performance monitoring interval

### Memory Management
- `m_collisionArray`: Pre-allocated collision buffer
- `m_updateArray`: Pre-allocated update buffer
- `UnmanagedParams`: Configuration passed to native code

## Key Methods

### Lifecycle Management
- `Initialise(IConfigSource)`: Module initialization
- `AddRegion(Scene)`: Region attachment
- `RegionLoaded(Scene)`: Post-load initialization
- `RemoveRegion(Scene)`: Cleanup and shutdown

### Physics Simulation
- `Simulate(float timeStep)`: Main simulation step
- `BeforeStep/AfterStep`: Pre/post simulation events
- `ProcessTaints()`: Execute deferred operations

### Object Management
- `AddPhysicsActorTaint()`: Schedule physics updates
- `TaintedObject()`: Queue taint operations
- Collision and update processing

## Debugging and Monitoring

### Logging System
- `PhysicsLogging`: Detailed physics event logging
- `m_physicsLoggingEnabled`: Toggle for debug output
- Configurable log file rotation and formatting

### Performance Metrics
- Simulation step timing
- Collision processing statistics
- Memory usage tracking
- Frame rate monitoring

### Debug Features
- Physical object dumping
- Constraint visualization
- Collision shape debugging
- Parameter runtime modification

## Module Configuration

### Required Configuration
```ini
[Startup]
physics = BulletSim

[BulletSim]
; Physics engine parameters
; See ConfigurationParameters for full list
```

### Optional Settings
- Threading mode (single/multi-threaded)
- Performance tuning parameters
- Debug and logging options
- Material property overrides

## Dependencies

### Core Dependencies
- **Bullet Physics**: Native physics library
- **OpenSim.Region.PhysicsModules.SharedBase**: Base physics interfaces
- **OpenSim.Framework**: Core framework components

### Optional Dependencies
- **BSAPITemplate**: Physics engine abstraction layer
- **BSShapeCollection**: Collision shape management
- **BSTerrainManager**: Terrain physics handling

## Integration Points

### Scene Integration
- Registers with physics system during region loading
- Processes physics events from scene objects
- Provides physics queries for ray casting and collision testing

### Avatar Physics
- Character controller implementation
- Walking, flying, and collision response
- Animation system integration

### Vehicle Physics
- Complex vehicle dynamics
- Wheel/ground interaction
- Aerodynamics simulation

## Performance Considerations

### Optimization Features
- Spatial partitioning for collision detection
- Level-of-detail physics for distant objects
- Sleeping objects to reduce CPU usage
- Batch processing of similar operations

### Scalability
- Configurable simulation quality vs. performance trade-offs
- Multi-threading support for CPU-bound scenarios
- Memory pool management for reduced allocations

## Error Handling

- Graceful degradation on physics engine failures
- Automatic recovery from invalid physics states
- Comprehensive error logging and diagnostics
- Fallback to simpler physics when necessary

## Security Considerations

- Parameter validation to prevent physics exploits
- Resource limits to prevent DoS attacks
- Safe handling of untrusted mesh data
- Isolation between different physics objects


# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: