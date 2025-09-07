# GesturesModule Documentation

## Overview

The `GesturesModule` is a core avatar functionality module in Akisim that manages user gestures and animations. It handles the activation and deactivation of gestures stored in user inventories, allowing avatars to trigger animations, sounds, and chat messages through gesture commands. The module provides the essential infrastructure for avatar expression and interaction within virtual worlds.

## File Location

- **Source**: `src/OpenSim.Region.CoreModules/Avatar/Gestures/GesturesModule.cs`
- **Namespace**: `OpenSim.Region.CoreModules.Avatar.Gestures`

## Class Definition

```csharp
public class GesturesModule : INonSharedRegionModule
```

## Dependencies

- **OpenMetaverse**: UUID handling and virtual world data structures
- **OpenSim.Framework**: Core framework utilities and base classes
- **OpenSim.Region.Framework.Interfaces**: Region module interfaces
- **OpenSim.Region.Framework.Scenes**: Scene management and client handling
- **OpenSim.Services.Interfaces**: Service interface definitions for inventory access
- **Nini.Config**: Configuration management
- **log4net**: Logging framework
- **System.Reflection**: Runtime type information

## Architecture Overview

### **Core Concept**
GesturesModule provides **gesture state management** for avatar expressions:
- **Inventory Integration**: Manages gesture items in user inventories
- **Client Events**: Responds to viewer gesture activation/deactivation requests
- **State Persistence**: Updates gesture flags in inventory for persistence across sessions
- **Per-Region Instance**: Each region has its own GesturesModule instance

### **Module Type**
- **INonSharedRegionModule**: Individual instance per region for localized gesture management
- **Event-Driven**: Responds to client events for gesture state changes
- **Stateless Operations**: No internal state storage, relies on inventory service

## Module Lifecycle

### 1. Initialization (`Initialise`)

Module initialization - currently a no-op:

```csharp
public void Initialise(IConfigSource source)
{
    // No configuration required for basic gesture functionality
}
```

**File**: `GesturesModule.cs:50`

### 2. Region Addition (`AddRegion`)

Registers with scene and sets up event handlers:

```csharp
public void AddRegion(Scene scene)
{
    m_scene = scene;
    m_scene.EventManager.OnNewClient += OnNewClient;
}
```

**File**: `GesturesModule.cs:54`

#### Key Setup Actions
- **Scene Registration**: Links module to specific scene instance
- **Event Registration**: Subscribes to new client connections
- **Service Access**: Prepares for inventory service interactions

### 3. Region Loading (`RegionLoaded`)

Post-initialization setup - currently a no-op:

```csharp
public void RegionLoaded(Scene scene)
{
    // No additional setup required after region loading
}
```

**File**: `GesturesModule.cs:61`

### 4. Region Removal (`RemoveRegion`)

Clean shutdown and event unregistration:

```csharp
public void RemoveRegion(Scene scene)
{
    m_scene.EventManager.OnNewClient -= OnNewClient;
    m_scene = null;
}
```

**File**: `GesturesModule.cs:65`

#### Cleanup Actions
- **Event Unregistration**: Removes OnNewClient event handler
- **Resource Cleanup**: Clears scene reference
- **Memory Management**: Prevents memory leaks on module removal

## Client Event Handling

### **New Client Registration**

#### Client Event Setup
```csharp
private void OnNewClient(IClientAPI client)
{
    client.OnActivateGesture += ActivateGesture;
    client.OnDeactivateGesture += DeactivateGesture;
}
```

**File**: `GesturesModule.cs:79`

#### Event Registration
- **OnActivateGesture**: Handles gesture activation requests from viewer
- **OnDeactivateGesture**: Handles gesture deactivation requests from viewer
- **Automatic Setup**: Registers events for each connecting client

## Core Gesture Operations

### 1. **Gesture Activation**

#### Activation Process
```csharp
public virtual void ActivateGesture(IClientAPI client, UUID assetId, UUID gestureId)
{
    IInventoryService invService = m_scene.InventoryService;
    
    InventoryItemBase item = invService.GetItem(client.AgentId, gestureId);
    if (item != null)
    {
        item.Flags |= 1;
        invService.UpdateItem(item);
    }
    else
        m_log.WarnFormat(
            "[GESTURES]: Unable to find gesture {0} to activate for {1}", 
            gestureId, client.Name);
}
```

**File**: `GesturesModule.cs:85`

#### Activation Features
- **Inventory Lookup**: Retrieves gesture item from user's inventory
- **Flag Setting**: Sets activation flag (bit 1) in item flags
- **Persistence**: Updates inventory to maintain activation across sessions
- **Error Handling**: Logs warnings for missing gesture items

### 2. **Gesture Deactivation**

#### Deactivation Process
```csharp
public virtual void DeactivateGesture(IClientAPI client, UUID gestureId)
{
    IInventoryService invService = m_scene.InventoryService;
    
    InventoryItemBase item = invService.GetItem(client.AgentId, gestureId);
    if (item != null)
    {
        item.Flags &= ~(uint)1;
        invService.UpdateItem(item);
    }
    else
        m_log.ErrorFormat(
            "[GESTURES]: Unable to find gesture to deactivate {0} for {1}", 
            gestureId, client.Name);
}
```

**File**: `GesturesModule.cs:100`

#### Deactivation Features
- **Flag Clearing**: Removes activation flag (bit 1) from item flags
- **Bitwise Operations**: Uses bitwise AND with NOT to clear specific bit
- **Error Logging**: Uses ErrorFormat for deactivation failures (higher severity)
- **State Persistence**: Ensures deactivation persists across sessions

## Gesture Flag Management

### **Flag Bit Structure**
```csharp
// Gesture activation flag
item.Flags |= 1;        // Set bit 1 for activation
item.Flags &= ~(uint)1; // Clear bit 1 for deactivation
```

### **Flag Operations**
| Operation | Purpose | Bitwise Logic |
|-----------|---------|---------------|
| Activation | Set bit 1 | `flags = flags OR 1` |
| Deactivation | Clear bit 1 | `flags = flags AND (NOT 1)` |
| Check Status | Test bit 1 | `(flags AND 1) != 0` |

### **Persistence Strategy**
- **Inventory Integration**: Gesture state stored in inventory item flags
- **Cross-Session Persistence**: State maintained when user logs out/in
- **Server Synchronization**: Updates propagated through inventory service

## Integration Points

### **Inventory Service Integration**
- **Item Retrieval**: `invService.GetItem(client.AgentId, gestureId)`
- **State Updates**: `invService.UpdateItem(item)`
- **User Scope**: Operations scoped to specific user's inventory
- **UUID-Based Access**: Uses gesture UUID for precise item identification

### **Scene Integration**
- **Event Management**: `scene.EventManager.OnNewClient` for client registration
- **Service Access**: `m_scene.InventoryService` for inventory operations
- **Client Management**: Handles multiple concurrent clients per region

### **Client API Integration**
- **Gesture Events**: `client.OnActivateGesture` and `client.OnDeactivateGesture`
- **User Identification**: `client.AgentId` for inventory operations
- **Name Resolution**: `client.Name` for logging purposes

## Gesture Workflow

### **Typical User Workflow**

1. **User Creates/Imports Gesture**
   - Gesture item appears in inventory
   - Initial state: deactivated (flag bit 1 = 0)

2. **User Activates Gesture in Viewer**
   - Viewer sends activation request to server
   - `OnActivateGesture` event triggered
   - GesturesModule sets activation flag in inventory
   - Gesture becomes available for triggering

3. **User Triggers Gesture**
   - Viewer handles gesture execution locally
   - Gesture plays animation, sound, or sends chat
   - Server inventory maintains activation state

4. **User Deactivates Gesture**
   - Viewer sends deactivation request
   - `OnDeactivateGesture` event triggered
   - GesturesModule clears activation flag
   - Gesture no longer available for triggering

### **Cross-Session Persistence**

1. **User Logs Out**
   - Gesture activation states preserved in inventory
   - No server-side state lost

2. **User Logs In**
   - Viewer queries inventory for active gestures
   - Inventory service returns items with activation flags
   - Viewer reconstructs active gesture list

## Error Handling

### **Common Error Scenarios**

1. **Missing Gesture Item**
   ```
   [GESTURES]: Unable to find gesture {UUID} to activate for {UserName}
   ```
   - **Cause**: Gesture UUID not found in user's inventory
   - **Impact**: Activation request ignored
   - **Resolution**: User should check gesture still exists in inventory

2. **Inventory Service Unavailable**
   - **Cause**: Inventory service offline or unreachable
   - **Impact**: All gesture operations fail silently
   - **Resolution**: Restart inventory service or check configuration

3. **Deactivation Failures**
   ```
   [GESTURES]: Unable to find gesture to deactivate {UUID} for {UserName}
   ```
   - **Cause**: Gesture deleted while active, or UUID mismatch
   - **Impact**: Gesture remains active in viewer but not in inventory
   - **Resolution**: Viewer restart to synchronize state

### **Logging Levels**
- **Activation Failures**: `WarnFormat` - non-critical, user may retry
- **Deactivation Failures**: `ErrorFormat` - more concerning, suggests data inconsistency

## Performance Considerations

### **Operation Efficiency**
- **Direct Inventory Access**: Single inventory lookup per operation
- **Minimal State**: No internal caching or state management
- **Event-Driven**: Only processes user-initiated requests
- **Per-Client Scoping**: Operations isolated to requesting user

### **Scalability Factors**
- **Inventory Service Load**: Each gesture operation requires inventory access
- **Concurrent Users**: Multiple users can activate/deactivate simultaneously
- **Database Impact**: Each operation results in inventory database update

### **Optimization Strategies**
- **Batch Operations**: Group multiple gesture changes when possible
- **Client Validation**: Viewer could validate gestures before server requests
- **Caching**: Future enhancement could cache active gesture lists

## Configuration

### **No Explicit Configuration Required**
The GesturesModule operates without specific configuration settings:
- **Automatic Loading**: Loaded via ModuleFactory for all regions
- **Service Discovery**: Uses scene's InventoryService automatically
- **Default Behavior**: All gesture functionality enabled by default

### **Related Configuration Sections**
```ini
[Inventory]
# InventoryService configuration affects gesture persistence
InventoryServices = RemoteXInventoryServicesConnector

[Modules]
# Module loading handled automatically by ModuleFactory
# No specific GesturesModule configuration required
```

## Development and Extension

### **Virtual Methods**
Both main methods are declared virtual for extensibility:

```csharp
public virtual void ActivateGesture(IClientAPI client, UUID assetId, UUID gestureId)
public virtual void DeactivateGesture(IClientAPI client, UUID gestureId)
```

### **Extension Points**
- **Custom Validation**: Override methods to add gesture validation logic
- **Logging Enhancement**: Add detailed gesture usage tracking
- **Performance Monitoring**: Track gesture activation/deactivation statistics
- **Security Checks**: Add permission validation for gesture operations

### **Potential Enhancements**
1. **Gesture Categories**: Support for grouping and categorizing gestures
2. **Usage Statistics**: Track most commonly used gestures
3. **Permissions System**: Control which gestures users can activate
4. **Batch Operations**: Support multiple gesture state changes in one request

## Recent Changes

### **Mono.Addins Removal and ModuleFactory Integration**

As part of architectural modernization:

- Removed `using Mono.Addins;` directive
- Removed `[Extension(Path = "/OpenSim/RegionModules", NodeName = "RegionModule", Id = "GesturesModule")]` attribute
- **ModuleFactory Integration**: Added to `CoreModuleFactory.CreateNonSharedModules()`
- **Automatic Loading**: Now loads automatically for all regions
- **Backward Compatibility**: All gesture functionality preserved

### **Loading Architecture**
```csharp
// In ModuleFactory.cs
yield return new GesturesModule();  // Automatic loading for each region
```

## Troubleshooting

### **Common Issues**

1. **Gestures Not Activating**
   - **Check**: Inventory service connectivity
   - **Verify**: Gesture exists in user's inventory
   - **Test**: Try with different gesture items

2. **Gestures Not Persisting Between Sessions**
   - **Check**: Inventory service database connectivity
   - **Verify**: Inventory updates are being saved
   - **Test**: Monitor inventory service logs

3. **Module Not Loading**
   - **Check**: ModuleFactory integration
   - **Verify**: No compilation errors in GesturesModule
   - **Test**: Region startup logs for module loading

4. **Client Events Not Firing**
   - **Check**: OnNewClient event registration
   - **Verify**: Client connection successful
   - **Test**: Other client events in same module

### **Debug Information**

Enable debug logging to trace gesture operations:
```ini
[Startup]
LogLevel = DEBUG

# Monitor these log entries:
# - "[GESTURES]: Unable to find gesture..." (missing items)
# - Inventory service operation logs
# - Client connection events
```

## API Reference

### **Public Methods**

| Method | Purpose | Parameters | Returns |
|--------|---------|------------|---------|
| `Initialise()` | Module initialization | IConfigSource | void |
| `AddRegion()` | Add region to module | Scene | void |
| `RegionLoaded()` | Complete region setup | Scene | void |
| `RemoveRegion()` | Remove region from module | Scene | void |
| `Close()` | Module shutdown | None | void |
| `ActivateGesture()` | Activate user gesture | IClientAPI, UUID, UUID | void |
| `DeactivateGesture()` | Deactivate user gesture | IClientAPI, UUID | void |

### **Event Handlers**

| Handler | Purpose | Parameters |
|---------|---------|------------|
| `OnNewClient()` | Register client gesture events | IClientAPI |

### **Properties**

| Property | Type | Purpose |
|----------|------|---------|
| `Name` | `string` | Returns "Gestures Module" |
| `ReplaceableInterface` | `Type` | Returns null (not replaceable) |

### **Protected Fields**

| Field | Type | Purpose |
|-------|------|---------|
| `m_scene` | `Scene` | Current scene reference for service access |
| `m_log` | `ILog` | Logger instance for gesture operations |

## Version Information

- **Last Modified**: Part of Mono.Addins removal and ModuleFactory integration
- **Compatibility**: OpenSim 0.9.x and later
- **Status**: Active development (core avatar functionality)
- **Dependencies**: Requires InventoryService for gesture state persistence

## Related Documentation

- **InventoryService Configuration**: Gesture persistence backend
- **Avatar System**: Avatar animation and expression systems
- **Client Protocol**: Viewer-server gesture communication
- **ModuleFactory**: Module loading and initialization system

## Gesture Asset Types

### **Gesture File Format**
Gestures in OpenSim are stored as inventory assets with specific structure:
- **Asset Type**: Gesture (typically type 21)
- **Content**: Binary format containing animation sequences, chat text, and sound UUIDs
- **Activation**: Controlled by inventory item flags, not asset content

### **Gesture Components**
A complete gesture may include:
- **Animations**: Avatar animation sequences to play
- **Sounds**: Audio clips to trigger
- **Chat Text**: Messages to send to local chat
- **Triggers**: Key sequences or phrases that activate the gesture

### **Viewer Integration**
- **Client-Side Execution**: Viewers handle gesture playback locally
- **Server-Side State**: Only activation status stored on server
- **Asset Loading**: Gesture assets downloaded to viewer on activation



# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: