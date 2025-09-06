
# Groups Module V2
Groups Module V2 is a comprehensive, modern groups system for OpenSimulator that provides advanced group functionality. Here's what makes it special:  
  
## Architecture  
  
 Groups Module V2 has a modular, enterprise-grade architecture with multiple components:  
  
1. Main Module: GroupsModule.cs - The core groups functionality  
2. Messaging Module: GroupsMessagingModule.cs - Handles group chat and notifications  
3. Service Layer: GroupsService.cs - Backend service implementation  
4. Connector Modules: Multiple connection types:  
	- Local: Direct database access (GroupsServiceLocalConnectorModule.cs)  
	- Remote: HTTP/REST API access (GroupsServiceRemoteConnectorModule.cs)  
	- Hypergrid: Cross-grid support (GroupsServiceHGConnectorModule.cs)  
  
## Key Features  
  
## Advanced Group Management  
  
- Full role-based permissions system with granular group powers  
- Officers, Everyone, and custom roles with specific permissions  
- Group notices, invitations, and ejections  
- Group land management and deeding  
- Group identity and media management  
  
## Enterprise Deployment  
  
- Standalone Mode: Single simulator with local database  
- Grid Mode: Distributed architecture with central Robust services  
- Hypergrid Support: Cross-grid group membership and messaging  
- Caching: Built-in remote connector caching for performance  
  
## Database Integration  
  
- Persistent storage in MySQL/SQLite/PostgreSQL  
- Database migrations and versioning  
- Data integrity and consistency  
  
## Configuration  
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

## Comparison with Other Groups Modules  
  
1. Basic GroupsModule (CoreModules)  
  
- Simple, hardcoded "OpenSimulator Testing" group  
- No persistence, no real functionality  
- For testing only  
  
2. XmlRpcGroups GroupsModule (OptionalModules)  
  
- Connects to external PHP/XML-RPC services  
- Requires separate web service (like Flotsam)  
- Limited by external service capabilities  
  
1. Groups Module V2 (Addons.Groups)  
  
- Full-featured, native OpenSim implementation  
- Built-in database persistence  
- Supports all deployment modes  
- Extensive role and permission system  
- Hypergrid support for multi-grid environments  
- Professional-grade caching and performance  
  
## Why Use Groups Module V2  
  
- Most complete: Implements the full Second Life-compatible groups feature set  
- Scalable: Works from single simulators to large grids  
- Reliable: Database-backed with proper error handling  
- Modern: Written for current OpenSimulator architecture  
- Flexible: Multiple connector types for different deployment scenarios  
  
 Groups Module V2 is essentially the "production-ready" groups system that most serious OpenSimulator deployments should use.

# The old "Groups Module" TO BE REMOVED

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

# Flotsam Groups TO BE REMOVED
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

# Web Links:

# Tags ( links ):
[[akisim|AkiSim]]

# Status: