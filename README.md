# esp32monitoring

A project to use ESP32 micro-controllers to monitor a network and report using a ssh terminal dashboard and NATS to move results out of the network for public comsumption.

Scheduling

Scheduled tasks are implemented using GO's threads. One thread per device monitored.  Sends SNMP and ping's then waits for reply

Encryption

Post Quantum Encryption is used to inhibit AI from Breaking security

Uses:

SNMP SERVER - https://github.com/slayercat/GoSNMPServer

- Provides smtp services for all devices that support MIBS.  Can be used for control in the TUI if supported, ex:  PDU for power control

NATS - https://github.com/nats-io/nats-server

All messages are in JSON format with individual commands embedded

- For messaging, local nodes on the SNMP SERVERm that can connect to a master server for outside distribution
- Queues
  - NODES - Process local
  - SERVER - Pass errors and status to server by node id

- Nodes Commands
  - ADD - To add A device to monitoring
  - REMOVE - To remove a device from monitoring
  - SNMP - To process SNMP commands to a device

  
