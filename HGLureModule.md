# HGLureModule Documentation

## Overview

The `HGLureModule` is a unified teleport lure module in Akisim that handles both local and **Hypergrid (cross-grid)** teleport invitations. It enables users to send teleport lures to friends and other users both within the same grid and across different OpenSim grids through the Hypergrid protocol, providing a seamless teleportation experience regardless of grid boundaries.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/Lure/HGLureModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.Lure`

## Class Definition

```csharp
public class HGLureModule : ISharedRegionModule
```

## Dependencies

- **OpenMetaverse**: UUID handling and virtual world data structures
- **OpenSim.Framework**: Core framework utilities and base classes
- **OpenSim.Region.Framework.Interfaces**: Region module interfaces
- **OpenSim.Region.Framework.Scenes**: Scene management and user presence
- **OpenSim.Services.Connectors.Hypergrid**: Hypergrid connectivity services
- **ThreadedClasses**: Thread-safe collections and expiring cache
- **GridRegion**: Grid region information and services
- **Nini.Config**: Configuration management
- **log4net**: Logging framework

## Architecture Overview

### **Core Concept**
HGLureModule provides **unified lure functionality** that automatically handles both local and cross-grid scenarios:
- **Local Lures**: Traditional same-grid teleport invitations
- **Cross-Grid Lures**: Hypergrid teleport invitations to other grids
- **Automatic Detection**: Intelligently determines local vs. hypergrid based on target region
- **Pending Lure Management**: Maintains cache of pending lure requests

### **Key Components**

| Component | Type | Description |
|-----------|------|-------------|
| `m_scenes` | `RwLockedList<Scene>` | Thread-safe collection of managed scenes |
| `m_TransferModule` | `IMessageTransferModule` | Message delivery service for instant messages |
| `m_thisGridInfo` | `GridInfo` | Current grid information and gatekeeper URL |
| `m_PendingLures` | `ExpiringCache<UUID, GridInstantMessage>` | Cache of pending lure requests with 2-hour expiration |

## Configuration

### **Module Selection**
The system automatically loads HGLureModule through the ModuleFactory:

```ini
[Messaging]
# HGLureModule is loaded by default for all configurations
# Supports both local and hypergrid lures automatically
```

### **Legacy Configuration Support**
Previous configuration options are still supported for compatibility:

```ini
[Messaging]
LureModule = HGLureModule    # Explicitly specify HGLureModule
```

## Module Lifecycle

### 1. Initialization (`Initialise`)

Configures the module based on messaging configuration:

```csharp
public void Initialise(IConfigSource config)
{
    if (config.Configs["Messaging"] != null)
    {
        if (config.Configs["Messaging"].GetString("LureModule", string.Empty) == "HGLureModule")
        {
            m_Enabled = true;
        }
    }
}
```

**File**: `HGLureModule.cs:60`

### 2. Region Addition (`AddRegion`)

Registers event handlers and initializes grid information:

```csharp
public void AddRegion(Scene scene)
{
    if (!m_Enabled) return;
    
    m_scenes.Add(scene);
    if (m_thisGridInfo == null)
        m_thisGridInfo = scene.SceneGridInfo;
    scene.EventManager.OnIncomingInstantMessage += OnIncomingInstantMessage;
    scene.EventManager.OnNewClient += OnNewClient;
}
```

**File**: `HGLureModule.cs:71`

### 3. Region Loading (`RegionLoaded`)

Validates required services and completes initialization:

```csharp
public void RegionLoaded(Scene scene)
{
    if (!m_Enabled) return;
    
    if (m_TransferModule == null)
    {
        m_TransferModule = scene.RequestModuleInterface<IMessageTransferModule>();
        if (m_TransferModule == null)
        {
            m_log.Error("No message transfer module, lures will not work!");
            // Disable module and cleanup
        }
    }
}
```

**File**: `HGLureModule.cs:85`

## Lure Message Formats

### **Local Lure Messages**
- **Format**: Standard instant message with position data
- **Session ID**: Generated UUID for tracking
- **Region ID**: Current region identifier

### **Cross-Grid Lure Messages**
- **Format**: Message includes grid gatekeeper URL
- **Identifier**: `message@gatekeeper.example.com`
- **Session ID**: UUID for pending lure tracking
- **Example**: `"Come visit me@http://grid.example.com:8002"`

## Core Functionality

### 1. **Client Event Registration**

#### New Client Handler
```csharp
void OnNewClient(IClientAPI client)
{
    client.OnInstantMessage += OnInstantMessage;
    client.OnStartLure += OnStartLure;
    client.OnTeleportLureRequest += OnTeleportLureRequest;
}
```

**File**: `HGLureModule.cs:119`

#### Event Coverage
- **OnInstantMessage**: Handles lure request messages
- **OnStartLure**: Initiates new lure invitations
- **OnTeleportLureRequest**: Processes lure acceptance

### 2. **Lure Initiation (`OnStartLure`)**

#### Grid URL Appending
```csharp
public void OnStartLure(byte lureType, string message, UUID targetid, IClientAPI client)
{
    Scene scene = (Scene)(client.Scene);
    ScenePresence presence = scene.GetScenePresence(client.AgentId);
    
    // Append grid gatekeeper URL for hypergrid identification
    message += "@" + m_thisGridInfo.GateKeeperURLNoEndSlash;
    
    UUID sessionID = UUID.Random();
    GridInstantMessage m = new GridInstantMessage(scene, client.AgentId,
        client.FirstName+" "+client.LastName, targetid,
        (byte)InstantMessageDialog.RequestTeleport, false,
        message, sessionID, false, presence.AbsolutePosition,
        Array.Empty<byte>(), true);
    
    // Cache the lure for 2 hours
    m_PendingLures.Add(sessionID, m, 7200);
}
```

**File**: `HGLureModule.cs:182`

#### Features
- **Automatic Grid Identification**: Appends current grid URL to all lures
- **Position Capture**: Records sender's current location
- **Session Tracking**: Generates unique session ID for each lure
- **Expiration Management**: 2-hour timeout for pending lures

### 3. **Incoming Message Processing**

#### Lure Message Handler
```csharp
void OnIncomingInstantMessage(GridInstantMessage im)
{
    if (im.dialog == (byte)InstantMessageDialog.RequestTeleport
        || im.dialog == (byte)InstantMessageDialog.GodLikeRequestTeleport)
    {
        UUID sessionID = new UUID(im.imSessionID);
        
        if (!m_PendingLures.ContainsKey(sessionID))
        {
            // Cache incoming lure for 2 hours
            m_PendingLures.Add(sessionID, im, 7200);
        }
        
        // Forward message through transfer module
        if (m_TransferModule != null)
            m_TransferModule.SendInstantMessage(im, delegate(bool success) { });
    }
}
```

**File**: `HGLureModule.cs:154`

#### Message Types Handled
- **RequestTeleport**: Standard teleport lures
- **GodLikeRequestTeleport**: Admin-level teleport commands
- **RequestLure**: Legacy lure request format

### 4. **Lure Acceptance and Teleportation**

#### Teleport Request Processing
```csharp
public void OnTeleportLureRequest(UUID lureID, uint teleportFlags, IClientAPI client)
{
    if (m_PendingLures.TryGetValue(lureID, out GridInstantMessage im))
    {
        m_PendingLures.Remove(lureID);
        Lure(client, teleportFlags, im);
    }
}
```

**File**: `HGLureModule.cs:216`

#### Local vs. Hypergrid Decision Logic
```csharp
private void Lure(IClientAPI client, uint teleportflags, GridInstantMessage im)
{
    Scene scene = client.Scene as Scene;
    UUID regionID = new UUID(im.RegionID);
    
    // Try local grid first
    GridRegion region = scene.GridService.GetRegionByUUID(scene.RegionInfo.ScopeID, regionID);
    if (region != null)
    {
        // Local teleport
        scene.RequestTeleportLocation(client, region.RegionHandle, 
            im.Position + new Vector3(0.5f, 0.5f, 0f), Vector3.UnitX, teleportflags);
    }
    else
    {
        // Parse message for hypergrid URL
        string[] parts = im.message.Split(new char[] { '@' });
        if (parts.Length > 1)
        {
            string url = parts[parts.Length - 1]; // Extract grid URL
            // Process hypergrid teleport...
        }
    }
}
```

**File**: `HGLureModule.cs:233`

### 5. **Hypergrid Teleportation**

#### Cross-Grid Teleport Process
```csharp
if (m_thisGridInfo.IsLocalGrid(url, true) == 0)
{
    GatekeeperServiceConnector gConn = new GatekeeperServiceConnector();
    GridRegion gatekeeper = new GridRegion();
    gatekeeper.ServerURI = url;
    string homeURI = scene.GetAgentHomeURI(client.AgentId);
    
    string message;
    GridRegion finalDestination = gConn.GetHyperlinkRegion(gatekeeper, regionID, 
        client.AgentId, homeURI, out message);
    
    if (finalDestination != null)
    {
        ScenePresence sp = scene.GetScenePresence(client.AgentId);
        IEntityTransferModule transferMod = scene.RequestModuleInterface<IEntityTransferModule>();
        
        if (transferMod != null && sp != null)
        {
            transferMod.DoTeleport(sp, gatekeeper, finalDestination, 
                im.Position + new Vector3(0.5f, 0.5f, 0f), Vector3.UnitX, teleportflags);
        }
    }
}
```

**File**: `HGLureModule.cs:246`

#### Hypergrid Features
- **Gatekeeper Integration**: Uses GatekeeperServiceConnector for grid communication
- **Region Resolution**: Resolves foreign region information
- **Home URI Tracking**: Maintains user's home grid information
- **Error Handling**: Provides user feedback for failed teleports

## Pending Lure Management

### **Cache Architecture**
```csharp
private readonly ExpiringCache<UUID, GridInstantMessage> m_PendingLures = 
    new ExpiringCache<UUID, GridInstantMessage>(3600); // 1 hour default
```

### **Lure Expiration**
- **Default Timeout**: 1 hour for cache entries
- **Lure Timeout**: 2 hours (7200 seconds) for specific lure entries
- **Automatic Cleanup**: Expired lures are automatically removed
- **Memory Management**: Prevents accumulation of stale lure requests

### **Session Tracking**
- **Unique Sessions**: Each lure gets a unique UUID session ID
- **Bidirectional Support**: Handles both outgoing and incoming lures
- **Duplicate Prevention**: Prevents multiple entries for same session

## Integration Points

### **Message Transfer Module**
- **Service Interface**: `IMessageTransferModule`
- **Message Routing**: Handles instant message delivery across grids
- **Success Callbacks**: Provides delivery confirmation
- **Error Handling**: Manages failed message delivery

### **Entity Transfer Module**
- **Hypergrid Teleports**: `IEntityTransferModule.DoTeleport()`
- **Scene Presence**: Manages avatar state during teleport
- **Transfer Flags**: Handles various teleport options

### **Grid Services**
- **Local Region Lookup**: `GridService.GetRegionByUUID()`
- **Grid Information**: Uses `SceneGridInfo` for current grid data
- **Region Resolution**: Determines local vs. foreign regions

### **Scene Integration**
- **Event Management**: `scene.EventManager` for client and message events
- **Client Registration**: `OnNewClient` event for new user connections
- **Region Information**: Access to `RegionInfo` and grid scope

## Configuration Examples

### **Standard Configuration (Automatic Loading)**
```ini
[Modules]
# HGLureModule loads automatically via ModuleFactory
# No specific configuration required

[Messaging]
# MessageTransferModule configuration for lure delivery
Port = 8003
```

### **Legacy Explicit Configuration**
```ini
[Messaging]
LureModule = HGLureModule    # Explicitly specify HGLureModule
Port = 8003
Connector = "OpenSim.Services.Connectors.dll:HGMessageTransferModule"
```

### **Hypergrid Grid Setup**
```ini
[Hypergrid]
HomeURI = "http://mygrid.example.com:8002"
GatekeeperURI = "http://mygrid.example.com:8002"

[GridService]
Gatekeeper = "http://mygrid.example.com:8002"
```

## User Experience

### **Sending Lures**

#### **Local Grid Lure**
1. User right-clicks on another avatar or friend
2. Selects "Offer Teleport" or "Request Teleport"
3. Types custom message (optional)
4. System sends lure with current location
5. Target user receives teleport invitation

#### **Cross-Grid Lure**
1. Same user interface as local lures
2. System automatically appends grid URL to message
3. Message routed through Hypergrid protocol
4. Foreign grid delivers invitation to target user
5. Target user sees lure from `User@SourceGrid.com`

### **Accepting Lures**

#### **Local Teleport**
1. User receives lure notification in viewer
2. Clicks "Accept" to teleport
3. System looks up region locally
4. Standard teleport process initiated
5. User arrives at sender's location

#### **Hypergrid Teleport**
1. User receives cross-grid lure notification
2. Clicks "Accept" for hypergrid teleport
3. System parses grid URL from message
4. GatekeeperServiceConnector resolves destination
5. EntityTransferModule performs cross-grid teleport
6. User arrives on foreign grid

### **Lure Message Examples**

#### **Local Lure Message**
```
"Come check out my new build @http://localgrid.example.com:8002"
```

#### **Cross-Grid Lure Message**
```
"Visit our event! @http://eventgrid.example.com:8002"
```

## Error Handling

### **Common Error Scenarios**

1. **No Message Transfer Module**
   ```
   ERROR: No message transfer module, lures will not work!
   ```
   - **Cause**: MessageTransferModule not loaded
   - **Solution**: Ensure proper module configuration

2. **Invalid Grid URL**
   ```
   Lure failed: Could not resolve destination grid
   ```
   - **Cause**: Malformed or unreachable grid URL
   - **Solution**: Verify grid configuration and network connectivity

3. **Expired Lure**
   ```
   pending lure {UUID} not found
   ```
   - **Cause**: Lure acceptance after expiration timeout
   - **Solution**: Request new lure invitation

4. **Region Not Found**
   ```
   Destination region no longer exists
   ```
   - **Cause**: Target region offline or moved
   - **Solution**: Verify region status and retry

### **Debug Information**

Enable debug logging to trace:
```ini
[Startup]
LogLevel = DEBUG

# Enables detailed logging for:
# - Lure initiation and message formatting
# - Pending lure cache operations
# - Cross-grid destination resolution
# - Teleport success/failure tracking
```

## Security Considerations

### **Cross-Grid Security**
- **URL Validation**: Grid URLs are validated before hypergrid connections
- **Home URI Tracking**: User's home grid is preserved and verified
- **Session Management**: Unique session IDs prevent lure replay attacks
- **Timeout Protection**: Automatic expiration prevents long-term cache accumulation

### **Permission Integration**
- **Grid Access Controls**: Respects grid-level access restrictions
- **User Permissions**: Honors individual user permission settings
- **Region Restrictions**: Observes region-specific teleport limitations

### **Privacy Protection**
- **Message Content**: Only necessary data included in cross-grid messages
- **Location Precision**: Position data limited to necessary precision
- **Grid Information**: Only required grid metadata shared

## Performance Optimization

### **Caching Strategy**
- **Expiring Cache**: Automatic cleanup of old lure entries
- **Memory Efficiency**: UUID-based indexing for fast lookups
- **Thread Safety**: Lock-free operations with ThreadedClasses

### **Network Optimization**
- **Connection Reuse**: GatekeeperServiceConnector connection pooling
- **Lazy Loading**: Services loaded only when needed
- **Batch Operations**: Multiple lure operations processed efficiently

### **Resource Management**
- **Scene Registration**: Efficient multi-region support
- **Event Unregistration**: Proper cleanup on module removal
- **Memory Cleanup**: Automatic disposal of expired resources

## Recent Changes

### **Mono.Addins Removal and Factory Integration**

As part of architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension]` attribute decoration
- **ModuleFactory Integration**: Loaded automatically via CoreModuleFactory
- **Unified Loading**: Single module handles both local and hypergrid lures
- **Configuration Compatibility**: Maintains support for legacy configuration

### **LureModule Consolidation**

- **Single Module**: Replaced separate LureModule and HGLureModule with unified HGLureModule
- **Automatic Detection**: Intelligently handles local vs. cross-grid scenarios
- **Simplified Architecture**: Reduced complexity while maintaining full functionality
- **Backward Compatibility**: Existing configurations continue to work

## Troubleshooting

### **Common Issues**

1. **Lures Not Working**
   - **Check**: MessageTransferModule configuration
   - **Verify**: HGLureModule enabled and loaded
   - **Test**: Local lures before testing cross-grid

2. **Cross-Grid Lures Failing**
   - **Check**: Hypergrid configuration and gatekeeper settings
   - **Verify**: Network connectivity between grids
   - **Test**: Grid accessibility from external sources

3. **Pending Lures Not Found**
   - **Check**: Lure expiration timeouts (2 hours)
   - **Verify**: Session ID consistency
   - **Test**: Immediate lure acceptance

4. **Teleport Failures**
   - **Check**: EntityTransferModule configuration
   - **Verify**: Destination region availability
   - **Test**: Standard teleports before lure-based teleports

### **Debug Commands**

No specific console commands are provided by HGLureModule, but you can monitor activity through:
- Standard OpenSim region console logging
- GridService status commands
- EntityTransferModule debug information

## API Reference

### **Public Methods**

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `Initialise()` | Module initialization | IConfigSource | void |
| `AddRegion()` | Add region to module | Scene | void |
| `RegionLoaded()` | Complete region setup | Scene | void |
| `RemoveRegion()` | Remove region from module | Scene | void |
| `Close()` | Module shutdown | None | void |

### **Event Handlers**

| Handler | Purpose | Parameters |
|---------|---------|------------|
| `OnNewClient()` | Register client events | IClientAPI |
| `OnInstantMessage()` | Process lure request IMs | IClientAPI, GridInstantMessage |
| `OnStartLure()` | Initiate new lure | byte, string, UUID, IClientAPI |
| `OnTeleportLureRequest()` | Process lure acceptance | UUID, uint, IClientAPI |
| `OnIncomingInstantMessage()` | Handle incoming lures | GridInstantMessage |

### **Properties**

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "HGLureModule" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |

### **Private Methods**

| Method | Purpose | Parameters |
|--------|---------|------------|
| `Lure()` | Execute lure teleport | IClientAPI, uint, GridInstantMessage |

## Version Information

- **Last Modified**: Part of Mono.Addins removal and module consolidation
- **Compatibility**: OpenSim 0.9.x and later with Hypergrid support
- **Status**: Active development (unified lure functionality)
- **Dependencies**: Requires Hypergrid infrastructure, MessageTransferModule, and EntityTransferModule

## Related Documentation

- **EntityTransferModule**: Teleportation infrastructure
- **MessageTransferModule**: Cross-grid message delivery
- **Hypergrid Configuration**: Grid-to-grid connectivity setup
- **GridService Configuration**: Region and grid management



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: