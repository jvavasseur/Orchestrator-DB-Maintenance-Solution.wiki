#Download Orchestrator Database Maintenance Solution

All **Cleanup** and **Archive** objects can be downloaded separatly or together from the [Orchestrator-DB-Maintenance](../tree/master/Orchestrator-DB-Maintenance) folder.

## Maintenance Solution

#### All Cleanup & Archive objects

> coming soon...

#### Cleanup Only
> [Orchestrator-DB-Maintenance_Cleanup-All.sql](../tree/master/Orchestrator-DB-Maintenance/Orchestrator-DB-Maintenance_Cleanup-All.sql)

#### Archive Only

> coming soon...

## Individual Cleanup Scripts

Individual **Cleanup** scripts for each Orchestrator functionality are also available.

### Logs Table

> [Cleanup-Logs.sql](/Orchestrator-DB-Maintenance/Orchestrator-DB-Maintenance_Cleanup-Logs.sql) 
  

### Notifications Table

> [Cleanup-Notifications-Logs.sql](/Orchestrator-DB-Maintenance/Orchestrator-DB-Maintenance_Cleanup-Notifications.sql) 

### Queues Tables

> Coming soon...

## Individual Cleanup Scripts

Individual **Archive** scripts for each Orchestrator functionality are also available.

### Logs Table

> Coming soon...

### Notifications Table

> Coming soon...

### Queues Table

> Coming soon...

## Other Scripts

Some extra objects are mandatory or optional. These objects are always included in full or individual scripts and cannot be downloaded separatly.

The `[Maintenance]` schema is mandatory when using any **Cleanup** or **Archive** Stored Procedures.

When messages are recorded, these objects are also required: 

* `[Maintenance].[Runs]` and `[Mainteance].[Messages]` tables
* `[Mainteance].[AddRunMessage]` and `[Mainteance].[DeleteRuns]` Stored Procedures

## _src folder
Scripts from the `_src` folder should not be used unless you are contributing to the project. 

Up-to-date files in the Download section are always re-created when files in the `_src` folder are updated and succesfully commited.

> **Contributing:** If you wish to contribute, read the Contributing guidelines...
