---
title:     [akisim]
aliases:
created:   2023-08-17 08:45
---
# Setup Development Environment

[[Akisim development configuration]]

## CachyOs Machine
### Akisim development Instance
#### Default to Linux paths
```
PACKAGING_DIR := $(HOME)/opensim/packaging
SOURCE_DIR := $(HOME)/src/akisim
DELTA_BIN := $(HOME)/src/akisim/doc/bin_delta/akisim_phpgrid_lin
SRC_BIN := $(HOME)/src/akisim/bin
DEST_DIR := $(HOME)/opensim/grid/akisim
```

### Current productive Akisim Instance
#### Default to Linux paths
```
PACKAGING_DIR := $(HOME)/opensim/packaging
SOURCE_DIR := $(HOME)/src/0.9.3.0_akisim/akisim
DELTA_BIN := $(HOME)/src/akisim/doc/bin_delta/akisim_phpgrid_lin
SRC_BIN := $(HOME)/src/0.9.3.0_akisim/akisim/bin
DEST_DIR := $(HOME)/opensim/grid/working
```
All clean / build /deploy should be done with the Make Utility

## Threading
[[Threading]]

# Projects
## 0.9.3.0
### pretty important changes in config
	[Extension(Path = "/OpenSim/RegionModules", NodeName = "RegionModule", Id = "LLLoginServiceInConnectorModule")] // This module is used in Standalone only

# restructure
## Goal
	1. [ ] Flat Directory Structure
	2. [ ] Nuke as build System
	3. [ ] Get Rid of Mono.Addins

#### Flat Directory Structure
Currently done and versioned. But Sim does not yet start properly

#### Nuke as Build System
Done, works but not yet optimized

#### Get Rid of Mono Addins
WiP Sim starts, but login ends in a cloud and Land Texture is not drawn

##### Modules removed
```
[Extension(Path = "/OpenSim/RegionModules", NodeName = "RegionModule", Id = "LLLoginServiceInConnectorModule")] // This module is used in Standalone only
```

# Missing Modules in Akisim (159 modules)

## Physics Engines
- [ ] BasicPhysicsScene
- [ ] BulletSPhysicsScene
- [ ] POSPhysicsScene
- [ ] ubODEPhysicsScene
- [ ] ubODEMeshmerizer
- [ ] ZeroMesher
- [ ] OpenSim.Region.PhysicsModule.BulletS.ExtendedPhysics
- [ ] PhysicsParameters

## Communication & Messaging
- [ ] ChatModule
- [ ] EmailModule
- [ ] FreeSwitchVoiceModule
- [ ] VivoxVoiceModule
- [ ] InstantMessageModule
- [ ] MessageTransferModule
- [ ] HGMessageTransferModule
- [ ] (remove) OfflineMessageModule in CoreModules is the older V1 module ( will be removed )
- [x] OfflineIMRegionModule in OpenSim.Addons.OfflineIM is the newer V2 module (as it's in the addons package) Mono.Addins removed
- [ ] IRCBridgeModule 
- [ ] IRCStackModule

## Friends & Social
- [ ] FriendsModule
- [ ] FriendsCommandModule
- [ ] HGFriendsModule
- [ ] LureModule
- [ ] HGLureModule
- [ ] GesturesModule

## Groups System
### Groups Module V2
Groups Module V2 is a comprehensive, modern groups system for OpenSimulator that provides advanced group functionality. Here's what makes it special:  
  
#### Architecture  
  
 Groups Module V2 has a modular, enterprise-grade architecture with multiple components:  
  
1. Main Module: GroupsModule.cs - The core groups functionality  
2. Messaging Module: GroupsMessagingModule.cs - Handles group chat and notifications  
3. Service Layer: GroupsService.cs - Backend service implementation  
4. Connector Modules: Multiple connection types:  
	- Local: Direct database access (GroupsServiceLocalConnectorModule.cs)  
	- Remote: HTTP/REST API access (GroupsServiceRemoteConnectorModule.cs)  
	- Hypergrid: Cross-grid support (GroupsServiceHGConnectorModule.cs)  
  
#### Key Features  
  
##### Advanced Group Management  
  
- Full role-based permissions system with granular group powers  
- Officers, Everyone, and custom roles with specific permissions  
- Group notices, invitations, and ejections  
- Group land management and deeding  
- Group identity and media management  
  
##### Enterprise Deployment  
  
- Standalone Mode: Single simulator with local database  
- Grid Mode: Distributed architecture with central Robust services  
- Hypergrid Support: Cross-grid group membership and messaging  
- Caching: Built-in remote connector caching for performance  
  
##### Database Integration  
  
- Persistent storage in MySQL/SQLite/PostgreSQL  
- Database migrations and versioning  
- Data integrity and consistency  
  
##### Configuration  
``` ini
 [Groups]  
 Enabled = true  
 Module = Groups Module V2  
 NoticesEnabled = true  
 DebugEnabled = false  
 LevelGroupCreate = 0  
  
 ; Service connector configuration  
 ServicesConnectorModule = Groups Local Service Connector  
 ; OR for grid mode:  
 ; ServicesConnectorModule = Groups Remote Service Connector  
 ; GroupsServerURI = http://robust-server:8003/groups/  
  
 ; For Hypergrid support:  
 ; ServicesConnectorModule = Groups HG Service Connector  
```  

##### Comparison with Other Groups Modules  
  
1. Basic GroupsModule (CoreModules)  
  
- Simple, hardcoded "OpenSimulator Testing" group  
- No persistence, no real functionality  
- For testing only  
  
2. XmlRpcGroups GroupsModule (OptionalModules)  
  
- Connects to external PHP/XML-RPC services  
- Requires separate web service (like Flotsam)  
- Limited by external service capabilities  
  
3. Groups Module V2 (Addons.Groups) ⭐i  
  
- Full-featured, native OpenSim implementation  
- Built-in database persistence  
- Supports all deployment modes  
- Extensive role and permission system  
- Hypergrid support for multi-grid environments  
- Professional-grade caching and performance  
  
##### Why Use Groups Module V2  
  
- Most complete: Implements the full Second Life-compatible groups feature set  
- Scalable: Works from single simulators to large grids  
- Reliable: Database-backed with proper error handling  
- Modern: Written for current OpenSimulator architecture  
- Flexible: Multiple connector types for different deployment scenarios  
  
 Groups Module V2 is essentially the "production-ready" groups system that most serious OpenSimulator deployments should use.

### The old "Groups Module" TO BE REMOVED

is implemented in /home/akira/develop/akisim/src/OpenSim.Region.CoreModules/Avatar/Groups/GroupsModule.cs:159.  
  
I can see that:  
1. Old Groups Module: Located in OpenSim.Region.CoreModules.Avatar.Groups.GroupsModule with Name = "GroupsModule" (line 159)  
2. Groups Module V2: Located in OpenSim.Addons.Groups.GroupsModule with Name = "Groups Module V2"  
  
The old Groups Module:  
- Has the Mono.Addins Extension attribute commented out (line 42: // [Extension...])  
- Expects [Groups] section with Module = "Default" (line 83)  
- Is already compatible with the factory system since Mono.Addins is commented out  
- Is a basic/simple implementation compared to the V2 version  
  
 The old Groups Module should already be loading through the factory system since it doesn't use Mono.Addins attributes.

### Flotsam Groups TO BE REMOVED
Based on the code analysis, there isn't actually a separate "Flotsam Groups Module" per se. What you're seeing is references to Flotsam in various contexts:  
  
1. FlotsamAssetCache - This is a caching module for assets (not groups)  
2. XmlRpcGroups modules - These connect to external group services, including one that mentions http://osflotsam.org/xmlrpc.php in the configuration example  
  
 The XmlRpcGroups system in /home/akira/develop/akisim/src/OpenSim.Region.OptionalModules/Avatar/XmlRpcGroups/ includes:  
 - GroupsModule.cs - Main groups functionality with Name = "GroupsModule"  
 - GroupsMessagingModule.cs - Group messaging functionality  
 - XmlRpcGroupsServicesConnectorModule.cs - Connector to external XML-RPC group services  
  
 This system is designed to work with external group services (like the Flotsam web service at osflotsam.org), but it's not called "Flotsam Groups Module" - it's just the XmlRpcGroups module that can connect to Flotsam's XML-RPC group service.  
  
 So there are actually four different Groups implementations in akisim:  
 1. Basic GroupsModule (CoreModules) - Simple local groups with Name = "GroupsModule"  
 2. XmlRpcGroups GroupsModule (OptionalModules) - External XML-RPC groups with Name = "GroupsModule"  
 3. Groups Module V2 (Addons.Groups) - Advanced groups with Name = "Groups Module V2"  
 4. Mock groups - For testing  
  
 The configuration distinguishes them by the Module parameter in the [Groups] section.

### Modules
- [ ] GroupsModule (multiple instances)
- [ ] GroupsMessagingModule (multiple instances)
- [ ] GroupsServiceHGConnectorModule
- [ ] GroupsServiceLocalConnectorModule
- [ ] GroupsServiceRemoteConnectorModule
- [ ] XmlRpcGroupsServicesConnectorModule

## User Management & Profiles
- [ ] UserManagementModule
- [ ] UserProfilesModule
- [ ] UserCommandsModule
- [ ] HGUserManagementModule
- [ ] BasicProfileModule
- [x] AgentPreferencesModule / Mono.Addins removed
- [ ] AppearanceInfoModule
- [ ] AvatarPickerSearchModule

## Service Connectors (Local)
- [ ] LocalAgentPreferencesServicesConnector
- [ ] LocalAssetServicesConnector
- [ ] LocalAuthenticationServicesConnector
- [ ] LocalAuthorizationServicesConnector
- [ ] LocalAvatarServicesConnector
- [ ] LocalGridUserServicesConnector
- [ ] LocalInventoryServicesConnector
- [ ] LocalLandServicesConnector
- [ ] LocalMuteListServicesConnector
- [ ] LocalPresenceServicesConnector
- [ ] LocalSimulationConnectorModule
- [ ] LocalUserAccountServicesConnector
- [ ] LocalUserProfilesServicesConnector

## Service Connectors (Remote)
- [x] RemoteAgentPreferencesServicesConnector / Mono.Addins removed
- [x] RemoteAuthenticationServicesConnector / Mono.Addins removed
- [x] [[RemoteAuthorizationServicesConnector]] / Mono.Addins removed
- [x] RemoteAvatarServicesConnector / Mono.Addins removed
- [x] RemoteGridUserServicesConnector / Mono.Addins removed
- [x] RemoteLandServicesConnector / Mono.Addins removed
- [x] RemoteMuteListServicesConnector / Mono.Addins removed
- [x] RemotePresenceServicesConnector / Mono.Addins removed
- [x] RemoteSimulationConnectorModule / Mono.Addins removed
- [x] RemoteUserAccountServicesConnector / Mono.Addins removed
- [x] RemoteXInventoryServicesConnector /Mono.Addins removed

## Service In-Connectors
- [ ] AssetServiceInConnectorModule
- [ ] AuthenticationServiceInConnectorModule
- [ ] GridInfoServiceInConnectorModule
- [ ] HypergridServiceInConnectorModule
- [ ] InventoryServiceInConnectorModule
- [ ] LandServiceInConnectorModule
- [ ] MapImageServiceInConnectorModule
- [ ] NeighbourServiceInConnectorModule
- [ ] SimulationServiceInConnectorModule

## Asset & Inventory Management
- [ ] ArchiverModule
- [ ] InventoryArchiverModule
- [ ] InventoryTransferModule
- [ ] LibraryModule
- [ ] FlotsamAssetCache
- [ ] RegionAssetConnector
- [ ] AssetInfoModule
- [ ] FetchInventory2Module
- [ ] HGInventoryBroker

## Content & Media
- [ ] DynamicTextureModule
- [ ] MaterialsModule
- [ ] MoapModule
- [ ] LoadImageURLModule
- [ ] VectorRenderModule
- [ ] Warp3DImageModule
- [ ] J2KDecoderModule
- [ ] J2KDecoderCommandModule

## Scripting & Automation
- [ ] YEngine
- [ ] ScriptModuleCommsModule
- [ ] WorldCommModule
- [ ] HttpRequestModule
- [ ] JsonStoreModule
- [ ] JsonStoreCommandsModule
- [ ] JsonStoreScriptModule
- [ ] XMLRPCModule
- [ ] XmlRpcRouter
- [ ] XmlRpcGridRouter

## Land & Environment Management
- [ ] TerrainModule
- [ ] VegetationModule
- [ ] TreePopulatorModule
- [ ] WindModule
- [ ] EnvironmentModule
- [ ] DefaultDwellModule

## Economy & Commerce
- [ ] BuySellModule
- [ ] SampleMoneyModule

## Administrative & Commands
- [ ] AccessModule
- [ ] GodsModule
- [ ] GodNamesModule
- [ ] ObjectCommandsModule
- [ ] RegionCommandsModule
- [ ] SceneCommandsModule
- [ ] AnimationsCommandModule (duplicate entries)
- [ ] RestartModule

## Monitoring & Statistics
- [ ] MonitorModule
- [ ] EtcdMonitoringModule
- [x] WebStatsModule also called ViewerStatsModule / Mono.Addins removed
- [x] DataSnapshotManager also called External Data Generator / Mono.Addins removed
- [ ] RegionReadyModule
- [ ] ServerReleaseNotesModule

## Map & Navigation
- [ ] MapImageModule
- [ ] MapImageServiceModule
- [ ] MapSearchModule
- [ ] BasicSearchModule

## Security & Access Control
- [ ] IPBanModule
- [ ] MuteListModule
- [ ] PrimLimitsModule

## Grid & Hypergrid
- [ ] RegionGridServicesConnector
- [ ] GridServiceThrottleModule
- [ ] NeighbourServicesOutConnector

## Special Features
- [ ] NPCModule
- [ ] ConciergeModule
- [ ] CombatModule
- [ ] PresenceModule
- [ ] WorldViewModule
- [ ] CameraOnlyMode

## Development & Examples
- [ ] DAExampleModule
- [ ] DOExampleModule

## UI & Interface
- [ ] DynamicFloater
- [ ] DynamicMenu
- [ ] SpecialUI
- [ ] UrlModule
- [ ] UploadBakedTextureModule
- [ ] UploadObjectAssetModule
- [ ] [[ObjectAdd]]

## Miscellaneous
- [ ] AutoBackupModule
- [ ] SerialiserModule
- [ ] WebSocketEchoModule
- [ ] XBakes.Module
- [ ] XCallingCard
- [ ] EstateModule
- [x] EstateManagementModule
- [x] [[EstateAcessCapModule]]
- [x] [[EstateChangeInfoCapModule]]
- [ ] OfflineIMConnectorModule
- [ ] LindenUDPInfoModule
- [x] [[BetaGridLikeMoneyModule]]

## Connectors
### Local Service Connectors  
  
Purpose: Connect to services running in the same process as the region simulator  
- Services are hosted locally within the region server process  
- Used in Standalone mode deployments  
- Direct in-process communication (no network calls)  
- Lower latency and overhead  
- Simpler deployment but less scalable  
  
Examples:  
- LocalAssetServicesConnector - Assets stored/retrieved locally  
- LocalInventoryServicesConnector - Inventory managed locally  
- LocalUserAccountServicesConnector - User accounts handled locally  
  
### Remote Service Connectors  
  
Purpose: Connect to services running on separate servers via network  
- Services hosted on dedicated Robust servers (OpenSim's service backend)  
- Used in Grid mode deployments  
- Communication over HTTP/HTTPS network protocols  
- Higher latency but better scalability  
- Allows multiple region servers to share centralized services  
  
 Examples:  
- RemoteAssetServicesConnector - Assets retrieved from remote asset server  
- RemoteInventoryServicesConnector - Inventory from remote inventory server  
- RemoteUserAccountServicesConnector - User accounts from remote auth server  
  
 Architecture Comparison  
```mermaid
flowchart TD
    %% Standalone Mode
    subgraph Standalone["Standalone Mode (Local)"]
        direction TB
        RS1[Region Server]
        Sim1[Region Simulator]
        AS1[Asset Service]
        IS1[Inventory Service]
        US1[User Service]
        Etc1[etc.]

        Sim1 --> AS1
        Sim1 --> IS1
        Sim1 --> US1
        Sim1 --> Etc1
    end

    %% Grid Mode
    subgraph Grid["Grid Mode (Remote)"]
        direction TB
        Robust[Robust Server]
        AS2[Asset Service]
        IS2[Inventory Service]
        US2[User Service]
        Etc2[etc.]

        RS2[Region Server]
        Sim2[Region Simulator]

        RS3[Region Server]
        Sim3[Region Simulator]

        Sim2 -.->|Remote Call| AS2
        Sim2 -.->|Remote Call| IS2
        Sim2 -.->|Remote Call| US2

        Sim3 -.->|Remote Call| AS2
        Sim3 -.->|Remote Call| IS2
        Sim3 -.->|Remote Call| US2
    end

    %% Vertical arrangement
    Standalone --> Grid
```

### Configuration Selection  
  
 The choice between local/remote connectors is typically controlled by configuration files:  
 - Standalone.ini - Loads local service connectors (will be eliminated)
 - Grid.ini - Loads remote service connectors  
  
 This explains why akisim is missing both sets of connectors - it would need these modules to properly support both deployment modes that OpenSim offers.


# Latest OpenSim Login

```
22:51:11.427 [1] [INFO  ] OpenSim.Application [OPENSIM MAIN]: configured log4net using default OpenSim.exe.config  
22:51:11.440 [1] [INFO  ] OpenSim.Application [OPENSIM MAIN]: System Locale is en-US  
22:51:11.441 [1] [INFO  ] OpenSim.Application Runtime gave us 16 min worker threads and 1 min IOCP threads  
22:51:11.442 [1] [INFO  ] OpenSim.Application Runtime gave us 32767 max worker threads and 1000 max IOCP threads  
22:51:11.442 [1] [INFO  ] OpenSim.Application Limiting max worker threads to 1000  
22:51:11.442 [1] [INFO  ] OpenSim.Application Threadpool set to 1000 max worker threads and 1000 max IOCP threads  
22:51:11.443 [1] [INFO  ] OpenSim.Application Environment is supported by OpenSimulator.  
22:51:11.443 [1] [INFO  ] OpenSim.Application Default culture changed to English (United States)  
22:51:11.451 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration settings  
22:51:11.452 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/OpenSimDefaults.ini  
22:51:11.466 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/OpenSim.ini  
22:51:11.469 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/config-include/osslDefaultEnable.ini  
22:51:11.471 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/config-include/GridHypergrid.ini  
22:51:11.472 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/config-include/osslEnable.ini  
22:51:11.474 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Reading configuration file /home/akira/opensim/grid/working/bin/config-include/GridCommon.ini  
22:51:11.475 [1] [WARN  ] OpenSim.ConfigurationLoader [CONFIG]: Could not find include file /home/akira/opensim/grid/working/bin/config-include/FlotsamCache.ini  
22:51:11.476 [1] [INFO  ] OpenSim.ConfigurationLoader [CONFIG]: Loading environment variables for Config  
22:51:11.487 [1] [INFO  ] OpenSim.OpenSim Using async_call_method SmartThreadPool  
22:51:11.487 [1] [INFO  ] OpenSim.OpenSim Running GC in workstation mode  
22:51:11.489 [1] [INFO  ] OpenSim.Framework.Servers.BaseOpenSimServer [STARTUP]: Beginning startup processing  
22:51:11.489 [1] [INFO  ] OpenSim.Framework.Servers.BaseOpenSimServer [STARTUP]: version: OpenSim 0.9.3.1 Aki DotnetArriba  
22:51:11.489 [1] [INFO  ] OpenSim.Framework.Servers.BaseOpenSimServer [STARTUP]: Operating system version: Unix 6.16.0.5, .NET platform Unix/DotNet, Runtime 8.0.11  
22:51:11.492 [1] [INFO  ] OpenSim.Framework.Servers.BaseOpenSimServer [STARTUP]: Processor Architecture: X64(le 64bit)  
22:51:11.496 [1] [INFO  ] OpenSim.OpenSim ====================================================================  
22:51:11.496 [1] [INFO  ] OpenSim.OpenSim ========================= STARTING OPENSIM =========================  
22:51:11.496 [1] [INFO  ] OpenSim.OpenSim ====================================================================  
22:51:11.502 [1] [INFO  ] OpenSim.Framework.Console.LocalConsole [LOCAL CONSOLE]: Persistent command line history is Enabled, up to 100 lines from file /home/akira/opensim/grid/working/bin/OpenSimConsoleHistory.txt without timestamps  
22:51:11.502 [1] [INFO  ] OpenSim.Framework.Console.LocalConsole [LOCAL CONSOLE]: Read 1 lines of command line history from file /home/akira/opensim/grid/working/bin/OpenSimConsoleHistory.txt  
22:51:11.505 [1]: [INFO  ] OpenSim.Framework.Servers.ServerBase [SERVER BASE]: Logging started to file /home/akira/opensim/grid/working/bin/log/OpenSim.log  
22:51:11.513 [1]: [INFO  ] OpenSim.Framework.Servers.ServerBase [SERVER BASE]: Stats Logging started to file /home/akira/opensim/grid/working/bin/OpenSimStats.log  
22:51:11.514 [1]: [INFO  ] OpenSim.Framework.Servers.ServerBase [SERVER BASE]: Starting in /home/akira/opensim/grid/working/bin  
22:51:11.515 [1]: [INFO  ] OpenSim.Framework.Servers.ServerBase [SERVER BASE]: OpenSimulator version: OpenSim 0.9.3.1 Aki DotnetArriba  
22:51:11.515 [1]: [INFO  ] OpenSim.Framework.Servers.ServerBase [SERVER BASE]: Operating system version: Unix 6.16.0.5, .NET platform Unix/DotNet, 64-bit  
22:51:11.955 [1]: [INFO  ] OpenSim.Data.MySQL.MySQLEstateStore [REGION DB]: MySql - connecting: Server=127.0.0.1;Port=9306;Database=aki_kosuai;User ID=opensim;Password=***;  
22:51:11.971 [1]: [INFO  ] OpenSim.Framework.Servers.HttpServer.BaseHttpServer Starting HTTP server on port 9021  
22:51:11.988 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Initializing addin manager  
22:51:12.012 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim  
22:51:12.013 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.Framework  
22:51:12.013 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: Robust  
22:51:12.013 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Data  
22:51:12.023 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Loading extension point /OpenSim/Startup  
22:51:12.031 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Trying plugin /OpenSim/Startup/LoadRegions  
22:51:12.032 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.ApplicationPlugins.RegionModulesController  
22:51:12.032 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Trying plugin /OpenSim/Startup/LoadRegions  
22:51:12.033 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.ApplicationPlugins.RemoteController  
22:51:12.033 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Trying plugin /OpenSim/Startup/LoadRegions  
22:51:12.033 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.ApplicationPlugins.LoadRegions  
22:51:12.037 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.POS  
22:51:12.038 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.ubOdeMeshing  
22:51:12.039 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.BasicPhysics  
22:51:12.039 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.Meshing  
22:51:12.039 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.ubOde  
22:51:12.040 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.CoreModules  
22:51:12.049 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: LindenUDP  
22:51:12.049 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.OptionalModules  
22:51:12.051 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Region.PhysicsModule.BulletS  
22:51:12.052 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.Groups  
22:51:12.052 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: LindenCaps  
22:51:12.053 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: OpenSim.OfflineIM  
22:51:12.053 [1]: [INFO  ] OpenSim.Framework.PluginLoader`1 [PLUGINS]: Plugin Loaded: YEngine  
22:51:12.054 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.POS, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.ubOdeMeshing, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.BasicPhysics, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.Meshing, (version 0.9.3.1), loaded 2 modules, 0 shared, 2 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.ubOde, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.CoreModules, (version 0.9.3.1), loaded 113 modules, 74 shared, 39 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin LindenUDP, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.OptionalModules, (version 0.9.3.1), loaded 39 modules, 20 shared, 19 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Region.PhysicsModule.BulletS, (version 0.9.3.1), loaded 2 modules, 0 shared, 2 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.Groups, (version 0.9.3.1), loaded 5 modules, 5 shared, 0 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin LindenCaps, (version 0.9.3.1), loaded 17 modules, 5 shared, 12 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin OpenSim.OfflineIM, (version 0.9.3.1), loaded 1 modules, 1 shared, 0 non-shared 0 unknown  
22:51:12.055 [1]: [INFO  ] OpenSim.ApplicationPlugins.RegionModulesController.RegionModulesControllerPlugin From plugin YEngine, (version 0.9.3.1), loaded 1 modules, 0 shared, 1 non-shared 0 unknown  
22:51:12.056 [1]: [INFO  ] Region.CoreModules.World.Serialiser.SerialiserModule Enabled, using save dir "exports"  
22:51:12.098 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.UserAccounts.RemoteUserAccountServicesConnector [USER CONNECTOR]: Remote users enabled  
22:51:12.100 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Simulation.RemoteSimulationConnectorModule [REMOTE SIMULATION CONNECTOR]: Remote simulation enabled.  
22:51:12.101 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Presence.RemotePresenceServicesConnector [REMOTE PRESENCE CONNECTOR]: Remote presence enabled  
22:51:12.102 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Neighbour.NeighbourServicesOutConnector [NEIGHBOUR CONNECTOR]: Neighbour out connector enabled  
22:51:12.105 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.MapImage.MapImageServiceModule enabled with no refresh and service object OpenSim.Services.Connectors.dll:MapImageServicesConnector  
22:51:12.106 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Land.RemoteLandServicesConnector [LAND CONNECTOR]: Remote Land connector enabled  
22:51:12.111 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Inventory.HGInventoryBroker HG inventory broker enabled with inner connector of type OpenSim.Region.CoreModules.ServiceConnectorsOut.Inventory.RemoteXInventoryServicesConnector  
22:51:12.114 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.GridUser.RemoteGridUserServicesConnector Remote grid user enabled  
22:51:12.123 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Grid.RegionGridServicesConnector enabled in Grid mode  
22:51:12.124 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Avatar.RemoteAvatarServicesConnector [AVATAR CONNECTOR]: Remote avatars enabled  
22:51:12.126 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Authentication.RemoteAuthenticationServicesConnector Remote Authentication enabled  
22:51:12.128 [1]: [INFO  ] OpenSim.Services.Connectors.HGAssetServiceConnector HG asset service enabled  
22:51:12.132 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Asset.RegionAssetConnector [REGIONASSETCONNECTOR]: enabled  
22:51:12.133 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.AgentPreferences.RemoteAgentPreferencesServicesConnector [AGENT PREFERENCES CONNECTOR]: Remote agent preferences enabled  
22:51:12.134 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsIn.Simulation.SimulationServiceInConnectorModule [SIM SERVICE]: SimulationService IN connector enabled  
22:51:12.134 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsIn.Neighbour.NeighbourServiceInConnectorModule [NEIGHBOUR IN CONNECTOR]: NeighbourServiceInConnector enabled  
22:51:12.136 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsIn.Land.LandServiceInConnectorModule [LAND IN CONNECTOR]: LandServiceInConnector enabled  
22:51:12.198 [1]: [INFO  ] OpenSim.Services.InventoryService.LibraryService Loading library control file ./inventory/Libraries.xml  
22:51:12.230 [1]: [INFO  ] OpenSim.Region.CoreModules.Asset.FlotsamAssetCache FlotsamAssetCache enabled  
22:51:12.230 [1]: [INFO  ] OpenSim.Region.CoreModules.Asset.FlotsamAssetCache Cache Directory assetcache  
22:51:12.245 [1]: [INFO  ] OpenSim.Groups.GroupsMessagingModule GroupsMessagingModule enabled with MessageOnlineOnly = True, DebugEnabled = False  
22:51:12.246 [1]: [INFO  ] OpenSim.Groups.GroupsModule Initializing Groups Module V2  
22:51:12.267 [1]: [INFO  ] OpenSim.ApplicationPlugins.RemoteController.RemoteAdminPlugin [RADMIN]: Default avatars not loaded  
22:51:12.269 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.LoadRegionsPlugin [LOADREGIONS]: Load Regions addin being initialised  
22:51:12.270 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.LoadRegionsPlugin [LOAD REGIONS PLUGIN]: Loading region configurations from filesystem  
22:51:12.273 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.RegionLoaderFileSystem [REGION LOADER FILE SYSTEM]: Loading config files from ./Regions  
22:51:12.273 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.RegionLoaderFileSystem [REGION LOADER FILE SYSTEM]: Loading config file ./Regions/KoSuai.ini  
22:51:12.281 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.RegionLoaderFileSystem [REGION LOADER FILE SYSTEM]: Loaded config for region KoPhp  
22:51:12.281 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.LoadRegionsPlugin [LOAD REGIONS PLUGIN]: Loading specific shared modules...  
22:51:12.281 [1]: [INFO  ] OpenSim.ApplicationPlugins.LoadRegions.LoadRegionsPlugin [LOAD REGIONS PLUGIN]: Done.  
22:51:12.347 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Default script engine YEngine  
22:51:12.348 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Region KoPhp, WORLD MAP refresh time set to 0 seconds  
22:51:12.361 [1]: [INFO  ] OpenSim.Framework.TerrainData [TERRAIN DATA] VD2Gzip 106962 bytes input  
22:51:12.368 [1]: [INFO  ] OpenSim.Framework.TerrainData [TERRAIN DATA] VD2Gzip 106962 bytes input  
22:51:12.369 [1]: [INFO  ] OpenSim.OpenSimBase [REGIONMODULES]: Loading Region's modules  
22:51:12.469 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Presence.BasePresenceServiceConnector [BASE PRESENCE SERVICE CONNECTOR]: Enabled for region KoPhp  
22:51:12.472 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.GridUser.RemoteGridUserServicesConnector Enabled remote grid user for region KoPhp  
22:51:12.488 [1]: [INFO  ] Region.CoreModules.Avatar.Chat.ChatModule [CHAT]: Initialized for KoPhp w:10 s:20 S:100  
22:51:12.502 [1]: [INFO  ] OpenSim.Region.CoreModules.WindModule [WIND] Enabled with an update rate of 150 frames.  
22:51:12.509 [1]: [INFO  ] Region.CoreModules.World.LightShare.EnvironmentModule [EnvironmentModule]: Module is enabled.  
22:51:12.512 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Authorization.LocalAuthorizationServicesConnector [AUTHORIZATION CONNECTOR]: Initialise  
22:51:12.512 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Authorization.LocalAuthorizationServicesConnector [AUTHORIZATION CONNECTOR]: Local authorization connector enabled  
22:51:12.518 [1]: [INFO  ] Region.CoreModules.Framework.InventoryAccess.HGInventoryAccessModule [HG INVENTORY ACCESS MODULE]: HGInventoryAccessModule enabled.  
22:51:12.541 [1]: [INFO  ] OpenSim.Region.PhysicsModule.BulletS.ExtendedPhysics [EXTENDED PHYSICS] module is not enabled  
22:51:12.560 [1]: [INFO  ] OpenSim.Region.ScriptEngine.Yengine.Yengine [YEngine]: config enabled=True  
22:51:12.571 [1]: [INFO  ] OpenSim.Region.CoreModules.WindModule [WIND] Found Plugin: ConfigurableWind  
22:51:12.571 [1]: [INFO  ] OpenSim.Region.CoreModules.WindModule [WIND] Found Plugin: SimpleRandomWind  
22:51:12.571 [1]: [INFO  ] OpenSim.Region.CoreModules.WindModule [WIND] SimpleRandomWind plugin found, initializing.  
22:51:12.574 [1]: [INFO  ] Region.CoreModules.World.WorldMap.WorldMapModule JPEG Map location: http://akitest.dyndns.info:9021/index.php?method=regionImage980a9a47fe9b4771aa542389a7deccbc  
22:51:12.582 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule L ... GenericSystemDrawing  
22:51:12.582 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule L ... JPEG  
22:51:12.582 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule L ... LLRAW  
22:51:12.582 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule L ... RAW32  
22:51:12.583 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule E ... ChannelDigger  
22:51:12.583 [1]: [INFO  ] Region.CoreModules.World.Terrain.TerrainModule E ... DefaultTerrainGenerator  
22:51:12.641 [1]: [INFO  ] OpenSim.Region.ClientStack.LindenUDP.LLUDPServer [LLUDPSERVER]: Average Environment.TickCount resolution: 1ms  
22:51:12.642 [1]: [INFO  ] OpenSim.Region.ClientStack.LindenUDP.LLUDPServer [LLUDPSERVER]: Average Util.GetTimeStampMS resolution: 3E-05ms  
Region KoPhp - LOGINS DISABLED DURING INITIALIZATION.  
22:51:12.705 [1]: [INFO  ] OpenSim.Region.PhysicsModule.BulletS.BSScene Selected bullet engine bulletunmanaged -> BulletUnmanaged/  
22:51:12.717 [1]: [INFO  ] OpenSim.Region.PhysicsModule.BulletS.BSScene Linksets implemented with Compound  
22:51:12.722 [1]: [INFO  ] OpenSim.Region.ScriptEngine.Yengine.Yengine [YEngine]: Enabled for region KoPhp  
22:51:12.722 [1]: [INFO  ] OpenSim.Region.ScriptEngine.Yengine.Yengine [YEngine]: 2.000MB stacksize, 1.000MB heapsize  
22:51:12.730 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Neighbour.NeighbourServicesOutConnector [NEIGHBOUR CONNECTOR]: Enabled out neighbours for region KoPhp  
22:51:12.730 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Inventory.HGInventoryBroker Enabled HG inventory for region KoPhp  
22:51:12.731 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Asset.RegionAssetConnector [REGIONASSETCONNECTOR]: active with HG and cache for region KoPhp  
22:51:12.731 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsIn.Simulation.SimulationServiceInConnectorModule [SIM SERVICE]: Starting...  
22:51:12.880 [1]: [INFO  ] Region.CoreModules.ServiceConnectorsOut.Authorization.LocalAuthorizationServicesConnector [AUTHORIZATION CONNECTOR]: Enabled local authorization for region KoPhp  
22:51:12.880 [1]: [INFO  ] Region.CoreModules.Scripting.ScriptModuleComms.ScriptModuleCommsModule Script engine found, module active  
22:51:12.883 [1]: [INFO  ] OpenSim.Region.ClientStack.LindenUDP.LLUDPServer [LLUDPSERVER]: Starting inbound packet processing for the LLUDP server  
22:51:12.884 [1]: [INFO  ] OpenSim.Region.ClientStack.LindenUDP.LLUDPServer [LLUDPSERVER]: Starting outbound packet processing for the LLUDP server  
22:51:12.920 [1]: [INFO  ] OpenSim.Region.ScriptEngine.Yengine.Yengine [YEngine] Hooking up to server events  
22:51:12.924 [1]: [INFO  ] OpenSim.OpenSimBase [SCENE]: Secure permissions loading enabled, modules loaded: DefaultPermissionsModule  
22:51:12.925 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Loading land objects from storage  
22:51:12.969 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Loading objects from datastore  
22:51:12.980 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Loaded 0 objects from the datastore  
22:51:13.130 [1]: [WARN  ] Region.CoreModules.ServiceConnectorsOut.MapImage.MapImageServiceModule [MAP IMAGE SERVICE MODULE]: Unable to upload tile image for KoPhp at 8888-8888: No region at coordinates  
22:51:13.154 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene [SCENE]: Initializing script instances in KoPhp  
22:51:13.154 [1]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene [SCENE]: Initialized 0 script instances in KoPhp  
INITIALIZATION COMPLETE FOR KoPhp - LOGINS ENABLED  
Currently selected region is KoPhp  
22:52:22.485 [.NET TP Worker]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene Region KoPhp told of incoming root agent Akira Sonoda 118f31cd-f8bd-4271-9e7b-5e8be0137ec4 (circuit code 1641838770, IP 46.126.172.25, viewer Cool VL Viewer 1.32.2.57, teleportflags (ViaLogin, Godlike), positi  
on <126.331406, 128.2618, 25.847626>.    
22:52:22.485 [.NET TP Worker]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene CHECKVIEWERALLOWED  
22:52:22.486 [.NET TP Worker]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene CHECKSCENEPRESENCE  
22:52:22.503 [.NET TP Worker]: [INFO  ] OpenSim.Region.Framework.Scenes.Scene KoPhp authorized child agent Akira Sonoda 118f31cd-f8bd-4271-9e7b-5e8be0137ec4 (circuit code 1641838770)  
22:52:22.931 [STP:Util:0]: [INFO  ] OpenSim.Region.Framework.Scenes.ScenePresence SETAPPEARANCE  
22:52:23.015 [STP:Util:0]: [INFO  ] OpenSim.Region.Framework.Scenes.ScenePresence Complete movement of Akira Sonoda into KoPhp <126.331406, 128.2618, 25.847626>  
22:52:23.171 [.NET TP Worker]: [INFO  ] OpenSim.Framework.SynchronousRestFormsRequester [FORMS]: Error receiving response from http://akitest.dyndns.info:9020/agentprefs: Response status code does not indicate success: 404 (Not Found).  
22:52:23.176 [.NET TP Worker]: [INFO  ] OpenSim.Framework.SynchronousRestFormsRequester [FORMS]: Error receiving response from http://akitest.dyndns.info:9020/agentprefs: Response status code does not indicate success: 404 (Not Found).  
22:52:23.220 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.246 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.470 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.471 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.471 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.471 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.471 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:23.472 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:24.268 [.NET TP Worker]: [INFO  ] OpenSim.Framework.SynchronousRestFormsRequester [FORMS]: Error receiving response from http://akitest.dyndns.info:9020/agentprefs: Response status code does not indicate success: 404 (Not Found).  
22:52:24.269 [.NET TP Worker]: [INFO  ] OpenSim.Framework.SynchronousRestFormsRequester [FORMS]: Error receiving response from http://akitest.dyndns.info:9020/agentprefs: Response status code does not indicate success: 404 (Not Found).  
22:52:27.284 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:27.369 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:29.328 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:29.443 [STP:Util:0]: [INFO  ] Region.CoreModules.Avatar.AvatarFactory.AvatarFactoryModule AVATARFACTORY BAKEDTEXTURE  
22:52:37.463 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script BoM Activator for Athena 6 (20200803) 07b83cd3-a7c5-49ab-90a8-60022cc6c592 in prim Athena Petite Bento BoM Mesh Body 6.0 (Sept 11 2020) 85e53050-b723-4c5b-ac64-bd587447b7fe in Ko  
Php  
22:52:37.569 [STP:Util:6]: [INFO  ] Region.ScriptEngine.Shared.Api.OSSL_Api OSSL FUNCTIONS ENABLED  
22:52:37.628 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script body-single-layer v0.3 d8b99ab9-7987-4949-86be-ecdf9c6401c4 in prim Athena Petite Bento BoM Mesh Body 6.0 (Sept 11 2020) 85e53050-b723-4c5b-ac64-bd587447b7fe in KoPhp  
22:52:37.654 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script BOM Activator Petite 10751589-4bdb-4a88-9740-9c537815dad9 in prim Petite_ V10 a56e2f2d-5445-4509-99b8-8f0999e8098a in KoPhp  
22:52:37.859 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script ZHAO-II-core7/29.1 0a7702c1-5361-41eb-989a-1101467d5a7c in prim ZHAO AO !T Girl BENTO 742e9171-4f06-4b20-8852-1261aac80ee7 in KoPhp  
22:52:37.894 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script ZHAO-II-interface7/21.1 9a778954-3220-4838-b18e-8804e3bb5ab0 in prim ZHAO AO !T Girl BENTO 742e9171-4f06-4b20-8852-1261aac80ee7 in KoPhp  
22:52:37.931 [STP:Util:6]: [INFO  ] OpenSim.Region.Framework.Scenes.SceneObjectPartInventory Starting script Set Foot to flatt Athena 4 & 5+ 6 671697df-f26b-4323-9c69-a20f3528aa6c in prim Goth Boots flatt Athena right (right foot) c618f75b-2bf9-4221-80d0-f05a21431b33 in KoPhp

```




# Version 0.9.2.x
## GetRegionRange ( OpenSim.Services.Connectors.GridServicesConnector )

## Estate Manager
### Request God Mode
GodMode kann nicht eingeschaltet werden:

22:01:51.805 [STP:Util:1]: [DEBUG ] Region.CoreModules.Avatar.Gods.GodsModule RequestGodlikePowers(2d26eb0b-18f9-4b5b-a7da-6dcaa94dd70a,1dcbee12-5e3b-425e-a736-227ad9d8d065,00000000-0000-00  
00-0000-000000000000,True)  
22:01:51.806 [STP:Util:1]: [DEBUG ] OpenSim.Region.Framework.Scenes.GodController RequestGodMode - m_viewergodlevel: 0 m_lastLevelToViewer: 0  
22:01:51.806 [STP:Util:1]: [DEBUG ] OpenSim.Region.Framework.Scenes.GodController UpdateGodLevels: m_scenePresence.IsGod False

Pretty stupid solution it was not enabled in OpenSim.ini in [Permissions]


# Version 0.9.3.0
## GetRegionRange ( OpenSim.Services.Connectors.GridServicesConnector )
In this version an empty sequence is returned... lets check what we get back in 0.9.2.x



## Fix Neighbour Issue
Adding Log info to 0.9.2.3 in order to get an idea about the correct Login Sequence.
### Files
#### Namespace: OpenSim.Region.CoreModules.Framework.EntityTransfer
EntityTransferModule.cs
EntityTransferStateMachine.cs
HGEntityTransferModule.cs

#### Namespace: OpenSim.Server.Handlers.Login
LLLoginHandlers.cs
LLLoginServiceInConnector.cs

#### Namespace: OpenSim.Region.Framework.Scenes
Scene.cs





# Testing
Tests:
![[image.png]]

![[image 1.png]]©


Web Links:

Tags ( links ):
[[Akisim]] [[dotnet csharp|c#]]

Status: