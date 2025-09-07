# MuteListModule Documentation

## Overview

The `MuteListModule` is a shared region module in Akisim that manages user block/ignore functionality, commonly known as "mute lists". It allows users to block communication from specific avatars or objects, preventing them from receiving unwanted messages, voice communications, or other interactions.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/InstantMessage/MuteListModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.InstantMessage`

## Class Definition

```csharp
public class MuteListModule : ISharedRegionModule
```

## Dependencies

- **OpenMetaverse**: UUID handling and data structures
- **OpenSim.Framework**: Core framework utilities
- **OpenSim.Region.Framework.Interfaces**: Region module interfaces  
- **OpenSim.Region.Framework.Scenes**: Scene management
- **OpenSim.Services.Interfaces**: Service interface definitions
- **ThreadedClasses**: Thread-safe collections
- **Nini.Config**: Configuration management
- **log4net**: Logging framework

## Configuration

The module is configured through the `[Messaging]` section in OpenSim configuration files:

```ini
[Messaging]
MuteListModule = MuteListModule
```

If this configuration is not set to "MuteListModule" or the section is missing, the module will remain disabled.

## Key Components

### Core Properties

| Property | Type | Description |
|----------|------|-------------|
| `m_Enabled` | `bool` | Module activation state |
| `m_SceneList` | `RwLockedList<Scene>` | Thread-safe collection of managed scenes |
| `m_service` | `IMuteListService` | Backend service for mute list operations |
| `m_userManagementModule` | `IUserManagement` | User management interface |

### Required Services

The module depends on several services to function properly:

- **IXfer**: File transfer service for mute list data transmission
- **IMuteListService**: Backend storage and retrieval of mute list data
- **IUserManagement**: User identification and grid membership verification

## Module Lifecycle

### 1. Initialization (`Initialise`)

- Reads configuration from `[Messaging]` section
- Enables module only if explicitly configured as "MuteListModule"
- **File**: `MuteListModule.cs:51`

### 2. Region Addition (`AddRegion`)

- Currently a no-op placeholder for future functionality
- **File**: `MuteListModule.cs:63`

### 3. Region Loading (`RegionLoaded`)

- Validates required service dependencies (IXfer, IMuteListService)
- Initializes service references and user management module
- Registers for new client events
- Disables module if critical services are unavailable
- **File**: `MuteListModule.cs:67`

### 4. Region Removal (`RemoveRegion`)

- Removes scenes from management and unregisters event handlers
- Thread-safe removal using locking
- **File**: `MuteListModule.cs:99`

### 5. Post-Initialization (`PostInitialise`)

- Logs successful module activation for debugging
- **File**: `MuteListModule.cs:111`

## Event Handling

### Client Connection (`OnNewClient`)

When a new client connects:

1. Registers three key event handlers:
   - `OnMuteListRequest`: Handle requests for mute list data
   - `OnUpdateMuteListEntry`: Process mute list additions/updates
   - `OnRemoveMuteListEntry`: Process mute list removals

**File**: `MuteListModule.cs:141`

### Mute List Request (`OnMuteListRequest`)

Handles client requests for their mute list data:

1. **Validation**: Checks module state and foreign user status
2. **CRC Handling**: Compares client's cached version with server version
3. **Service Interaction**: Retrieves data from `IMuteListService`
4. **File Transfer**: Uses IXfer to transmit mute list data to client
5. **Response Optimization**: Sends appropriate response based on data state

**File**: `MuteListModule.cs:148`

#### Response Types

- **Empty List**: When user has no muted entries
- **Use Cached**: When client's cache is current (CRC match)
- **File Transfer**: When new data needs to be transmitted

### Mute Entry Update (`OnUpdateMuteListEntry`)

Processes requests to add or update mute list entries:

1. **Authorization**: Prevents foreign users from making changes
2. **Self-Mute Protection**: Prevents users from muting themselves
3. **Admin Protection**: Prevents muting of administrators
4. **Data Creation**: Constructs `MuteData` object with timestamp
5. **Service Update**: Delegates to `IMuteListService` for persistence

**File**: `MuteListModule.cs:199`

#### Mute Types

- **Type 1 (Agent)**: Muting other avatars
- **Other Types**: Objects, groups, and other entities

### Mute Entry Removal (`OnRemoveMuteListEntry`)

Handles requests to remove entries from mute lists:

1. **Authorization**: Validates user permissions
2. **Service Delegation**: Calls `IMuteListService.RemoveMute()`

**File**: `MuteListModule.cs:227`

## Security Features

### Foreign User Protection

The module includes protection against foreign grid users:

```csharp
private bool IsForeign(IClientAPI client)
{
    if(m_userManagementModule == null)
        return false; // Conservative approach when unable to verify
    
    return !m_userManagementModule.IsLocalGridUser(client.AgentId);
}
```

**Purpose**: Prevents users from other grids from modifying local mute lists
**File**: `MuteListModule.cs:133`

### Administrator Protection

Special handling prevents normal users from muting administrators:

- Checks `m_SceneList[0].Permissions.IsAdministrator(muteID)`
- Automatically refreshes client's mute list if admin muting is attempted
- **File**: `MuteListModule.cs:209`

### Self-Mute Prevention

The module prevents users from accidentally muting themselves:

- Compares `agentID == muteID` for agent-type mutes
- **File**: `MuteListModule.cs:207`

## Data Structures

### MuteData Object

```csharp
MuteData mute = new MuteData();
mute.AgentID = agentID;      // UUID of the user creating the mute
mute.MuteID = muteID;        // UUID of the entity being muted
mute.MuteName = muteName;    // Display name of muted entity
mute.MuteType = muteType;    // Type of entity (1=agent, others vary)
mute.MuteFlags = (int)muteFlags; // Bitfield for mute options
mute.Stamp = Util.UnixTimeSinceEpoch(); // Creation timestamp
```

## Error Handling

### Service Dependency Failures

#### Missing IXfer Service
- **Error**: "Xfer not available in region {0}. Module Disabled"
- **Action**: Disables module completely
- **File**: `MuteListModule.cs:75`

#### Missing IMuteListService
- **Error**: "MuteListService not available in region {0}. Module Disabled"  
- **Action**: Disables module completely
- **File**: `MuteListModule.cs:83`

### Request Handling Failures

When services fail during operation:

- **Empty List Response**: Sent when data retrieval fails
- **Cached Response**: Sent when CRC comparison fails
- **Graceful Degradation**: Module continues operating for other users

## Threading Considerations

- Uses `RwLockedList<Scene>` for thread-safe scene management
- Implements proper locking in `RegionLoaded()` and `RemoveRegion()`
- Event handlers may be called concurrently from multiple threads
- Service calls are assumed to be thread-safe

## Integration Points

### IMuteListService Integration

The module acts as a client-facing interface to the backend mute list service:

- **MuteListRequest()**: Retrieves mute list data with CRC validation
- **UpdateMute()**: Persists new or updated mute entries
- **RemoveMute()**: Deletes mute entries

### IXfer Integration

File transfer service handles large mute list transmissions:

- **AddNewFile()**: Stages mute list data for transfer
- **Client Communication**: Uses filename-based transfer protocol

### Permission System Integration

Leverages OpenSim's permission system:

- **Administrator Check**: `scene.Permissions.IsAdministrator()`
- **Grid Membership**: `IUserManagement.IsLocalGridUser()`

## Configuration Examples

### Basic Configuration
```ini
[Messaging]
MuteListModule = MuteListModule
```

### Disabled Configuration
```ini
[Messaging]
MuteListModule = None
```

### No Configuration
```ini
# Module will be disabled if [Messaging] section is missing
# or MuteListModule key is not present
```

## Recent Changes

### Mono.Addins Removal

As part of architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension]` attribute decoration  
- Module now registered directly in `ModuleFactory.cs`
- **Impact**: Reduced dependencies and improved startup performance

## Related Modules

- **InstantMessageModule**: Works with mute lists to filter messages
- **PresenceModule**: May integrate with mute status for presence filtering
- **MuteListService**: Backend service providing data persistence

## Troubleshooting

### Common Issues

1. **Module Not Loading**
   - Check `[Messaging]` configuration section
   - Verify `MuteListModule = MuteListModule` setting

2. **Mute Lists Not Working**
   - Check for "Xfer not available" errors
   - Verify "MuteListService not available" errors
   - Ensure backend services are properly configured

3. **Foreign User Issues**
   - Verify `IUserManagement` module is loaded
   - Check grid configuration for proper user identification

### Debug Information

Enable debug logging to trace:
- Module initialization and service discovery
- Client event registration
- Mute list request/response cycles
- Service interaction success/failure

## Performance Considerations

- **CRC Optimization**: Reduces unnecessary data transfers
- **Thread-Safe Operations**: Minimizes locking overhead
- **Service Caching**: Reuses service references across regions
- **Lazy Loading**: Services requested only when needed

## API Reference

### Public Methods

| Method | Purpose | Parameters |
|--------|---------|------------|
| `Initialise(IConfigSource)` | Module initialization | Configuration source |
| `AddRegion(Scene)` | Add region to management | Scene to add |
| `RegionLoaded(Scene)` | Complete region setup | Loaded scene |
| `RemoveRegion(Scene)` | Remove region | Scene to remove |
| `PostInitialise()` | Post-initialization logging | None |
| `Close()` | Module shutdown | None |

### Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "MuteListModule" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |

### Private Event Handlers

| Method | Purpose | Trigger |
|--------|---------|---------|
| `OnNewClient()` | Register client events | New client connection |
| `OnMuteListRequest()` | Handle mute list requests | Client requests mute data |
| `OnUpdateMuteListEntry()` | Process mute additions | Client adds mute entry |
| `OnRemoveMuteListEntry()` | Process mute removals | Client removes mute entry |
| `IsForeign()` | Check user grid membership | User validation |

## Version Information

- **Last Modified**: Part of Mono.Addins removal initiative
- **Compatibility**: OpenSim 0.9.x and later
- **Status**: Active development
- **Dependencies**: Requires properly configured mute list backend service



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: