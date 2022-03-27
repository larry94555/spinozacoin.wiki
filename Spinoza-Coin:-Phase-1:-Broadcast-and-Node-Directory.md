Phase 1 is the foundation for the service.  It focuses on the broadcast protocol and the node directory.  The node directory governs the state of the registered nodes which provides enough information to generate the summary nodes.  All confirmed global messages are saved in the global message block chain.

# Supported Message Types

For Phase 1, the following message types are supported:

(1)  Announce Node

A node wishes to join the network as a registered node.  This is a local message.  It does not get broadcast to other nodes.

(2) Uptake Node Directory

A node downloads the node directory dividing up requests across existing registered nodes.  To register, a node must include all nodes up to the current checkpoint minimum threshold.  The checkpoint minimum threshold is less than the number of nodes and changes over time.  All registered nodes must keep up with the checkpoint.  If they do not, they can use the uptake node directory message to resync.  This is a local message.  It does not get broadcast to other nodes.

(3) Register Node

A node registers when it has reached the checkpoint minimum threshold.  A registered node is eligible to become a summary node.  This is a global message.  It is broadcast to all nodes and the node is registered after the global message is confirmed. 

(4) Send Challenge

This is a local message.  It is used to validate a node that wishes to register.  If a node fails the challenge, the global message is not initiated.  The rejection must be transparent and should be verifiable by any other registered node.

(5) Begin Transaction

A transaction is a buy, sell, or contract update.  This is a global message.  It is broadcast to all nodes and the transaction is confirmed after the global message is confirmed.    

(6) Report Node

A report is a global message.  It is broadcast to all nodes to report that a node is down, out of sync, or not following the standard process.  Any node can reject.  If no node rejects, the status of the reported node is updated in all directories.  The node will need to reregister and loses it up time status.  The node directories are updated after the global message confirms.

# Goal of Phase

The goal of this phase is to provide an efficient, validatable broadcast to all nodes.  To speed up transactions which need to go to all registered nodes, a broadcast is confirmed when a select, subset of nodes: the Summary Nodes have confirmed the broadacst.  Registered nodes that are not summary nodes receive updates from the summary nodes which can be validated before accepted.

There is no need for trust in the network.  Summary nodes are not necessarily trusted.  They are given the role of broadcasting confirmed global messages but each of these broadcasts are signed and still need to be validated.

Phase 1 serves as the foundation for transactions, smart contracts, and the application infrastructure which supports self-run applications.  

 