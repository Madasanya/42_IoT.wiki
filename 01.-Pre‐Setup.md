
# Overall Purpose
This script sets up a complete infrastructure automation stack:

**P1**: Local VM environment with configuration management  
**P2**: Kubernetes CLI tools with local domain routing  
**P3**: Containerization and lightweight Kubernetes development environment  
**BONUS**: Advanced deployment tools (Helm) for complex Kubernetes applications

# P1 Section (Vagrant & Ansible Infrastructure)

**curl**  
_What it is_: Command-line tool for downloading files from the internet  
_Used for_: Downloading various tools and keys throughout the script  

**Vagrant**  
_What it is_: Infrastructure automation tool from HashiCorp  
_Used for_: Creating and managing virtual machine environments (VMs) programmatically, particularly for Part 1 of the project  
_Installation method_: Added HashiCorp's official repository for the latest version  

**VirtualBox**  
_What it is_: Virtualization software  
_Used for_: Running the VMs that Vagrant creates and manages  
_Relationship_: Works together with Vagrant to provide VM instances  

**Ansible**  
_What it is_: Configuration management and IT automation tool
_Used for_: Automating VM setup, configuration, and software installation across machines in Part 1

# P2 Section (Kubernetes CLI & Network Routing)

**kubectl**  
_What it is_: Command-line interface for Kubernetes clusters  
_Used for_: Managing, deploying, and debugging applications on Kubernetes clusters in Part 2  
_Security feature_: Downloads are verified with SHA256 checksums to ensure integrity  
_Shortcut_: Also creates a k alias for faster typing  

**Hosts File Entry (/etc/hosts)**  
_What it is_: Local DNS routing configuration  
_Used for_: Maps domain names to IP addresses for local testing  
_Adds_: 192.168.56.110 app1.com app2.com app3.com - allows accessing applications via domain names instead of IP addresses  

# P3 Section (Docker & Kubernetes Distribution)

**Docker**  
_What it is_: Container platform for packaging and running applications  
_Components installed_:
* docker-ce - Docker community edition core
* docker-ce-cli - Command-line interface
* containerd.io - Container runtime
* docker-buildx-plugin - Extended build capabilities
* docker-compose-plugin - Multi-container orchestration  
_Used for_: Building, running, and managing containerized applications for Part 3  
_User permission_: Adds current user to docker group so you don't need sudo for docker commands  

**K3d**
_What it is_: Lightweight Kubernetes distribution (K3s) in Docker  
_Used for_: Creating full Kubernetes clusters inside Docker containers - useful for testing and development  
_Advantage_: Much lighter weight than full Kubernetes, perfect for local development  

**Argo CD CLI**  
_What it is_: Command-line client for Argo CD (GitOps deployment tool)  
_Used for_: Managing continuous deployment and synchronizing Git repositories with Kubernetes clusters  
_Installation method_: Downloads the latest version from GitHub releases automatically  

# BONUS Section (Package Management)  

**Helm**  
_What it is_: Package manager for Kubernetes (like apt or npm, but for K8s)  
_Used for_: Installing, managing, and upgrading applications and services on Kubernetes clusters  
_Necessity_: Required for installing GitLab in the bonus section
