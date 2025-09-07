# InstantMessageModule Documentation

## Overview

The `InstantMessageModule` is a core shared region module in Akisim that handles instant messaging functionality between avatars. It implements the `ISharedRegionModule` interface and is responsible for processing, validating, and routing instant messages within the virtual world.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/InstantMessage/InstantMessageModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.InstantMessage`

## Class Definition

```csharp
public class InstantMessageModule : ISharedRegionModule
```

## Dependencies

- **OpenMetaverse**: For UUID handling and instant message structures
- **OpenSim.Framework**: Core framework classes and utilities
- **OpenSim.Region.Framework.Interfaces**: Region module interfaces
- **OpenSim.Region.Framework.Scenes**: Scene management
- **ThreadedClasses**: Thread-safe collections
- **Nini.Config**: Configuration management
- **log4net**: Logging framework

## Configuration

The module is configured through the `[Messaging]` section in OpenSim configuration files:

```ini
[Messaging]
InstantMessageModule = InstantMessageModule
```

If this configuration is not set to "InstantMessageModule", the module will not be enabled.

## Key Components

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `m_enabled` | `bool` | Indicates whether the module is active |
| `m_scenes` | `RwLockedList<Scene>` | Thread-safe list of managed scenes |
| `m_TransferModule` | `IMessageTransferModule` | Interface to the message transfer subsystem |

### Supported Message Types

The module handles the following instant message dialog types:

- `MessageFromAgent`: Direct messages between users
- `StartTyping`: Typing indicator start notifications
- `StopTyping`: Typing indicator stop notifications  
- `BusyAutoResponse`: Automatic busy/away responses
- `MessageFromObject`: Messages from scripted objects

## Module Lifecycle

### 1. Initialization (`Initialise`)

- Reads configuration from the `[Messaging]` section
- Enables the module only if properly configured
- **File**: `InstantMessageModule.cs:56`

### 2. Region Addition (`AddRegion`)

- Adds new regions to the managed scenes list
- Only processes regions if the module is enabled
- **File**: `InstantMessageModule.cs:69`

### 3. Region Loading (`RegionLoaded`)

- Requests the `IMessageTransferModule` interface from the scene
- Sets up event handlers for client connections and incoming messages
- Disables the module if no message transfer module is available
- **File**: `InstantMessageModule.cs:78`

### 4. Region Removal (`RemoveRegion`)

- Removes regions from the managed scenes list
- **File**: `InstantMessageModule.cs:101`

## Event Handling

### Client Connection (`OnClientConnect`)

When a new client connects to a region:

1. Subscribes to the client's `OnInstantMessage` event
2. Links the client to the instant message processing pipeline
- **File**: `InstantMessageModule.cs:110`

### Instant Message Processing (`OnInstantMessage`)

Core message processing workflow:

1. **Validation**: Checks if transfer module is available
2. **Message Type Filtering**: Only processes supported dialog types
3. **Timestamp Handling**: Sets timestamp if not already present
4. **Online Status**: Marks messages as online (offline = 0) for connected clients
5. **Message Transfer**: Delegates to `IMessageTransferModule`
6. **Error Handling**: Sends auto-response if message delivery fails

**File**: `InstantMessageModule.cs:135`

### Grid Message Handling (`OnGridInstantMessage`)

Processes incoming messages from the grid:

1. Receives messages from other regions or grid services
2. Routes them through the standard message processing pipeline
3. Bypasses client-specific handling since the recipient is local

**File**: `InstantMessageModule.cs:190`

## Error Handling

### Missing Transfer Module

If no `IMessageTransferModule` is found during region loading:

1. Logs error: "No message transfer module, IM will not work!"
2. Unregisters event handlers to prevent orphaned subscriptions
3. Clears the scenes list and disables the module
4. **File**: `InstantMessageModule.cs:89`

### Message Delivery Failure

When message transfer fails:

1. Ignores failures for typing notifications and object messages
2. Sends system auto-response to sender: "Unable to send instant message. User is not logged in."
3. Uses `BusyAutoResponse` dialog type for the error message
4. **File**: `InstantMessageModule.cs:177`

## Integration Points

### Message Transfer Module

- **Dependency**: Requires `IMessageTransferModule` to function
- **Purpose**: Handles the actual routing and delivery of messages
- **Failure Mode**: Module disables itself if transfer module unavailable

### Event Manager Integration

The module integrates with the Scene Event Manager through two key events:

- `OnNewClient`: Triggered when clients connect
- `OnIncomingInstantMessage`: Triggered for grid-level message routing

## Threading Considerations

- Uses `RwLockedList<Scene>` for thread-safe scene management
- Event handlers may be called from multiple threads
- Message processing includes callback delegates for asynchronous operations

## Recent Changes

### Mono.Addins Removal

As part of the ongoing architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension]` attribute decoration
- Module now registered directly in `ModuleFactory.cs`
- **Impact**: Improved startup performance and reduced dependencies

## Related Modules

- **MuteListModule**: Handles user block/ignore functionality
- **PresenceModule**: Manages user presence and availability status
- **HGMessageTransferModule**: Implements the actual message transfer mechanism

## Configuration Examples

### Basic Configuration
```ini
[Messaging]
InstantMessageModule = InstantMessageModule
```

### Disabled Configuration
```ini
[Messaging]
InstantMessageModule = None
```

## Troubleshooting

### Common Issues

1. **Messages not working**: Check for "No message transfer module" error in logs
2. **Module not loading**: Verify `[Messaging]` configuration section
3. **Performance issues**: Monitor thread-safe collections usage

### Debug Information

The module uses log4net for debugging. Enable debug logging to trace message flow and identify issues.

## API Reference

### Public Methods

| Method | Purpose | Parameters |
|--------|---------|------------|
| `Initialise(IConfigSource)` | Module initialization | Configuration source |
| `AddRegion(Scene)` | Add region to management | Scene to add |
| `RegionLoaded(Scene)` | Complete region setup | Loaded scene |
| `RemoveRegion(Scene)` | Remove region | Scene to remove |
| `PostInitialise()` | Post-initialization hook | None |
| `Close()` | Module shutdown | None |

### Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "InstantMessageModule" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |

## Version Information

- **Last Modified**: Part of Mono.Addins removal initiative
- **Compatibility**: OpenSim 0.9.x and later
- **Status**: Active development



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: