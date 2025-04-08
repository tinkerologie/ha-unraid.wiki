# Docker Container and VM Service Calls for Unraid Integration

This document provides detailed instructions on how to use the Docker container and VM service calls in the Unraid integration for Home Assistant.

## Overview

The Unraid integration for Home Assistant provides service calls that allow you to control Docker containers and virtual machines (VMs) on your Unraid server. These service calls can be used in automations, scripts, or called manually from the Developer Tools in Home Assistant.

## Prerequisites

- Home Assistant with the Unraid integration installed and configured
- Unraid server with Docker and/or VM functionality enabled
- SSH access to the Unraid server (required for the integration)

## Docker Container Service Calls

### Available Docker Container Services

| Service | Description |
|---------|-------------|
| `unraid.docker_pause` | Pause a running Docker container |
| `unraid.docker_resume` | Resume a paused Docker container |
| `unraid.docker_restart` | Restart a Docker container |

### Service Parameters

All Docker container services require the following parameters:

- `entry_id`: The ID of the config entry for the Unraid instance
- `container`: The name of the Docker container to control

### Example Usage

#### Pausing a Docker Container

```yaml
service: unraid.docker_pause
data:
  entry_id: your_entry_id
  container: plex
```

#### Resuming a Docker Container

```yaml
service: unraid.docker_resume
data:
  entry_id: your_entry_id
  container: plex
```

#### Restarting a Docker Container

```yaml
service: unraid.docker_restart
data:
  entry_id: your_entry_id
  container: plex
```

## VM Service Calls

### Available VM Services

| Service | Description |
|---------|-------------|
| `unraid.vm_pause` | Pause a running virtual machine |
| `unraid.vm_resume` | Resume a paused virtual machine |
| `unraid.vm_restart` | Restart a running virtual machine |
| `unraid.vm_hibernate` | Hibernate a running virtual machine (suspend to disk) |
| `unraid.vm_force_stop` | Force stop a virtual machine (equivalent to pulling the power plug) |

### Service Parameters

All VM services require the following parameters:

- `entry_id`: The ID of the config entry for the Unraid instance
- `vm`: The name of the virtual machine to control

### Example Usage

#### Pausing a VM

```yaml
service: unraid.vm_pause
data:
  entry_id: your_entry_id
  vm: Windows10
```

#### Resuming a VM

```yaml
service: unraid.vm_resume
data:
  entry_id: your_entry_id
  vm: Windows10
```

#### Restarting a VM

```yaml
service: unraid.vm_restart
data:
  entry_id: your_entry_id
  vm: Windows10
```

#### Hibernating a VM

```yaml
service: unraid.vm_hibernate
data:
  entry_id: your_entry_id
  vm: Windows10
```

#### Force Stopping a VM

```yaml
service: unraid.vm_force_stop
data:
  entry_id: your_entry_id
  vm: Windows10
```

## Finding Your Entry ID

To find your entry ID:

1. Go to Home Assistant's Developer Tools > States
2. Search for "unraid"
3. Look for an entity related to your Unraid server (e.g., `sensor.unraid_cpu_usage`)
4. The entry ID is part of the entity attributes, usually listed as `config_entry_id`

Alternatively, you can use the following template in your automation to get the entry ID dynamically:

```yaml
{{ device_id('your_unraid_device_id') }}
```

## Using in Automations

### Example: Pause Resource-Intensive Containers During Backup

```yaml
automation:
  alias: "Pause Plex During Backup"
  trigger:
    platform: state
    entity_id: binary_sensor.backup_running
    to: "on"
  action:
    service: unraid.docker_pause
    data:
      entry_id: your_entry_id
      container: plex
```

### Example: Resume Containers After Backup

```yaml
automation:
  alias: "Resume Plex After Backup"
  trigger:
    platform: state
    entity_id: binary_sensor.backup_running
    to: "off"
  action:
    service: unraid.docker_resume
    data:
      entry_id: your_entry_id
      container: plex
```

### Example: Hibernate VMs at Night

```yaml
automation:
  alias: "Hibernate Windows VM at Night"
  trigger:
    platform: time
    at: "23:00:00"
  condition:
    condition: state
    entity_id: switch.unraid_vm_windows10
    state: "on"
  action:
    service: unraid.vm_hibernate
    data:
      entry_id: your_entry_id
      vm: Windows10
```

## Notes and Limitations

- Docker containers must be in the appropriate state for the service call to work:
  - `docker_pause` requires the container to be running
  - `docker_resume` requires the container to be paused
  - `docker_restart` works on running containers

- VMs must be in the appropriate state for the service call to work:
  - `vm_pause` requires the VM to be running
  - `vm_resume` requires the VM to be paused
  - `vm_restart` requires the VM to be running
  - `vm_hibernate` requires the VM to be running
  - `vm_force_stop` works on any VM that is not already shut off

- The service calls will return a success/failure status that can be used in scripts and automations
- Force stopping a VM should be used as a last resort, as it may cause data loss or filesystem corruption

## Troubleshooting

If you encounter issues with the service calls:

1. Check that the container or VM name is correct and exists on your Unraid server
2. Verify that the entry_id is correct
3. Ensure the container or VM is in the appropriate state for the service call
4. Check the Home Assistant logs for error messages
5. Verify that the Unraid server is online and accessible via SSH

## Advanced Usage: Scripting Multiple Actions

You can create scripts that perform multiple actions on containers or VMs:

```yaml
script:
  restart_media_services:
    alias: "Restart Media Services"
    sequence:
      - service: unraid.docker_restart
        data:
          entry_id: your_entry_id
          container: plex
      - delay: 00:00:30
      - service: unraid.docker_restart
        data:
          entry_id: your_entry_id
          container: sonarr
      - delay: 00:00:30
      - service: unraid.docker_restart
        data:
          entry_id: your_entry_id
          container: radarr
```

This script will restart Plex, Sonarr, and Radarr containers with a 30-second delay between each restart.