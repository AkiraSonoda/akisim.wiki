# PresenceModule Documentation

## Overview

The `PresenceModule` is a shared region module in Akisim that manages user presence information and online status tracking. It implements both `ISharedRegionModule` and `IPresenceModule` interfaces, providing functionality to track which users are online or offline across the grid and notify clients of status changes.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/InstantMessage/PresenceModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.InstantMessage`

## Class Definition

```csharp
public class PresenceModule : ISharedRegionModule, IPresenceModule
```

## Dependencies

- **OpenMetaverse**: UUID handling and network structures
- **OpenSim.Framework**: Core framework utilities
- **OpenSim.Region.Framework.Interfaces**: Region and presence module interfaces
- **OpenSim.Region.Framework.Scenes**: Scene management
- **OpenSim.Services.Interfaces**: Service interface definitions including PresenceInfo
- **Nwc.XmlRpc**: XML-RPC communication support
- **Nini.Config**: Configuration management
- **log4net**: Logging framework

## Key Components

### Core Properties

| Property | Type | Description |
|----------|------|-------------|
| `m_Scenes` | `List<Scene>` | Collection of scenes managed by this module |
| `m_PresenceService` | `IPresenceService` | Backend service for presence operations |

### Events

| Event | Type | Purpose |
|-------|------|---------|
| `OnPresenceChange` | `PresenceChange` | Fired when user presence status changes |
| `OnBulkPresenceData` | `BulkPresenceData` | Fired when bulk presence data is available |

**Note**: These events are declared but currently unused (pragma warning 0067 disabled).

### Service Access

The module uses lazy initialization for the presence service:

```csharp
protected IPresenceService PresenceService
{
    get
    {
        if (m_PresenceService == null)
        {
            if (m_Scenes.Count > 0)
                m_PresenceService = m_Scenes[0].RequestModuleInterface<IPresenceService>();
        }
        return m_PresenceService;
    }
}
```

**File**: `PresenceModule.cs:59`

## Module Lifecycle

### 1. Initialization (`Initialise`)

- Currently a no-op placeholder
- No specific configuration required
- **File**: `PresenceModule.cs:73`

### 2. Region Addition (`AddRegion`)

- Adds scenes to the managed collection
- Registers for new client connection events
- Registers itself as the IPresenceModule implementation
- **File**: `PresenceModule.cs:77`

### 3. Region Loading (`RegionLoaded`)

- Currently a no-op placeholder
- **File**: `PresenceModule.cs:86`

### 4. Region Removal (`RemoveRegion`)

- Removes scenes from the managed collection
- **File**: `PresenceModule.cs:90`

### 5. Post-Initialization (`PostInitialise`)

- Currently a no-op placeholder
- **File**: `PresenceModule.cs:95`

### 6. Close (`Close`)

- Currently a no-op placeholder
- **File**: `PresenceModule.cs:99`

## Core Functionality

### Client Connection Handling (`OnNewClient`)

When a new client connects:

1. Registers a generic packet handler for "requestonlinenotification"
2. Links the client to the online notification system
3. **File**: `PresenceModule.cs:117`

### Online Notification Processing (`OnRequestOnlineNotification`)

Handles client requests for online status of specific users:

1. **Input Validation**: Ensures sender is a valid IClientAPI
2. **Service Query**: Requests presence information from IPresenceService
3. **Status Classification**: Separates users into online and offline lists
4. **Client Notification**: Sends appropriate online/offline notifications

**File**: `PresenceModule.cs:122`

#### Processing Workflow

1. **Request Processing**:
   - Receives list of user UUIDs to check
   - Queries `PresenceService.GetAgents()` for status information

2. **Status Determination**:
   - Creates separate lists for online and offline users
   - Processes `PresenceInfo` objects to identify online users
   - Determines offline users by exclusion

3. **Client Response**:
   - Calls `client.SendAgentOnline()` for online users
   - Calls `client.SendAgentOffline()` for offline users

### Bulk Presence Data (`RequestBulkPresenceData`)

Currently implemented as a no-op placeholder:

```csharp
public void RequestBulkPresenceData(UUID[] users)
{
    // Implementation placeholder
}
```

**File**: `PresenceModule.cs:113`

## Interface Implementation

### ISharedRegionModule Interface

| Method | Purpose | Implementation Status |
|--------|---------|---------------------|
| `Initialise()` | Module initialization | Placeholder (no-op) |
| `AddRegion()` | Scene registration | Fully implemented |
| `RegionLoaded()` | Post-load setup | Placeholder (no-op) |
| `RemoveRegion()` | Scene cleanup | Fully implemented |
| `PostInitialise()` | Final initialization | Placeholder (no-op) |
| `Close()` | Module shutdown | Placeholder (no-op) |
| `Name` | Module identification | Returns "PresenceModule" |
| `ReplaceableInterface` | Interface replacement | Returns null |

### IPresenceModule Interface

| Method | Purpose | Implementation Status |
|--------|---------|---------------------|
| `RequestBulkPresenceData()` | Bulk presence requests | Placeholder (no-op) |
| `OnPresenceChange` | Presence change events | Event declared but unused |
| `OnBulkPresenceData` | Bulk data events | Event declared but unused |

## Integration Points

### IPresenceService Integration

The module acts as a client-facing interface to the backend presence service:

- **GetAgents()**: Retrieves presence information for specified user arrays
- **Service Discovery**: Uses scene's module interface system
- **Lazy Loading**: Service reference obtained on first use

### Client API Integration

Integrates with the client communication system:

- **Generic Packet Handler**: Processes "requestonlinenotification" packets
- **SendAgentOnline()**: Notifies client of online users
- **SendAgentOffline()**: Notifies client of offline users

### Scene Event System

- **OnNewClient**: Automatic registration for client connection events
- **Module Interface**: Registers as IPresenceModule for scene access

## Data Flow

### Online Notification Request Flow

```
Client Request
    ↓
OnRequestOnlineNotification()
    ↓
PresenceService.GetAgents()
    ↓
Status Classification (Online/Offline)
    ↓
Client Notifications (SendAgentOnline/SendAgentOffline)
```

### Presence Data Processing

1. **Input**: Array of user UUID strings from client
2. **Query**: Convert to PresenceInfo objects via service call
3. **Processing**: 
   - Extract online users from PresenceInfo results
   - Identify offline users by comparing input against online list
4. **Output**: Separate notifications for online and offline status

## Error Handling

### Service Availability

The module handles missing presence service gracefully:

- Returns null from `PresenceService` property if no service available
- Methods that depend on the service should check for null before use

### Client Validation

Online notification processing includes client validation:

```csharp
if (sender is not IClientAPI)
    return;
```

**File**: `PresenceModule.cs:124`

### Duplicate Prevention

The online status processing prevents duplicate entries:

```csharp
if (!online.Contains(uuid))
    online.Add(uuid);
```

**File**: `PresenceModule.cs:138`

## Threading Considerations

- Uses standard `List<Scene>` collection (not thread-safe)
- Event handlers may be called from multiple threads
- Service calls assumed to be thread-safe
- No explicit locking implemented

**Note**: For production use in multi-threaded environments, consider thread-safe collections.

## Performance Characteristics

### Lazy Service Loading

- Presence service loaded only when first needed
- Reduces startup overhead for unused functionality

### Efficient Status Processing

- Single service call for multiple user queries
- Batch notification sending to clients
- Duplicate prevention reduces unnecessary network traffic

## Configuration

The PresenceModule requires no explicit configuration and is always enabled when loaded. It depends on:

- **IPresenceService**: Must be available in at least one managed scene
- **Client Communication**: Scene must support generic packet handlers

## Recent Changes

### Mono.Addins Removal

As part of architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension]` attribute decoration
- Module now registered directly in `ModuleFactory.cs`
- **Impact**: Reduced dependencies and improved startup performance

## Related Modules

- **InstantMessageModule**: May use presence information for message routing
- **MuteListModule**: May integrate with presence for blocking functionality
- **PresenceService**: Backend service providing data persistence and grid-wide coordination

## Future Enhancements

### Event System Activation

The declared events could be activated to provide:

- Real-time presence change notifications
- Bulk presence data distribution
- Integration with other modules requiring presence awareness

### Bulk Data Implementation

The `RequestBulkPresenceData()` method could be enhanced to:

- Handle large-scale presence queries efficiently
- Support presence subscription mechanisms
- Provide caching for frequently requested data

## Troubleshooting

### Common Issues

1. **Online Status Not Working**
   - Check if IPresenceService is available in scenes
   - Verify backend presence service configuration
   - Ensure grid-wide presence synchronization is working

2. **Performance Issues**
   - Monitor frequency of online notification requests
   - Check presence service response times
   - Consider implementing caching for frequent queries

3. **Missing Notifications**
   - Verify client packet handler registration
   - Check network connectivity for cross-region presence
   - Ensure presence service data consistency

### Debug Information

Enable debug logging to trace:

- Online notification request processing
- Service availability and response times
- Client notification delivery
- Presence data accuracy

## API Reference

### Public Methods

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `Initialise(IConfigSource)` | Module initialization | Configuration source | void |
| `AddRegion(Scene)` | Add scene management | Scene to add | void |
| `RegionLoaded(Scene)` | Post-load setup | Loaded scene | void |
| `RemoveRegion(Scene)` | Remove scene | Scene to remove | void |
| `PostInitialise()` | Final initialization | None | void |
| `Close()` | Module shutdown | None | void |
| `RequestBulkPresenceData(UUID[])` | Bulk presence request | User UUIDs | void |

### Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "PresenceModule" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |
| `PresenceService` | `IPresenceService` | Lazy-loaded presence service |

### Events

| Event | Delegate Type | Purpose |
|-------|---------------|---------|
| `OnPresenceChange` | `PresenceChange` | Presence status changes |
| `OnBulkPresenceData` | `BulkPresenceData` | Bulk presence data updates |

### Private Methods

| Method | Purpose | Trigger |
|--------|---------|---------|
| `OnNewClient()` | Register client handlers | New client connection |
| `OnRequestOnlineNotification()` | Process presence requests | Client packet received |

## Version Information

- **Last Modified**: Part of Mono.Addins removal initiative
- **Compatibility**: OpenSim 0.9.x and later
- **Status**: Active development
- **Dependencies**: Requires IPresenceService backend



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: