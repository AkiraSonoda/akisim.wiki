# FriendsModule Documentation

## Overview

The `FriendsModule` is a core shared region module in Akisim that manages friendship relationships between avatars within a single grid. It handles friend requests, permissions, online status tracking, and friend-related communications. This module serves as the base implementation for friends functionality and is extended by `HGFriendsModule` for hypergrid support.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/Friends/FriendsModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.Friends`

## Class Definition

```csharp
public class FriendsModule : ISharedRegionModule, IFriendsModule
```

## Dependencies

- **OpenMetaverse**: UUID handling and virtual world data structures
- **OpenSim.Framework**: Core framework utilities and base classes
- **OpenSim.Framework.Servers.HttpServer**: HTTP server infrastructure
- **OpenSim.Region.Framework.Interfaces**: Region module interfaces
- **OpenSim.Region.Framework.Scenes**: Scene management
- **OpenSim.Services.Interfaces**: Service interface definitions
- **OpenSim.Services.Connectors.Friends**: Friends service connectors
- **OpenSim.Server.Base**: Server utilities
- **ThreadedClasses**: Thread-safe collections
- **Nini.Config**: Configuration management
- **log4net**: Logging framework

## Configuration

### Module Selection

The system chooses between FriendsModule and HGFriendsModule based on configuration in `[Modules]` section:

```ini
[Modules]
FriendsModule = FriendsModule     # Use local-only friends (default)
# OR
FriendsModule = HGFriendsModule   # Use hypergrid-enabled friends
```

### Friends Service Configuration

```ini
[Friends]
Port = 8003                       # HTTP port for friends service
Connector = "OpenSim.Services.Connectors.dll:FriendsServicesConnector"
```

## Key Components

### Core Properties

| Property | Type | Description |
|----------|------|-------------|
| `m_Enabled` | `bool` | Module activation state |
| `m_Scenes` | `RwLockedList<Scene>` | Thread-safe collection of managed scenes |
| `m_Friends` | `Dictionary<UUID, UserFriendData>` | Cached friends data for users |
| `m_OnlineFriendsCache` | `Dictionary<UUID, HashSet<UUID>>` | Online friends cache |
| `m_NeedsToNotifyStatus` | `HashSet<UUID>` | Users requiring status notification |
| `m_NeedsListOfOnlineFriends` | `HashSet<UUID>` | Users requiring online friends list |

### Service Dependencies

| Service | Type | Purpose |
|---------|------|---------|
| `FriendsService` | `IFriendsService` | Backend friends data storage |
| `PresenceService` | `IPresenceService` | User presence information |
| `GridService` | `IGridService` | Grid topology and regions |
| `UserAccountService` | `IUserAccountService` | User account information |

### Internal Data Structures

#### UserFriendData Class
```csharp
protected class UserFriendData
{
    public UUID PrincipalID;          // User's UUID
    public FriendInfo[] Friends;      // Array of friend information
    public int Refcount;              // Reference counter for cache management
    
    public bool IsFriend(string friend) // Check if specific user is a friend
}
```

**File**: `FriendsModule.cs:56`

## Module Lifecycle

### 1. Initialization (`Initialise`)

- Reads `[Modules]` configuration to determine if enabled
- Calls `InitModule()` for service setup if enabled
- **File**: `FriendsModule.cs:155`

### 2. Service Initialization (`InitModule`)

- Loads friends service connector from configuration
- Sets up HTTP request handlers for friends operations
- Creates `FriendsSimConnector` for inter-region communication
- **File**: `FriendsModule.cs:171`

### 3. Region Addition (`AddRegion`)

- Adds scenes to management collection
- Registers as `IFriendsModule` interface provider
- Sets up event handlers for client and avatar events
- **File**: `FriendsModule.cs:205`

### 4. Region Loading (`RegionLoaded`)

- Currently a no-op placeholder for derived classes
- **File**: `FriendsModule.cs:221`

### 5. Region Removal (`RemoveRegion`)

- Removes scenes from management collection
- **File**: `FriendsModule.cs:223`

## Core Functionality

### Friends Management

#### Permission System

The module implements a comprehensive permission system for friends:

```csharp
public virtual int GetRightsGrantedByFriend(UUID principalID, UUID friendID)
{
    FriendInfo[] friends = GetFriendsFromCache(principalID);
    if (friends.Length > 0)
    {
        FriendInfo finfo = GetFriend(friends, friendID);
        if (finfo is not null && finfo.TheirFlags != -1)
            return finfo.TheirFlags;
    }
    return 0;
}
```

**File**: `FriendsModule.cs:243`

#### Friendship Verification

```csharp
public bool IsFriend(UUID principalID, UUID friendID)
{
    FriendInfo[] friends = GetFriendsFromCache(principalID);
    if (friends.Length > 0)
    {
        FriendInfo finfo = GetFriend(friends, friendID);
        return (finfo is not null && finfo.TheirFlags != -1);
    }
    return false;
}
```

**File**: `FriendsModule.cs:259`

### Online Status Management

#### Friend Online Status Checking

```csharp
public bool IsFriendOnline(UUID userID, UUID friendID)
{
    if(m_OnlineFriendsCache.TryGetValue(userID, out HashSet<UUID> friends))
        return friends.Contains(friendID);
    return false;
}
```

**File**: `FriendsModule.cs:272`

#### Online Friends Caching

```csharp
public void CacheFriendsOnline(UUID userID, List<UUID> friendsOnline, bool online)
{
    if (!m_OnlineFriendsCache.TryGetValue(userID, out HashSet<UUID> friends))
    {
        friends = new HashSet<UUID>();
        m_OnlineFriendsCache[userID] = friends;
    }
    // Add or remove friends based on online status
}
```

**File**: `FriendsModule.cs:281`

## Event Handling

### Client Connection (`OnNewClient`)

When a new client connects:

1. **Message Handler Registration**: Sets up instant message handler
2. **NPC Filtering**: Skips NPC clients from friends processing
3. **Friendship Requests**: Handles incoming friend requests

**File**: `FriendsModule.cs:350`

### Root Agent Setup (`OnMakeRootAgent`)

When an avatar becomes a root agent in a region:

1. **Cache Refresh**: Updates friends cache for the user
2. **Cross-Region Handling**: Manages friends data during region transfers
3. **Status Notifications**: Triggers online status updates

**File**: `FriendsModule.cs:331`

### Client Login (`OnClientLogin`)

Handles post-login friends initialization:

1. **Friends List Delivery**: Sends friends list to client
2. **Online Status**: Notifies about online friends
3. **Status Broadcasting**: Announces user's online status to friends

## Caching System

### Friends Data Cache

The module implements sophisticated caching for performance:

```csharp
/// <summary>
/// Cache friends lists for users.
/// This is a complex and error-prone thing to do. At the moment, we assume that the efficiency gained in
/// permissions checks outweighs the disadvantages of that complexity.
/// </summary>
protected Dictionary<UUID, UserFriendData> m_Friends = new();
```

**File**: `FriendsModule.cs:82`

### Cache Management

- **Reference Counting**: Uses refcount to manage cache lifetime
- **Lazy Loading**: Loads friends data on-demand
- **Cache Invalidation**: Refreshes data when friendships change
- **Thread Safety**: Uses appropriate locking mechanisms

### Online Status Cache

```csharp
protected Dictionary<UUID, HashSet<UUID>> m_OnlineFriendsCache = new();
```

**File**: `FriendsModule.cs:91`

## Service Integration

### Lazy Service Loading

Services are loaded on-demand using lazy initialization patterns:

```csharp
protected IPresenceService PresenceService
{
    get
    {
        if (m_PresenceService is null)
        {
            if (m_Scenes.Count > 0)
                m_PresenceService = m_Scenes[0].RequestModuleInterface<IPresenceService>();
        }
        return m_PresenceService;
    }
}
```

**File**: `FriendsModule.cs:105`

### HTTP Request Handling

The module sets up HTTP endpoints for friends operations:

```csharp
// Instantiate the request handler
IHttpServer server = MainServer.GetHttpServer((uint)mPort);
server?.AddSimpleStreamHandler(new FriendsSimpleRequestHandler(this));
```

**File**: `FriendsModule.cs:185`

## Friend Request Processing

### Instant Message Integration

The module processes friend requests through the instant message system:

1. **Request Detection**: Identifies friend request messages
2. **Authorization**: Validates request permissions
3. **Notification**: Sends confirmation to both parties
4. **Database Update**: Persists friendship data

### Rights Management

Friends can grant various permissions to each other:

- **Online Status**: Can see when friend is online
- **Map Location**: Can see friend's location on map
- **Modify Objects**: Can interact with friend's objects

## Error Handling

### Service Dependencies

```csharp
if (m_FriendsService is null)
{
    m_log.Error("No Connector defined in section Friends, or failed to load, cannot continue");
    throw new Exception("Connector load error");
}
```

**File**: `FriendsModule.cs:190`

### Cache Validation

- **Null Checks**: Validates cache entries before use
- **Service Availability**: Handles missing service gracefully
- **Data Consistency**: Ensures cache and service data alignment

## Performance Considerations

### Caching Strategy

- **Memory vs Database**: Balances memory usage with database queries
- **Reference Counting**: Manages cache memory efficiently
- **Batch Operations**: Groups multiple friend operations

### Thread Safety

- **RwLockedList**: Uses read-write locked collections for scenes
- **Cache Locking**: Protects friend data cache with appropriate locks
- **Event Handler Safety**: Ensures thread-safe event processing

## Integration Points

### Scene Event Manager

The module integrates with multiple scene events:

- **OnNewClient**: Client connection handling
- **OnClientClosed**: Cleanup on disconnect
- **OnMakeRootAgent**: Root agent establishment
- **OnClientLogin**: Post-login processing

### Other Modules

- **InstantMessageModule**: Friend request messaging
- **PresenceModule**: Online status coordination
- **PermissionsModule**: Friend-based permission checks

## Configuration Examples

### Basic Local Grid Setup
```ini
[Modules]
FriendsModule = FriendsModule

[Friends]
Port = 8003
Connector = "OpenSim.Services.Connectors.dll:FriendsServicesConnector"
```

### Hypergrid-Enabled Setup
```ini
[Modules]
FriendsModule = HGFriendsModule

[Friends]
Port = 8003
Connector = "OpenSim.Services.Connectors.dll:FriendsServicesConnector"

[HGFriendsModule]
LevelHGFriends = 0
```

## Recent Changes

### Mono.Addins Removal

As part of architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension]` attribute decoration
- Module now registered directly in `ModuleFactory.cs`
- **Impact**: Reduced dependencies and improved startup performance

## Troubleshooting

### Common Issues

1. **Friends Not Loading**
   - Check `[Friends]` configuration section
   - Verify friends service connector is available
   - Ensure database connectivity

2. **Online Status Issues**
   - Verify presence service is running
   - Check cross-region communication
   - Monitor cache consistency

3. **Permission Problems**
   - Validate friend permissions in database
   - Check rights calculation logic
   - Ensure proper event handler registration

### Debug Information

Enable debug logging to trace:
- Friends cache operations
- Service interaction success/failure
- Event handler execution
- Permission calculations

## Extensibility

### Virtual Methods

The class provides virtual methods for extension:

- `InitModule()`: Service initialization customization
- `AddRegion()`: Region setup extensions
- `Name`: Module identification override

### Inheritance Pattern

**HGFriendsModule** extends this base class:

```csharp
public class HGFriendsModule : FriendsModule, ISharedRegionModule, IFriendsModule, IFriendsSimConnector
```

## API Reference

### Public Methods

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `GetRightsGrantedByFriend()` | Get friend permissions | principalID, friendID | int (rights flags) |
| `IsFriend()` | Check friendship status | principalID, friendID | bool |
| `IsFriendOnline()` | Check online status | userID, friendID | bool |
| `CacheFriendsOnline()` | Update online cache | userID, friendsOnline, online | void |

### Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "FriendsModule" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |
| `FriendsService` | `IFriendsService` | Lazy-loaded friends service |
| `Scene` | `IScene` | Primary scene reference |

### Service Properties

| Property | Type | Purpose |
|----------|------|---------|
| `PresenceService` | `IPresenceService` | User presence tracking |
| `GridService` | `IGridService` | Grid topology access |
| `UserAccountService` | `IUserAccountService` | User account information |

## Version Information

- **Last Modified**: Part of Mono.Addins removal initiative
- **Compatibility**: OpenSim 0.9.x and later
- **Status**: Active development (base class for HGFriendsModule)
- **Dependencies**: Requires IFriendsService backend and HTTP server support



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: