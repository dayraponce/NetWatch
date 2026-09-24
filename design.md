## System Components

### Scanner

The Scanner is responsible for checking IP addresses on the specified network and identifying devices that respond.

### Database Manager

The Database Manager is responsible for connecting to the local SQL database and storing and retrieving persistent device information.

### Device Manager

The Device Manager is responsible for processing detected device information. It determines whether a device is new or previously known and coordinates updates such as hostname and last-seen time.

### Command-Line Interface (CLI)

The CLI is responsible for interacting with the user. It accepts the network to scan, starts the appropriate system operations, and displays scan results in a readable terminal format.

## Design Principles

NetWatch will use a modular architecture with separate components for network scanning, device management, database operations, and user interaction.

This separation of concerns makes the relationships between components easier to understand and prevents unrelated functionality from becoming tightly coupled. Each component has a clearly defined responsibility while contributing to the overall system.

This design should also improve maintainability and testing because individual components can be modified and tested with minimal impact on unrelated parts of the system.

## Source File Structure

The NetWatch MVP will separate major responsibilities across the following Python modules:

* `main.py` will start the application and manage command-line interaction.
* `scanner.py` will contain network scanning functionality.
* `device_manager.py` will process detected devices and coordinate system logic.
* `database_manager.py` will manage SQLite database operations and persistent device data.

This structure reflects the modular architecture defined for the system and keeps networking, data storage, business logic, and user interaction separate.

## Database Design

NetWatch will use a local SQLite relational database to store information about previously detected devices.

### Devices Table

The `devices` table will contain following fields:

| Field | Data Type | Purpose |
|---|---|---|
| `id` | INTEGER | Unique identifier for each database record |
| `ip_address` | TEXT | Most recently detected IP address of the device |
| `mac_address` | TEXT | MAC address of the device when available |
| `hostname` | TEXT | Detected hostname of the device when available |
| `first_seen` | TEXT | Date and time the device was first detected |
| `last_seen` | TEXT | Date and time the device was most recently detected |
| `times_seen` | INTEGER | Number of scans in which the device has been detected |

### SQL Schema

```sql
CREATE TABLE IF NOT EXISTS devices (
    id INTEGER PRIMARY KEY,
    ip_address TEXT,
    mac_address TEXT,
    hostname TEXT,
    first_seen TEXT,
    last_seen TEXT,
    times_seen INTEGER DEFAULT 1
);
```

The `id` field will serve as the primary key and uniquely identify each database record. The IP address will not be used as the permanent identity of a device because devices using DHCP may receive different IP addresses over time.

When a device is detected, NetWatch will first search the database using `SELECT`. If the device is new, NetWatch will create a record using `INSERT`. If the device has previously been detected, NetWatch will use `UPDATE` to update its information, including `last_seen` and `times_seen`.