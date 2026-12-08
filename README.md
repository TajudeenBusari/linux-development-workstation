# Linux Development Workstation

A practical, step-by-step guide to installing Ubuntu alongside Windows 11 and configuring a Linux workstation for software engineering, microservices, test automation and DevOps.

## Overview

This repository documents a working dual-boot installation and the progressive setup of a Linux development environment. Each section contains commands, configuration instructions and verification steps.

## Tested environment

| Component | Specification |
| --- | --- |
| Laptop | Lenovo |
| Processor | Intel Core i5-8350 series, 4 cores / 8 threads |
| Memory | 32 GB RAM |
| Storage | 1 TB SSD |
| Firmware | UEFI |
| Partition scheme | GPT |
| Operating systems | Windows 11 and Ubuntu 26.04.1 LTS |
| Boot configuration | Dual boot |

Both operating systems have been successfully booted after installation.

## Documentation and roadmap

| No. | Guide | Status |
| --- | --- | --- |
| 01 | [Ubuntu and Windows dual boot](01-dual-boot/README.md) | Completed |
| 02 | [Ubuntu configuration](02-ubuntu-configuration/README.md) | Completed |
| 03 | [Git and GitHub](03-git-and-github/README.md) | Completed |
| 04 | [Docker and Docker Compose](04-docker-and-docker-compose/README.md) | Completed |
| 05 | [Development IDEs](05-development-ide/README.md) | Planned |
| 06 | [.NET development](06-dotnet-development/README.md) | Planned |
| 07 | [Java development](07-java-development/README.md) | Planned |
| 08 | [Python development](08-python-development/README.md) | Planned |
| 09 | [Kubernetes](09-kubernetes/README.md) | Planned |
| 10 | [Observability](10-observability/README.md) | Planned |

## Development objectives

- Run Docker Engine and Docker Compose natively on Linux.
- Develop Java and Spring Boot applications.
- Develop C# and ASP.NET Core applications.
- Automate API and integration testing with Python, Pytest, Robot Framework and Testcontainers.
- Work with PostgreSQL, MongoDB, Redis, Kafka and RabbitMQ.
- Explore Kubernetes, Helm, Prometheus, Grafana, Loki and Jaeger.
- Maintain secure GitHub access using SSH authentication.

## Prerequisites and safety

Before following the dual-boot guide, back up important files, verify the target disk and partition layout, and check encryption and firmware settings. Hardware configurations and Ubuntu installer screens may differ from the tested environment.

Never commit passwords, private SSH keys, access tokens or other secrets to this repository.

## Project status

This is a living documentation project. Planned sections will be updated as their installations and configurations are completed and verified.

## Author

Tajudeen Busari
