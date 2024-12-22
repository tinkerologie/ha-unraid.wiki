# Docker Container Insights

This guide explains how to use the Docker Insights feature on your Unraid server through Home Assistant.

# Requirements

Follow these steps first before enabling the Docker Insights feature otherwise it wont work.

1. Go to UNRAID APPS tab and search for dockersocket container and install on your UNRAID server.

![Screenshot 2024-12-23 at 8 35 14 am](https://github.com/user-attachments/assets/b2d4c5f0-3f5b-4c6d-89fa-8a392ace9d24)

2. Configure dockersocket container network settings to use host network and leave other settings as-is

![Screenshot 2024-12-23 at 8 38 30 am](https://github.com/user-attachments/assets/5517e200-2ca6-45bf-b881-02d9708e18f2)

3. Go to UNRAID Integration, Configure and enable the Docker Insights feature.

Once enabled the docker insights will initialise and depending on your system and network takes about a minute to create a new device called Unraid Docker. This contains all the diagnostic entities for the containers.

## What is monitored

| Attributes                        | Description                     | Unit  |
| --------------------------------- | ------------------------------- | ----- |
| version                           | Docker version                  | -     |
| containers_total                  | Total number of containers      | -     |
| containers_running                | Number of running containers    | -     |
| containers_paused                 | Number of paused containers     | -     |
| containers_stopped                | Number of stopped containers    | -     |
| containers_cpu_percentage         | CPU Usage. The CPU usage depends on the number of CPU cores, e.g. if you have 8 cores, this value can have a maximum of 800% | %     |
| containers_1cpu_percentage        | CPU Usage, between 0-100%       | %     |
| containers_memory                 | Memory usage                    | MB    |
| containers_memory_percentage      | Memory usage                    | %     |
| images                            | Number of images                | -     |
| state                             | Container state. This is created, restarting, running, removing, paused, exited or dead  | -     |
| status                            | Container status. E.g. Up 13 days, Up 5 hours, Exited (0) 11 hours ago | -     |
| health                            | Container health if available   | -     |
| uptime                            | Container start time            | -     |
| image                             | Container image                 | -     |
| cpu_percentage                    | CPU usage. The CPU usage depends on the number of CPU cores, e.g. if you have 8 cores, this value can have a maximum of 800% | %     |
| 1cpu_percentage                   | CPU Usage, between 0-100%       | %     |
| memory                            | Memory usage                    | MB    |
| memory_percentage                 | Memory usage                    | %     |
| network_speed_up                  | Network speed upstream          | kB/s  |
| network_speed_down                | Network speed downstream        | kB/s  |
| network_total_up                  | Network total upstream          | MB    |
| network_total_down                | Network total downstream        | MB    |

## Issues

1. HA Logs will show connection not closed or could not close connection. This is dockersocket connections opening and closing all the time and messes around with Docker Insights feature.