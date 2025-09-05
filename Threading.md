# About
## .NET TP Worker
The ".NET TP Worker" threads are created by the .NET runtime's ThreadPool when Task.Run() is called. In the Akisim codebase, this occurs in three main locations:  
  
 1. OpenSimUDPBase.cs:251 - UDP packet reception  
   - Task.Run(AsyncBeginReceive).ConfigureAwait(false);  
   - Used for handling incoming UDP packets for the virtual world communication  
 2. HttpListener.cs:204 - HTTP server accept loop  
   - Task.Run(AcceptLoop).ConfigureAwait(false);  
   - Handles incoming HTTP connections for the web server  
 3. HttpClientContext.cs:212 - HTTP client receive loop  
   - Task.Run(ReceiveLoop).ConfigureAwait(false);  
   - Manages HTTP client connections and data reception  
  
 These Task.Run() calls queue work to the .NET ThreadPool, which creates threads with names like ".NET TP Worker" (where "TP" stands for ThreadPool). The .NET runtime manages these worker threads automatically for executing asynchronous operations.


# Web Links:

# Tags ( links ):
[[AkiSim]]
# Status: