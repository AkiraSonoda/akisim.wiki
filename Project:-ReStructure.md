# Project restructure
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
- [x] LLLoginServiceInConnectorModule // This module is used in Standalone only
- [x] ZeroMesher
- [x] BasicPhysics
- [x] POSPhysicsScene
- [x] FreeSwitchVoiceModule
- [x] MessageTransferModule
- [x] OfflineMessageModule in CoreModules is the older V1 module
- [x] IRCBridgeModule  // Does anybody still know what's IRC module was experimental
- [x] IRCStackModule   // d.o. 
- [x] LureModule       // Only for Standalone and Grid Configurations Hypergrid uses the HGLureModule
- [x] GroupsModule     // The old groups Module
- [x] XmlRpcGroups
- [x] XmlRpcGroupsMessaging
- [x] GroupsServiceLocalConnectorModule (only for local and non-hypergrid)
- [x] XmlRpcGroupsServicesConnectorModule
- [x] BasicProfileModule
- [x] LocalAgentPreferencesServicesConnector
- [x] LocalAssetServicesConnector
- [x] LocalAuthenticationServicesConnector
- [x] LocalAvatarServicesConnector
- [x] LocalGridUserServicesConnector
- [x] LocalInventoryServicesConnector
- [x] LocalLandServicesConnector
- [x] LocalMuteListServicesConnector
- [x] LocalPresenceServicesConnector
- [x] LocalSimulationConnectorModule
- [x] LocalUserAccountServicesConnector
- [x] LocalUserProfilesServicesConnector
- [x] AssetServiceInConnectorModule (only required for standalone setups)
- [x] AuthenticationServiceInConnectorModule (only required for standalone setups)
- [x] GridInfoServiceInConnectorModule (only required for standalone setups)
- [x] HypergridServiceInConnectorModule (only required for standalone setups)
- [x] InventoryServiceInConnectorModule (only required for standalone setups)
- [x] MapImageServiceInConnectorModule (only required for standalone setups)
- [x] XmlRpcRouter (only required for standalone setups)


# Modules in Akisim (still incomplete probably)

## Physics Engines - Only BulletSim or ubODE available
Use them together for BulletSim
- [x] [[BSScene]] - Mandatory
- [x] [[Meshmerizer]] - Mandatory
- [x] [[OpenSim.Region.PhysicsModule.BulletS.ExtendedPhysics]] - Optional
- [x] [[PhysicsParameters]] - Optional

Or for ubODE Physics:
- [x] [[ubODEPhysicsScene]] - Mandatory
- [x] [[ubODEMeshmerizer]] - Mandatory


## Communication & Messaging
- [x] [[ChatModule]]
- [x] [[EmailModule]]
- [x] [[VivoxVoiceModule]]
- [x] [[InstantMessageModule]]
- [x] [[MuteListModule]]
- [x] [[PresenceModule]]
- [x] [[HGMessageTransferModule]]
- [x] [[OfflineIMRegionModule]] in OpenSim.Addons.OfflineIM is the newer V2 module


## Friends & Social
- [x] [[FriendsModule]]
- [x] [[FriendsCommandModule]]
- [x] [[HGFriendsModule]]
- [x] [[HGLureModule]]
- [x] [[GesturesModule]]

## Groups System

[[GroupsModules]]

- [x] [[Groups Module V2]]
- [x] [[Groups Messaging Module V2]] 
- [x] [[GroupsServiceHGConnectorModule]]
- [x] [[GroupsServiceRemoteConnectorModule]] GroupsServiceHGConnectorModule depends on it

## User Management & Profiles
- [x] [[UserManagementModule]]
- [x] [[UserProfileModule]]
- [x] [[UserCommandsModule]]
- [x] [[HGUserManagementModule]]
- [x] [[AgentPreferencesModule]] 
- [x] [[AppearanceInfoModule]]
- [x] [[AvatarPickerSearchModule]]

## Service Connectors (Local)
- [x] [[LocalAuthorizationServicesConnector]] / GridHypergrid mode still uses the local authorization connector. Authorization is typically handled locally at the region level for security and performance reasons, even in grid mode. So I should not remove this connector.

## Service Connectors (Remote)
- [x] [[RemoteAgentPreferencesServicesConnector]]
- [x] [[RemoteAuthenticationServicesConnector]]
- [x] [[RemoteAuthorizationServicesConnector]] 
- [x] [[RemoteAvatarServicesConnector]]
- [x] [[RemoteGridUserServicesConnector]]
- [x] [[RemoteLandServicesConnector]]
- [x] [[RemoteMuteListServicesConnector]]
- [x] [[RemotePresenceServicesConnector]]
- [x] [[RemoteSimulationConnectorModule]]
- [x] [[RemoteUserAccountServicesConnector]]
- [x] [[RemoteXInventoryServicesConnector]] 

## Service In-Connectors
- [x] [[LandServiceInConnectorModule]]
- [x] [[NeighbourServiceInConnectorModule]]
- [x] [[SimulationServiceInConnectorModule]]

## Asset & Inventory Management
- [x] [[ArchiverModule]]
- [x] [[InventoryArchiverModule]]
- [x] [[InventoryTransferModule]]
- [x] [[LibraryModule]]
- [x] [[FlotsamAssetCache]]
- [x] [[RegionAssetConnector]]
- [x] [[AssetInfoModule]]
- [x] [[FetchInventory2Module]]
- [x] [[HGInventoryBroker]]

## Content & Media
- [x] [[DynamicTextureModule]]
- [x] [[MaterialsModule]]
- [x] [[MoapModule]]
- [x] [[LoadImageURLModule]]
- [x] [[VectorRenderModule]]
- [x] [[Warp3DImageModule]]
- [x] [[J2KDecoderModule]]
- [x] [[J2KDecoderCommandModule]]

## Scripting & Automation
- [x] [[YEngine]]
- [x] [[ScriptModuleCommsModule]]
- [x] [[WorldCommModule]]
- [x] [[HttpRequestModule]]
- [x] [[JsonStoreModule]]
- [x] [[JsonStoreCommandsModule]]
- [x] [[JsonStoreScriptModule]]
- [x] [[XMLRPCModule]]
- [x] [[XmlRpcGridRouter]]

## Land & Environment Management
- [x] [[TerrainModule]]
- [x] [[VegetationModule]]
- [x] [[TreePopulatorModule]]
- [x] [[WindModule]]
- [x] [[EnvironmentModule]]
- [x] [[DefaultDwellModule]]

## Economy & Commerce
- [x] [[BuySellModule]]
- [x] [[SampleMoneyModule]]

## Administrative & Commands
- [x] [[AccessModule]]
- [x] [[GodsModule]]
- [x] [[GodNamesModule]]
- [x] [[ObjectCommandsModule]]
- [x] [[RegionCommandsModule]]
- [x] [[SceneCommandsModule]]
- [x] [[AnimationsCommandModule]] (duplicate entries)
- [x] [[RestartModule]]

## Monitoring & Statistics
- [x] [[MonitorModule]]
- [x] [[EtcdMonitoringModule]]
- [x] [[WebStatsModule]] also called ViewerStatsModule / Mono.Addins removed
- [x] [[DataSnapshotManager]] also called External Data Generator / Mono.Addins removed
- [x] [[RegionReadyModule]]
- [x] [[ServerReleaseNotesModule]]

## Map & Navigation
- [x] [[MapImageModule]]
- [x] [[MapImageServiceModule]]
- [x] [[MapSearchModule]]
- [x] [[BasicSearchModule]]

## Security & Access Control
- [x] [[IPBanModule]]
- [x] [[PrimLimitsModule]]

## Grid & Hypergrid
- [x] [[RegionGridServicesConnector]]
- [x] [[ServiceThrottleModule]] - also known as GridServiceThrottleModule
- [x] [[NeighbourServicesOutConnector]]

## Special Features
- [x] [[NPCModule]]
- [x] [[ConciergeModule]]
- [x] [[CombatModule]]
- [x] [[WorldViewModule]]
- [x] [[CameraOnlyMode]]

## Development & Examples
- [x] [[DAExampleModule]]
- [x] [[DOExampleModule]]

## UI & Interface
- [x] [[DynamicFloater]]
- [x] [[DynamicMenuModule]]
- [x] [[SpecialUI]]
- [x] [[UrlModule]]
- [x] [[UploadBakedTextureModule]]
- [x] [[UploadObjectAssetModule]]
- [x] [[ObjectAddModule]]  

## Miscellaneous
- [x] [[AutoBackupModule]]
- [x] [[SerialiserModule]]
- [x] [[WebSocketEchoModule]]
- [x] [[XBakes.Module]]
- [x] [[XCallingCard]]
- [x] [[EstateModule]]
- [x] [[EstateManagementModule]]
- [x] [[EstateAcessCapModule]]
- [x] [[EstateChangeInfoCapModule]]
- [x] [[OfflineIMConnectorModule]]
- [x] [[LindenUDPInfoModule]]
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






Web Links:

Tags ( links ):
[[Akisim]] [[dotnet csharp|c#]]

Status: