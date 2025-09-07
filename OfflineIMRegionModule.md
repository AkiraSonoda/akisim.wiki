# OfflineIMRegionModule Documentation

## Overview

The OfflineIMRegionModule is a **modern service-based offline instant messaging module** that provides reliable storage and delivery of instant messages when recipients are not online. This module represents the current standard implementation (V2) for offline messaging in OpenSimulator, replacing the legacy REST-based OfflineMessageModule.

## Purpose

**Primary Functions:**
- **Message Storage** - Store instant messages for offline users using service architecture
- **Message Retrieval** - Deliver stored messages when users log in
- **Service Integration** - Seamlessly integrate with OpenSimulator's service framework
- **Group Message Support** - Handle offline group notices and invitations
- **Inventory Delivery** - Properly deliver offline inventory offers and transfers
- **Cross-Grid Support** - Support for remote offline message services

## Architecture

### Module Structure

The OfflineIMRegionModule implements a comprehensive service-based architecture:

```
OfflineIMRegionModule (ISharedRegionModule, IOfflineIMService)
├── Local Service Mode
│   ├── OfflineIMService (direct database access)
│   ├── IOfflineIMData interface (database abstraction)
│   └── Database storage (MySQL, SQLite, PostgreSQL)
├── Remote Service Mode  
│   ├── OfflineIMServiceRemoteConnector (HTTP client)
│   ├── OfflineIMServiceRobustConnector (HTTP server)
│   └── Remote service communication
└── Message Processing
    ├── Undelivered message handling
    ├── Message retrieval on login
    └── Client notification system
```

### Core Components

**Service Layer:**
- **IOfflineIMService** - Core service interface for message operations
- **OfflineIMService** - Local database-backed service implementation
- **OfflineIMServiceRemoteConnector** - Remote service client connector
- **OfflineIMDataUtils** - Data conversion and serialization utilities

**Region Integration:**
- **ISharedRegionModule** - Multi-region module lifecycle management
- **IMessageTransferModule** integration - Handles undelivered messages
- **Scene event integration** - Processes incoming and outgoing messages

**Database Layer:**
- **IOfflineIMData** - Database abstraction interface
- **Message serialization** - XML-based message storage
- **Multi-database support** - MySQL, SQLite, PostgreSQL compatibility

## Configuration

### Module Activation

The OfflineIMRegionModule is loaded via reflection-based discovery in ModuleFactory:

```ini
[Messaging]
OfflineMessageModule = Offline Message Module V2
```

### Configuration Options

**Local Service Mode (Default):**
```ini
[Messaging]
OfflineMessageModule = Offline Message Module V2
ForwardOfflineGroupMessages = true
MaxOfflineIMs = 25
```

**Remote Service Mode:**
```ini
[Messaging]  
OfflineMessageModule = Offline Message Module V2
OfflineMessageURL = http://robust.example.com:8003
ForwardOfflineGroupMessages = true
```

### Service Configuration

**Robust Services (for remote mode):**
```ini
[OfflineIMService]
LocalServiceModule = OpenSim.OfflineIM.OfflineIMService
StorageProvider = OpenSim.Data.MySQL.dll
ConnectionString = "Data Source=localhost;Database=opensim;User ID=opensim;Password=***;Old Guids=true;"
```

## Message Processing Flow

### 1. Undelivered Message Handling

```csharp
private void UndeliveredMessage(GridInstantMessage im)
{
    // Filter message types
    if (im.dialog != (byte)InstantMessageDialog.MessageFromAgent &&
        im.dialog != (byte)InstantMessageDialog.GroupNotice &&
        im.dialog != (byte)InstantMessageDialog.InventoryOffered)
        return;

    // Store message via service
    string reason = string.Empty;
    bool success = m_OfflineIMService.StoreMessage(im, out reason);

    // Notify sender
    if (im.dialog == (byte)InstantMessageDialog.MessageFromAgent)
    {
        IClientAPI client = FindClient(new UUID(im.fromAgentID));
        if (client != null)
        {
            client.SendInstantMessage(new GridInstantMessage(
                null, new UUID(im.toAgentID), "System", 
                new UUID(im.fromAgentID),
                (byte)InstantMessageDialog.MessageFromAgent,
                "User is not logged in. " + 
                (success ? "Message saved." : "Message not saved: " + reason),
                false, new Vector3()));
        }
    }
}
```

### 2. Message Retrieval on Login

```csharp
private void RetrieveInstantMessages(IClientAPI client)
{
    m_log.DebugFormat("[OfflineIM.V2]: Retrieving stored messages for {0}", 
        client.AgentId);

    List<GridInstantMessage> msglist = m_OfflineIMService.GetMessages(client.AgentId);

    foreach (GridInstantMessage im in msglist)
    {
        if (im.dialog == (byte)InstantMessageDialog.InventoryOffered)
        {
            // Direct delivery for inventory to prevent duplication
            client.SendInstantMessage(im);
        }
        else
        {
            // Route through scene event manager for proper processing
            Scene s = client.Scene as Scene;
            if (s != null)
            {
                im.offline = 1; // Mark as offline message
                s.EventManager.TriggerIncomingInstantMessage(im);
            }
        }
    }
}
```

### 3. Service Architecture Decision

```csharp
public void Initialise(IConfigSource config)
{
    string serviceLocation = cnf.GetString("OfflineMessageURL", string.Empty);
    
    if (serviceLocation.Length == 0)
        m_OfflineIMService = new OfflineIMService(config);      // Local mode
    else
        m_OfflineIMService = new OfflineIMServiceRemoteConnector(config); // Remote mode
}
```

## Supported Message Types

### Core Message Types

The module handles the following instant message types:

**User Messages:**
- `MessageFromAgent` - Direct user-to-user messages
- `MessageFromObject` - Messages from scripted objects

**Group Messages:**
- `GroupNotice` - Group announcements and notices
- `GroupInvitation` - Group membership invitations

**Inventory Messages:**
- `InventoryOffered` - Inventory item transfers
- `TaskInventoryOffered` - Task inventory from objects

### Message Filtering

```csharp
// Configurable group message forwarding
if (!m_ForwardOfflineGroupMessages)
{
    if (im.dialog == (byte)InstantMessageDialog.GroupNotice ||
        im.dialog == (byte)InstantMessageDialog.GroupInvitation)
        return; // Skip group messages if disabled
}
```

## Service Interface

### IOfflineIMService Methods

**GetMessages(UUID principalID):**
- Retrieve all stored messages for a user
- Returns List<GridInstantMessage> 
- Automatically clears messages after retrieval

**StoreMessage(GridInstantMessage im, out string reason):**
- Store a message for offline delivery
- Returns success/failure status
- Provides detailed failure reasons

**DeleteMessages(UUID userID):**
- Remove all messages for a user or group
- Used for cleanup and administrative purposes

### Implementation Modes

**Local Service Mode:**
```csharp
// Direct database access via OfflineIMService
var localService = new OfflineIMService(config);
List<GridInstantMessage> messages = localService.GetMessages(userID);
```

**Remote Service Mode:**
```csharp  
// HTTP-based communication via connector
var remoteService = new OfflineIMServiceRemoteConnector(config);
bool success = remoteService.StoreMessage(im, out reason);
```

## Database Schema

### Message Storage Format

Messages are stored as XML-serialized GridInstantMessage objects:

```xml
<GridInstantMessage>
    <fromAgentID>...</fromAgentID>
    <fromAgentName>...</fromAgentName>
    <toAgentID>...</toAgentID>
    <dialog>0</dialog>
    <message>Hello, this is an offline message</message>
    <offline>1</offline>
    <timestamp>1234567890</timestamp>
    <!-- Additional fields... -->
</GridInstantMessage>
```

### Database Table Structure

**im_offline table (example MySQL schema):**
```sql
CREATE TABLE `im_offline` (
    `ID` int(11) NOT NULL AUTO_INCREMENT,
    `PrincipalID` char(36) NOT NULL,
    `Message` text NOT NULL,
    `TMStamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`ID`),
    KEY `PrincipalID` (`PrincipalID`)
);
```

## Performance Considerations

### Message Limits and Management

**Default Limits:**
```ini
[OfflineIMService]
MaxOfflineIMs = 25  # Maximum messages per user
```

**Automatic Cleanup:**
- Messages are automatically deleted after retrieval
- Database cleanup prevents unlimited growth
- Configurable message retention limits

### Caching Strategy

**Client-Side Caching:**
- Messages retrieved once per login session
- No persistent client-side storage
- Immediate delivery upon retrieval

**Service-Side Optimization:**
- Batch message retrieval for efficiency
- Indexed database queries by PrincipalID
- XML serialization for structured storage

## Integration Points

### MessageTransferModule Integration

```csharp
// Register for undelivered message events
m_TransferModule = scene.RequestModuleInterface<IMessageTransferModule>();
m_TransferModule.OnUndeliveredMessage += UndeliveredMessage;
```

### Scene Event Integration

```csharp
// Register for new client events
scene.EventManager.OnNewClient += OnNewClient;

// Handle client message retrieval requests
client.OnRetrieveInstantMessages += RetrieveInstantMessages;
```

### Service Registration

```csharp
// Register service interface for other modules
scene.RegisterModuleInterface<IOfflineIMService>(this);
```

## Usage Scenarios

### Standalone Deployment

**Single Server Setup:**
- Local OfflineIMService with database storage
- All regions share same offline message database
- Simple configuration with minimal dependencies

```ini
[Messaging]
OfflineMessageModule = Offline Message Module V2
ForwardOfflineGroupMessages = true

[OfflineIMService]  
StorageProvider = OpenSim.Data.SQLite.dll
ConnectionString = "URI=file:OpenSim.db,version=3"
```

### Grid Deployment

**Multi-Server Grid:**
- Centralized OfflineIM service via Robust
- Regions connect to remote service
- Shared message storage across all grid regions

```ini
# Region Configuration
[Messaging]
OfflineMessageModule = Offline Message Module V2
OfflineMessageURL = http://robust.grid.com:8003

# Robust Configuration  
[OfflineIMService]
LocalServiceModule = OpenSim.OfflineIM.OfflineIMService
StorageProvider = OpenSim.Data.MySQL.dll
ConnectionString = "Data Source=db.grid.com;Database=opensim;..."
```

### Hypergrid Deployment

**Cross-Grid Messaging:**
- Local offline storage for grid users
- Remote delivery for foreign users
- HGMessageTransferModule integration

```ini
[Messaging]
OfflineMessageModule = Offline Message Module V2
MessageTransferModule = HGMessageTransferModule
ForwardOfflineGroupMessages = true
```

## Administrative Features

### Message Management

**Get User Messages:**
```csharp
IOfflineIMService service = scene.RequestModuleInterface<IOfflineIMService>();
List<GridInstantMessage> messages = service.GetMessages(userID);
```

**Clear User Messages:**
```csharp
service.DeleteMessages(userID); // Remove all messages for user
```

### Monitoring and Logging

**Debug Logging:**
```ini
[Logging]
# Enable detailed offline message logging
LogLevel = DEBUG
```

**Log Output Examples:**
```
[OfflineIM.V2]: Offline messages enabled by Offline Message Module V2
[OfflineIM.V2]: Retrieving stored messages for 12345678-1234-1234-1234-123456789abc  
[OfflineIM.V2]: WARNING null message list.
```

## Troubleshooting

### Common Issues

**Module Not Loading:**
- Verify `OfflineMessageModule = Offline Message Module V2` in [Messaging]
- Check that OpenSim.Addons.OfflineIM.dll is available
- Ensure ModuleFactory reflection loading is working

**Messages Not Saving:**
- Check database connectivity and permissions
- Verify IOfflineIMData implementation is available
- Review service configuration and connection strings

**Messages Not Delivering:**
- Confirm MessageTransferModule integration is working
- Check that OnUndeliveredMessage event is registered
- Verify client OnRetrieveInstantMessages event handling

### Debug Steps

**Enable Detailed Logging:**
```ini
[Logging]
LogLevel = DEBUG
```

**Check Service Status:**
```csharp
// Verify service is loaded
IOfflineIMService service = scene.RequestModuleInterface<IOfflineIMService>();
if (service == null)
    m_log.Error("OfflineIM service not available");
```

**Test Message Storage:**
```csharp
string reason;
bool success = service.StoreMessage(testMessage, out reason);
if (!success)
    m_log.ErrorFormat("Message storage failed: {0}", reason);
```

## Security Considerations

### Message Privacy

**Database Security:**
- Messages stored in plaintext in database
- Database access controls critical for privacy
- Consider encryption for sensitive deployments

**Network Security:**
- Remote service communication via HTTP/HTTPS
- Authentication via service connectors
- Grid-level access controls apply

### Resource Protection

**Message Limits:**
- MaxOfflineIMs prevents message flooding
- Automatic cleanup prevents database bloat
- Per-user storage quotas enforced

**Service Access:**
- Service interface restricted to authorized modules
- Region-level access controls
- User identity verification required

## Technical Specifications

### System Requirements

- **.NET 8.0** - Runtime environment
- **Database Support** - MySQL, SQLite, or PostgreSQL
- **MessageTransferModule** - Required for undelivered message handling
- **Service Framework** - OpenSim service architecture

### Dependencies

**Required Interfaces:**
- `ISharedRegionModule` - Multi-region module support
- `IOfflineIMService` - Core offline messaging interface
- `IMessageTransferModule` - Message routing integration

**Optional Dependencies:**
- **Remote Service** - HTTP-based service communication
- **HGMessageTransferModule** - Hypergrid message support
- **Group Modules** - Enhanced group message handling

### Performance Characteristics

- **Message Storage**: ~10ms per message (local database)
- **Message Retrieval**: ~50ms for typical message load (25 messages)
- **Remote Service**: +100-500ms network latency overhead
- **Memory Usage**: ~1KB per stored message in memory

## Migration and Compatibility

### Upgrading from Legacy OfflineMessageModule

**Automatic Migration:**
- No data migration required (different storage formats)
- Configuration changes needed for activation
- Legacy REST endpoints no longer used

**Configuration Changes:**
```ini
# Old Configuration (deprecated)
# OfflineMessageModule = OfflineMessageModule
# OfflineMessageURL = http://yourserver/Offline.php

# New Configuration  
OfflineMessageModule = Offline Message Module V2
# Local service mode (no URL needed)
```

**Feature Improvements:**
- Service-based architecture vs REST endpoints
- Better error handling and reporting
- Enhanced database integration
- Improved message type support

### Backward Compatibility

**Client Compatibility:**
- Full compatibility with all OpenSimulator clients
- Same message retrieval protocol
- Transparent upgrade experience

**Message Format:**
- GridInstantMessage structure unchanged
- XML serialization format stable
- Database schema extensible

The OfflineIMRegionModule provides a robust, scalable, and modern solution for offline instant messaging in OpenSimulator environments, replacing the legacy REST-based approach with a comprehensive service-oriented architecture.


# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: