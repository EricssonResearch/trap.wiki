Trap is capable of automatic configuration of its transports, by getting a new configuration from the server. This eases configuration, especially for development purposes, while also allowing easier reconfiguration of the ancillary transports. As soon as Trap opens a new transport, it will automatically verify if the client has the latest configuration downloaded. If the client has an outdated configuration (wrong ports, not all transports configured, or other hash mismatch), Trap will update its configuration from the server.
Note that Trap will never update values that have been manually set by the configuration functions (setOption). These are assumed to override Trap's automatic configuration update.

# Example in Action
The following log excerpt will highlight a Trap client that uses automatic configuration. In the example, the following steps occur:

1. The client is initialised using the convenience syntax, with the HTTP transport (first line)
1. The client connects with the HTTP transport. Trap is now available and can be used. (587ms)
1. The server detects that the client is not aware of all transport configurations, and sends new information. (588ms)
1. The client uses this information to connect the WebSocket transport. (591ms)
1. Now, the client has two connected transports, but is configured (by default) to only require one. It will disconnect the one with the lowest priority, in this case HTTP. (599ms)

<pre>
cte = new Trap.ClientEndpoint("http://127.0.0.1:8081");
14:25:48.562 -  TrapEndpoint changing state from Trap.Endpoint.State.CLOSED to Trap.Endpoint.State.OPENING.
14:25:48.565 -  Transport websocket changed state to trap.transport.state.CONNECTING
14:25:48.566 -  WebSocket Transport not properly configured... Unless autoconfigure is enabled (and another transport succeeds) this transport will not be available.
14:25:48.566 -  Transport websocket changed state to trap.transport.state.ERROR
14:25:48.567 -  Cycling transports due to websocket connectivity failure...
14:25:48.567 -  Transport http changed state to trap.transport.state.CONNECTING
14:25:48.568 -  HTTP Transport Opening...
14:25:48.574 -  Transport http changed state to trap.transport.state.CONNECTED
14:25:48.586 -  Transport http changed state to trap.transport.state.AVAILABLE
14:25:48.587 -  TrapEndpoint changing state from Trap.Endpoint.State.OPENING to Trap.Endpoint.State.OPEN.
14:25:48.588 -  Received new configuration from server...
14:25:48.591 -  Transport websocket changed state to trap.transport.state.CONNECTING
14:25:48.591 -  WS Transport Opening
14:25:48.594 -  WS Transport Connected
14:25:48.594 -  Transport websocket changed state to trap.transport.state.CONNECTED
14:25:48.599 -  Transport websocket changed state to trap.transport.state.AVAILABLE
14:25:48.599 -  Disconnecting transport [http] as the max active transports were exceeded. (2 active, 1 max)
14:25:48.600 -  Transport http changed state to trap.transport.state.DISCONNECTING
14:25:48.600 -  Transport http changed state to trap.transport.state.DISCONNECTED
</pre>

# Disabling Automatic Configuration
Automatic configuration is enabled by default, and is recommended to be left enabled, as it can update the configuration of otherwise potentially hardcoded clients. In some circumstances, however, it may be necessary to not allow Trap to perform this, and it can be disabled at object construction time by invoking the constructor with a secondary parameter, a boolean, and setting it to false like so:

## Java
    new ClientTrapEndpoint("http://1.2.3.4:8081/", false);
## JavaScript
    new Trap.ClientEndpoint({config: "http://1.2.3.4:80801/", autoConfigure: false});
