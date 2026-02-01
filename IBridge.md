## Static methods
* .new(factory: IBridgeFactory, fileName: string, dispatchTick: number?) - Creates a new bridge instance, you should use *IBridgeFactory:CreateBridge* or *IBridgeFactory:GetBridgeForPlayer* instead
* .IsLatestPacket(packetTable: table) -> boolean, returns true if packetTable is a latest packet table
## Instance properties
* Factory: IBridgeFactory - parent factory of that bridge
* FileName: string - file name of this bridge's communication file
* FilePath: string - full path of communication file
* LastDispatchedId: number - id of last dispatched packet
* DispatchThread: thread? - if *:StartDispatchThread()* was called, this is dispatch thread, read only access recommended
* DispatchTick: number - time (in seconds) between *:DispatchCode()* calls, reduces amount of readfile operations
* DispatchActive: boolean - whether dispatch thread is active, read only access recommended
* Stats: table - this bridge's statistics table, shouldn't be used directly
## Instance methods
Note: Keep in mind that SendY functions will do anything only if the host bridge has an active dispatch thread started using *IBridge:StartDispatchThread()*<br/>
Also be sure to make so that :Send functions will be called from one thread, or synchronize it (for example, if two :SendCode get called at the same time, then there're race conditions)
* :SendCode(code: string) -> boolean, executes specified code on bridge's executor instance, returns true if succeeded
* :SendHeartbeat() -> boolean, writes heartbeat packet to communication file, returns true if succeeded, this method is not used yet
* :StartDispatchThread() -> boolean, starts dispatch thread, call this if you want to create a bridge server, returns true if succeeded<br/>
Note: this function yields until dispatch thread successfully dispatches initial code
* :StopDispatchThread() -> nil, stops currently running dispatch thread, if its active<br/>
Note: this function yields until dispatch thread finishes its execution
* :ReadData() -> table, returns current bridge packet
* :GetLastPacketTime() -> number, returns last packet's sendTime (in seconds)
* :WriteDataTable(dataTable: table) -> boolean, writes table to communication file, returns true if succeeded, shouldn't be used: use specific Send methods instead
* :WritePacket(packetType: number, packetBody: string) -> boolean, writes packet to communication file, returns true if succeeded, shouldn't be used: use specific Send methods instead
***
packetType: number - Heartbeat = 0, CodeExecution = 1<br/>
packetBody: string - Empty for heartbeat; code for code execution
***
* :DispatchCode() -> boolean, dispatches current packet if its code execution packet, returns true if succeeded, code is being executed in the same thread as this function
* :CleanUp() -> nil, stops dispatch thread and deletes this bridge's communication file
* :GetDispatchedPacketsCount() -> number, returns number of dispatched by this bridge packets (client bridges have this set to 0)
* :GetSentPacketsCount() -> number, returns number of packets sent by this bridge