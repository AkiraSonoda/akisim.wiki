How RemoteAuthorizationServiceConnector Works  
  
The RemoteAuthorizationServiceConnector is a module that provides authorization services by connecting to a 
remote authorization server rather than handling authorization locally. Here's how it functions:  
  
## Architecture  
  
1. Inherits from AuthorizationServicesConnector - This base class handles the HTTP communication with the remote authorization service  
2. Implements ISharedRegionModule - Makes it a region module that can be shared across multiple regions  
3. Implements IAuthorizationService - Provides the authorization interface for the simulator  
  
## Key Methods  
  
- IsAuthorized(UUID userID, string firstName, string lastName, string regionName, out string message) - The main authorization check method  
- Module lifecycle methods - Initialise(), AddRegion(), RemoveRegion(), etc.  
  
## Configuration  
  
 1. Enable the Module  
  
In your OpenSim.ini file, you need to configure it in the [Modules] section:  
 ``` ini
 [Modules]  
     ; Enable remote authorization service  
     AuthorizationServices = "RemoteAuthorizationServicesConnector"  
```  
2. Configure the Authorization Service  
  
 Add an [AuthorizationService] section to specify the remote server details:  
 ``` ini
 [AuthorizationService]  
     ; URL of the remote authorization service  
     AuthorizationServerURI = "http://your-auth-server.com:8003/authorization"  
  
     ; Optional: Authentication method (if required by your auth server)  
     ; AuthMethod = "password"  
  
     ; Optional: Credentials for connecting to the auth server  
     ; AuthUsername = "your_username"    
     ; AuthPassword = "your_password"  
```
  
3. Factory Loading  
  
  Since we removed Mono.Addins, this module is loaded through the factory system in ModuleFactory.cs. 
  The factory checks the AuthorizationServices configuration parameter and instantiates the appropriate connector.  
  
## Usage Scenarios  
  
### When Authorization is Checked  
  
The authorization service is typically called when:  
- A user tries to enter a region (teleport, login)  
- Cross-region operations need authorization  
- Admin functions require permission checks  
  
### Remote Authorization Server  
  
Your remote authorization server needs to:  
1. Accept HTTP requests at the configured URI  
2. Handle authorization queries with user and region information  
3. Return authorization decisions (allow/deny) with optional messages  
  
### Example Authorization Flow  
  
1. User attempts to enter a region  
2. Region calls IsAuthorized() with user details  
3. RemoteAuthorizationServicesConnector sends HTTP request to remote server  
4. Remote server checks permissions and responds  
5. Region allows or denies access based on response  
  
### Benefits of Remote Authorization  
  
- Centralized control - All authorization decisions in one place  
- Grid-wide policies - Consistent rules across multiple regions/simulators  
- External integration - Can integrate with existing user management systems  
- Scalability - Authorization logic separated from simulator  
  
### Alternative Configuration  
  
If you don't need remote authorization, you can:  
- Leave AuthorizationServices empty or unset for no authorization  
- Use a different authorization module if available  
- Implement custom authorization logic  
  
The key is that the RemoteAuthorizationServicesConnector acts as a bridge between OpenSim's authorization 
interface and your external authorization system, allowing for flexible and centralized access control.

# is a RemoteAuthorizationService in Robust implemented?
Based on my analysis, YES, there is a Remote Authorization Service implemented in Robust, 
but it's not configured by default in the standard Robust configurations. Here's what I found:  
  
## Remote Authorization Service Implementation  
  
### Server Components (Available)  
  
- AuthorizationServerConnector.cs - HTTP server connector for Robust  
- AuthorizationServerPostHandler.cs - HTTP request handler  
- AuthorizationService.cs - Default service implementation  
- AuthorizationServiceBase.cs - Base service class  
  
### Client Connector (Available)  
  
- AuthorizationServicesConnector.cs - HTTP client for regions to connect to Robust  
- RemoteAuthorizationServiceConnector.cs - Region module wrapper  
  
### Current Status  
  
The authorization service components exist but are not enabled by default in the standard Robust configurations.  
How to Enable Authorization Service in Robust  
  
### Add to Robust Configuration  
  
Add this section to your Robust.ini:  
 ``` ini
 [AuthorizationService]  
     ; Enable the Authorization Service connector  
     LocalServiceModule = "OpenSim.Services.AuthorizationService.dll:AuthorizationService"  
  
     ; Port for the authorization service (can share with other services)     
     ; This will be available at http://robust-server:8003/authorization/  
     Port = 8003  
  
  - [ ] Add Authorization Service to ServiceList  
  
 In your Robust.ini, add "AuthorizationService" to the service list:  
  
 [Startup]  
     ; ... other settings ...  
     ServiceConnectors = "8003/OpenSim.Server.Handlers.dll:AssetServiceConnector,8003/OpenSim.Server.Handlers.dll:XInventoryInConnector,8003/OpenSim.Server.Handlers.dll:FreeswitchServerConnector,8003/OpenSim.Server.Handlers.dll:GridServiceConnector,8003/OpenSim.Server.Handlers.dll:Grid  
 InfoServerInConnector,8003/OpenSim.Server.Handlers.dll:AuthenticationServiceConnector,8003/OpenSim.Server.Handlers.dll:OpenIdServerConnector,8003/OpenSim.Server.Handlers.dll:AvatarServiceConnector,8003/OpenSim.Server.Handlers.dll:LLLoginServiceInConnector,8003/OpenSim.Server.Handlers.  
 dll:PresenceServiceConnector,8003/OpenSim.Server.Handlers.dll:UserAccountServiceConnector,8003/OpenSim.Server.Handlers.dll:GridUserServiceConnector,8003/OpenSim.Server.Handlers.dll:FriendsServiceConnector,8003/OpenSim.Server.Handlers.dll:AuthorizationService"  
```  
 
 Or more clearly, add:  
 8003/OpenSim.Server.Handlers.dll:AuthorizationService  
  
### Configure Regions to Use Remote Authorization  
  
In your region's OpenSim.ini:  
``` ini 
 [Modules]  
     AuthorizationServices = "RemoteAuthorizationServicesConnector"  
  
 [AuthorizationService]  
     AuthorizationServerURI = "http://your-robust-server:8003/authorization/"   ``^`^

 Default Authorization Implementation  
  
 The current default AuthorizationService.cs is very simple - it always returns true (allows everyone):  
  
 public bool IsAuthorizedForRegion(string userID, string firstName, string lastName, string regionID, out string message)  
 {  
     message = "Authorized";  
     return true;  // Always allows access  
 }  
``` 

### Customizing Authorization Logic  
  
 To implement real authorization, you would need to:  
  
 - [ ] Extend the AuthorizationService class to add your authorization logic  
 - [ ] Connect to a database to store user permissions/bans  
 - [ ] Implement region-specific rules based on your needs  
 - [ ] Add admin commands for managing authorization  
  
## Why It's Not Enabled by Default  
  
The authorization service isn't enabled in default Robust configurations because:  
- Most small grids don't need centralized authorization  
- The default implementation doesn't do anything useful (always allows)  
- It adds complexity and a potential point of failure  
- Region-level authorization might be sufficient for many use cases  
  
 So while the infrastructure exists, you need to explicitly enable and configure it, 
 and likely customize the authorization logic for your specific needs.



# Web Links:

# Tags ( links ):
[[AkiSim]]

# Status: