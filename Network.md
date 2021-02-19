# Network

A network connects multiple Network Adapters together, allowing them to send Network Packets to one or more attached Network Adapters.

### Network Packets

When waiting for a network to update, the network reads all queued packets from each attached Network Adapter, and delivers those packets to the Packet queue of every Network Adapter on the network, including the Network Adapter that sent the Network Packet.