# AssetServiceInConnectorModule - Technical Documentation

## Overview

The `AssetServiceInConnectorModule` is a core OpenSim region module that provides inbound HTTP connectivity for asset services within regions. It enables regions to act as asset service endpoints, allowing external clients and services to retrieve and store assets through HTTP REST API calls. This module is particularly important in HyperGrid configurations where cross-grid asset sharing is required.

## Table of Contents

1. [Architecture](#architecture)
2. [Configuration](#configuration)
3. [API Endpoints](#api-endpoints)
4. [Integration](#integration)
5. [Security](#security)
6. [Performance](#performance)
7. [Troubleshooting](#troubleshooting)
8. [Development](#development)

## Architecture

### Class Structure

```csharp
namespace OpenSim.Region.CoreModules.ServiceConnectorsIn.Asset
{
    public class AssetServiceInConnectorModule : ISharedRegionModule
}
```

**File Location:** `src/OpenSim.Region.CoreModules/ServiceConnectorsIn/Asset/AssetServiceInConnectorModule.cs:42`

### Key Components

- **Module Type:** `ISharedRegionModule` - Shared across multiple regions in the same process
- **Service Name:** "RegionAssetService"
- **Configuration Key:** `AssetServiceInConnector`
- **Logger:** `[ASSET IN CONNECTOR]` and `[HGAssetService]`

### Dependencies

```csharp
using OpenSim.Framework;
using OpenSim.Framework.Servers;
using OpenSim.Region.Framework.Scenes;
using OpenSim.Region.Framework.Interfaces;
using OpenSim.Server.Base;
using OpenSim.Server.Handlers.Base;
```

### Service Integration

The module loads the `AssetServiceConnector` from `OpenSim.Server.Handlers.dll`:

```csharp
// AssetServiceInConnectorModule.cs:99
ServerUtils.LoadPlugin<IServiceConnector>("OpenSim.Server.Handlers.dll:AssetServiceConnector", args);
```

This creates an HTTP service endpoint that handles asset requests using the `AssetServiceConnector` class.

## Configuration

### Basic Configuration

The module is controlled through the `[Modules]` section in OpenSim configuration files:

```ini
[Modules]
AssetServiceInConnector = true
```

### Deployment Scenarios

#### Standalone HyperGrid Mode
```ini
# StandaloneHypergrid.ini
[Modules]
AssetServiceInConnector = true
InventoryServiceInConnector = true
HypergridServiceInConnector = true
```

#### Grid Mode
In grid mode, this module is typically disabled on region servers as asset services are handled by dedicated Robust services:

```ini
# GridHypergrid.ini
[Modules]
AssetServiceInConnector = false
```

### Advanced Configuration

The underlying `AssetServiceConnector` can be configured through additional sections:

```ini
[HGAssetService]
LocalServiceModule = "OpenSim.Services.AssetService.dll:AssetService"
StorageProvider = "OpenSim.Data.MySQL.dll:MySQLAssetData"
ConnectionString = "Data Source=localhost;Database=opensim;User ID=opensim;Password=***;Old Guids=true;"

; For HyperGrid
HomeURI = "http://127.0.0.1:9000"

; Asset caching
CacheDirectory = "./assetcache"
```

## API Endpoints

When enabled, the module exposes REST API endpoints for asset operations:

### Base URL
```
http://<region-server>:<port>/assets/
```

### Supported Operations

#### GET /assets/{asset-id}
Retrieves an asset by UUID.

**Response Format:**
```xml
<AssetBase>
  <Data>{base64-encoded-asset-data}</Data>
  <Description>{asset-description}</Description>
  <ID>{asset-uuid}</ID>
  <Local>{true|false}</Local>
  <Name>{asset-name}</Name>
  <Temporary>{true|false}</Temporary>
  <Type>{asset-type-number}</Type>
</AssetBase>
```

#### POST /assets/
Stores a new asset.

**Request Body:** XML in same format as GET response

#### Asset Types
- **0** - Texture
- **1** - Sound
- **2** - Calling card
- **3** - Landmark
- **5** - Clothing
- **6** - Object
- **7** - Notecard
- **10** - LSL Script
- **12** - Bodypart
- **13** - Animation
- **20** - Mesh
- **And others...**

### Authentication

The service supports various authentication methods depending on configuration:
- No authentication (default for internal region-to-region calls)
- Token-based authentication for external access
- Grid service authentication tokens

## Integration

### Module Lifecycle

```csharp
1. Initialise(IConfigSource config)     // Read configuration
2. PostInitialise()                     // No-op
3. AddRegion(Scene scene)              // Register service connector
4. RegionLoaded(Scene scene)           // No-op
5. RemoveRegion(Scene scene)           // No-op
6. Close()                             // No-op
```

### Critical Logic in AddRegion

The service connector is registered only once, regardless of how many regions are added:

```csharp
// AssetServiceInConnectorModule.cs:90-100
if (!m_Registered)
{
    m_Registered = true;
    m_log.Info("[HGAssetService]: Starting...");

    object[] args = new object[] { m_Config, MainServer.Instance, "HGAssetService" };
    ServerUtils.LoadPlugin<IServiceConnector>("OpenSim.Server.Handlers.dll:AssetServiceConnector", args);
}
```

### Service Registration

The module registers with the main HTTP server instance (`MainServer.Instance`) using the service name "HGAssetService".

## Security

### Access Control

- **Internal Access:** Regions within the same grid can access assets freely
- **External Access:** HyperGrid visitors can retrieve assets they have permission to access
- **Write Access:** Typically restricted to authenticated grid services

### Best Practices

1. **Network Isolation:** Run asset services on internal networks when possible
2. **Authentication:** Enable service authentication for production deployments
3. **Rate Limiting:** Implement rate limiting to prevent abuse
4. **Access Logging:** Monitor asset access patterns for security analysis

### Configuration Security

```ini
[HGAssetService]
; Restrict access to specific networks
; AllowedRemoteHostsRegex = "^(192\.168\.|10\.|172\.(1[6-9]|2[0-9]|3[01])\.|127\.0\.0\.1)"

; Enable authentication
ServiceAuthType = "hmac"
ServiceAuthKey = "your-secret-key"
```

## Performance

### Caching Strategy

The underlying asset service implements multiple caching layers:
- **Memory Cache:** Fast access to frequently requested assets
- **File Cache:** Persistent caching to reduce database load
- **Database:** Final storage layer

### Performance Tuning

```ini
[HGAssetService]
; Increase cache sizes for better performance
CacheDirectory = "./assetcache"
; Number of cached assets in memory
CacheSize = 1000
; Cache timeout in hours
CacheTimeout = 24
```

### Monitoring

Key metrics to monitor:
- Asset request rate
- Cache hit ratio
- Response time percentiles
- Database connection usage
- Network bandwidth utilization

## Troubleshooting

### Common Issues

#### Module Not Loading
```
ERROR: Module AssetServiceInConnectorModule not found
```

**Solution:** Ensure `AssetServiceInConnector = true` in `[Modules]` section

#### Service Connector Failed to Load
```
ERROR: Failed to load plugin OpenSim.Server.Handlers.dll:AssetServiceConnector
```

**Causes:**
- Missing `OpenSim.Server.Handlers.dll`
- Configuration errors in asset service section
- Database connection issues

#### Assets Not Found (404 Errors)
- Check asset database connectivity
- Verify asset UUIDs are correct
- Check asset service configuration
- Review authentication settings

### Diagnostic Logging

Enable debug logging for detailed troubleshooting:

```ini
[Startup]
LogLevel = DEBUG

# In log4net.config
<logger name="OpenSim.Region.CoreModules.ServiceConnectorsIn.Asset">
    <level value="DEBUG" />
</logger>
```

### Log Messages

**Successful Startup:**
```
INFO [ASSET IN CONNECTOR]: AssetServiceInConnector enabled
INFO [HGAssetService]: Starting...
DEBUG Loading AssetServiceInConnectorModule
INFO AssetServiceInConnectorModule loaded for regional asset service handling
```

**Common Error Patterns:**
```
ERROR [HGAssetService]: Failed to load asset service
WARN [ASSET IN CONNECTOR]: Asset request failed for UUID {asset-id}
ERROR [ASSET CONNECTOR]: Database connection failed
```

## Development

### Adding Custom Asset Handlers

To extend the asset service with custom handlers:

1. **Create Custom Handler:**
```csharp
public class CustomAssetHandler : BaseStreamHandler
{
    public CustomAssetHandler() : base("GET", "/assets/custom") { }

    protected override byte[] ProcessRequest(string path, Stream request,
        IOSHttpRequest httpRequest, IOSHttpResponse httpResponse)
    {
        // Custom asset processing
    }
}
```

2. **Register in AssetServiceConnector:**
```csharp
server.AddStreamHandler(new CustomAssetHandler());
```

### Testing

#### Unit Testing
```csharp
[Test]
public void TestAssetServiceInConnectorModule_Initialization()
{
    var config = new IniConfigSource();
    config.AddConfig("Modules").Set("AssetServiceInConnector", true);

    var module = new AssetServiceInConnectorModule();
    module.Initialise(config);

    // Assert module is properly initialized
}
```

#### Integration Testing
```bash
# Test asset retrieval
curl -X GET "http://localhost:9000/assets/{asset-uuid}"

# Test asset storage
curl -X POST "http://localhost:9000/assets/" \
     -H "Content-Type: application/xml" \
     -d @test-asset.xml
```

### Code Quality

The module follows OpenSim coding standards:
- Proper disposal of resources
- Comprehensive error handling
- Detailed logging
- Configuration validation
- Thread-safe operations

### Extension Points

For custom implementations:
1. **Custom Asset Storage:** Implement `IAssetService` interface
2. **Custom Authentication:** Extend authentication mechanisms
3. **Custom Protocols:** Add support for additional asset transfer protocols
4. **Monitoring Integration:** Add custom metrics and monitoring hooks

## Related Documentation

- [Asset Service Architecture](AssetService-Architecture.md)
- [HyperGrid Configuration Guide](HyperGrid-Configuration.md)
- [Service Connector Development](ServiceConnector-Development.md)
- [OpenSim Module Development Guide](Module-Development.md)

---

**Last Updated:** September 2025
**Module Version:** Compatible with .NET 8 and OpenSim 0.9.3+
**Author:** OpenSimulator Contributors




# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: