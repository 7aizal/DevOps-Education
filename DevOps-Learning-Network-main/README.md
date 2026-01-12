# DevOps Learning Network Module
Networking Module Summary
This document outlines the core networking concepts covered so far in the module, with a focus on how they apply to DevOps practices.

OSI Model & TCP/IP Model
The OSI (Open Systems Interconnection) model provides a conceptual framework for how data travels from one device to another across a network. It consists of seven layers, each responsible for a specific aspect of communication, from the physical hardware (Layer 1) to user-facing applications (Layer 7).

The TCP/IP model is a simplified, practical version used in real-world networking. It consolidates the OSI layers into four functional layers and focuses on protocols like TCP (reliable, ordered delivery) and UDP (faster, connectionless transfer).

Understanding both models is essential for troubleshooting and designing communication between systems and services.

DNS (Domain Name System)
DNS translates human-readable domain names into IP addresses. This system enables users and services to interact using domains instead of memorizing IPs.

Key topics covered:

DNS hierarchy: Root servers, TLDs (e.g., .com, .org), and authoritative name servers

Recursive vs. authoritative queries

Step-by-step resolution process

Zone files and common record types: A, AAAA, MX, CNAME, TXT

DNS is fundamental in DevOps when configuring infrastructure, managing domains, automating deployments, and troubleshooting network-related issues.

Routing
Routing determines the path data takes from source to destination across networks.

Static routing involves manually defined paths. It's predictable but lacks scalability.

Dynamic routing automatically adjusts to network changes using routing protocols. It’s preferred in environments that require scalability and fault tolerance.

For DevOps, routing knowledge is essential when working with cloud networking, VPNs, microservices, and multi-region deployments.

Subnetting
Subnetting divides a larger network into smaller, manageable subnetworks. This improves network performance, organization, and security.

Key concepts:

Subnet masks

CIDR notation

Calculating number of hosts and subnets

Subnetting is critical for efficient IP allocation, especially in containerized environments, VPC design, and when implementing security policies across infrastructure.

Relevance to DevOps
Understanding these networking fundamentals directly supports:

Scalable infrastructure design

Secure and efficient communication between services

Effective DNS and routing configuration

Troubleshooting and performance optimization

Automation with infrastructure as code

This foundational knowledge is essential for building reliable, secure, and maintainable systems in a DevOps environment.

