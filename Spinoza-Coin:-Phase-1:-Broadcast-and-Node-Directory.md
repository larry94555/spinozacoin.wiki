Phase 1 is the foundation for the service.  It focuses on the broadcast protocol and the node directory.  The node directory governs the state of the registered nodes which provides enough information to generate the summary nodes.  All confirmed global messages are saved in the global message block chain.

# Node Directory

All registered nodes are assigned a node id in the node directory. The node directory tracks status, reputation, public key, port, and host.  The state of the node directory is determined by the checkpoint.  It is acceptable that all registered nodes have different node directory states but for a given a checkpoint, all node directories must agree.

The node directory keeps track of checkpoint number and node information for all registered nodes. Any node that has a lower checkpoint than another node is "behind" and needs to update the difference.  

The node directory protocol is trustless.  Any difference is verifiable through the message block.  All changes in the node directory can be derived from syncing up with the global message blockchain.  More details on the global message blockchain are found in the next section.

# Broadcast Protocol

The broadcast protocol is used to support global messages.  These are messages that are broadcast to all registered nodes and which are tracked in the message block chain.

To speed up global messages, messages are broadcast and confirmed through the summary nodes.  These are the nodes that have been up the longest which have a positive reputation.  The summary nodes can change after global message update to the node directory.

Any external node can initiate a broadcast with a registered node.  A registered node that forwards the message to a summary node.  In each case, a receipt is returned that can verify the action.  The external node receives a receipt of all nodes in the current neighborhood that received the message and all nodes in the next neighborhood that received the message.  The node includes the node id.  The external node can use the update_nodes directory to validate the receipt.

The registered node receives a receipt of all nodes in the current neighborhood of summary nodes that received the message and all nodes in the next neighborhood of summary nodes that received the message.  The registered node is expected to validate the receipts and sign its validation.  Any node that does not follow protocol can be reported by the external node.

The summary node that receives the request initiates the broadcast which includes itself as the starting point and a random step.  It then proceeds to broadcast to all summary nodes in the current neighborhood and all summary nodes in the next neighborhood.  It then returns the receipts to the requestor.  If any node is down, the node is reported to all the summary nodes and in the receipt instead of a hash, the value is "down".

To avoid that nodes are skipped, it is expected that all nodes will validate the node that is reported as down.  The requestor node can do the same.  Node are reported as down based on node id.  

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

 