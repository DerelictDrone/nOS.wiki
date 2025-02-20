Adds a networking replacement for rednet.

Provides:

`os.makeRoute(modemside, [name])` a function taking one arg, and one optional arg, returns one value

1. Modem side, or wrapped peripheral of modem
2. Name for this connection, will default to `client_ComputerID`

Returns:

1. Router object

`router:transmit(...)` a function taking a variable number of args
* Args are passed to self.modem.transmit(...)

`router:connectHost(requested_ports, [mobile])` a function taking one arg and one optional arg, returns four values

1. Numeric indexed table of port numbers to request from router
2. Boolean, whether or not to request a data subscription (For wireless connections to router), will require response to keepalives to maintain connection.

Returns:

1. Success or Failure
2. Status message(on success and failure)
3. Numeric indexed table of ports that were accepted
4. Numeric indexed table of ports that were denied(already in use)

On failure, accepted ports in the router are not actually opened, this is just a list of the ports that would've worked

`router:sendUDP(target, outport, retport, payload, [ttl])` a function taking four args and one optional arg

1. Host name of target
2. Port of the host service
3. Port for receiving a response from
4. Table containing your data
5. Number of hops this packet is allowed to go before being discarded.

`router:listen()` a function taking no args

Internal listener that converts `modem_message` events to the requisite `router_[protocol], msg, dist` event if no handler is available in `router.protocol_handlers` or the handler function returns false/nil

`router.listener()` a function taking no args

Wrapper around `router:listen()` for use in parallel or passing to other callers

`router:keepAliveListen()` a function taking no args

Responds to any expected keepalive messages automatically, requires `router.listener()` to be active

`router.keepAliveResponder()` a function taking no args

Wrapper around `router.keepAliveListen` for use in parallel or passing to other callers

`router:keepAliveSend()` a function taking no args

Manages any targets for keepalives, sending keepalive packets to them at `router.keepalive_delay` intervals

`router.keepAliveSender()` a function taking no args

Wrapper around `router:keepAliveSend` for use in parallel or passing to other callers

`router:expectKeepAlivesFrom(netname,identifier)` a function taking two args and returning one value

1. Name of host to expect keepalive packets from
2. String Identifier for this listener

Returns:
1. Final identifier name (one will be generated for you if identifier is not passed)

`router:stopExpectingKeepAlivesFrom(name,identifier)` a function taking two args

1. Name of host to stop expecting keepalive packets from
2. String Identifier for the listener to remove


`router:sendKeepAlivesTo(netname,identifier)` a function taking two args and returning one value

1. Name of host to send keepalive packets to
2. String Identifier for this sender

Returns:
1. Final identifier name (one will be generated for you if identifier is not passed)

`router:stopSendingKeepAlivesTo(name,identifier)` a function taking two args

1. Name of host to stop sending keepalive packets to
2. String Identifier for the sender to remove

`router.tcp:createTCPConnection(target,port,ttl)` a function taking three args and returning two values

1. Hostname of target
2. Port of target
3. Time to live for packets

Returns:
1. Readable pipe
2. Writable pipe

Does not work yet

`router.tcp:listenForTCP(ports)` a function taking one arg

1. Numeric Indexed Table of ports to ask for router

Empty function right now, does nothing