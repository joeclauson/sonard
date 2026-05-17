### Description
Poor Man's Resilience. How far can I take a single binary to never fail? Let's see!

Oh, and this service ingested data from an AIS stream, allowing for real-time monitoring of vessels.

### To Do
* Actor Model foundation
* Replayable, replicated WAL
* Gossip Protocol
* Self-replication, if standby node doesn't exist
* Backed by SQLite

The service will have a Main and Standby Node. There will be actors for self-monitoring and monitoring each-other (so if the main goes down, Standby becomes main and replicates). 
