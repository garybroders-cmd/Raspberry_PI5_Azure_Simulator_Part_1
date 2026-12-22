# Raspberry Pi 5 | Azure-Style Load Balancing & Secure VPN Lab

## Project Overview

This project demonstrates how a Raspberry Pi 5 can be used to build a practical, Azure-inspired networking environment using Docker, NGINX, OpenVPN, Portainer and Floci AZ.

The aim was to create a lightweight, self-hosted lab that brings together several key infrastructure concepts, including secure remote access, container networking, HTTP load balancing, backend isolation and Azure API emulation.

The environment runs on a single Raspberry Pi 5, providing a cost-effective platform for hands-on learning, testing and troubleshooting.

## Technologies Used

- **Raspberry Pi 5:** Hosts the complete lab environment.
- **Raspberry Pi OS Lite (64-bit):** Linux operating system.
- **Docker & Docker Compose:** Deploy and manage containerised services.
- **NGINX:** Distributes HTTP traffic across three backend web servers using round-robin load balancing.
- **OpenVPN:** Provides encrypted remote access to the lab.
- **Portainer CE:** Web-based Docker management.
- **Floci AZ:** Emulates selected Azure APIs locally for development and testing.
- **Docker Bridge Networking:** Provides a private application network with controlled access to backend services.

## Architecture

The lab uses a private Docker bridge network (`10.10.20.0/24`) with an NGINX load balancer at `10.10.20.1`.

Three Alpine-based NGINX web servers sit behind the load balancer:

- Web Server 1: `10.10.20.10`
- Web Server 2: `10.10.20.11`
- Web Server 3: `10.10.20.12`

Remote users connect through OpenVPN and access the application using a single virtual IP address (VIP). NGINX distributes incoming requests across the backend servers.

The backend servers are not directly exposed to VPN clients, helping demonstrate network segmentation and controlled application access.

Portainer provides centralised container management, while Floci AZ offers a separate environment for experimenting with Azure-compatible APIs.

## Key Features

- Secure certificate-based VPN connectivity with split tunnelling.
- Round-robin HTTP load balancing across three web servers.
- Basic backend failure detection and traffic redistribution.
- Private Docker networking and backend isolation.
- Container management and monitoring through Portainer.
- Local Azure API emulation using Floci AZ.
- Persistent container storage and automatic restart policies.
- Practical validation of connectivity, failover and service recovery.

## Documentation

The repository includes three supporting documents:

### 1. High-Level Design (HLD)
Explains the overall architecture, design objectives, component relationships, Azure service comparisons and security considerations.

### 2. Low-Level Design (LLD)
Provides the detailed technical design, including IP addressing, network configuration, VPN settings, Docker containers, NGINX load balancing, permitted traffic flows and backup requirements.

### 3. Installation Guide
Provides step-by-step instructions for deploying the environment, configuring each service, testing connectivity, validating failover and troubleshooting common issues.

## What This Lab Demonstrates

This project brings together practical networking, Linux administration, containerisation and security skills in one environment.

It demonstrates how a secure, segmented web application infrastructure can be built and managed without relying on expensive hardware or a live cloud deployment.

Although inspired by Azure networking concepts, the infrastructure runs locally using Docker. Floci AZ provides API emulation rather than deploying actual Azure networking resources.

The lab is intended for learning, experimentation and technical development, not production workloads.

## Future Development

Potential enhancements include:

- HTTPS termination and certificate management.
- Advanced NGINX health checks and monitoring.
- Infrastructure automation using Ansible.
- Centralised logging and performance monitoring.
- CI/CD integration using GitHub Actions.
- Further Azure API and infrastructure-as-code experiments.

---

**Project:** Raspberry Pi 5 Azure-Style Load Balancing Lab  
**Version:** 1.0  
**Documentation:** HLD | LLD | Installation Guide  
**Author:** Gary Broderick