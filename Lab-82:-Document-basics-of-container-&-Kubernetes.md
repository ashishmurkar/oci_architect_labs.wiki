# Containers and Kubernetes Basics 

## Objective

Learn the fundamentals of:

> Containers

> Docker

> Kubernetes (K8s)

> Oracle Kubernetes Engine (OKE)

## 1. What is a Container?

A container is a lightweight package that contains everything an application needs to run.

It includes:

> Application code

> Runtime

> Libraries

> Dependencies

> Configuration files

**Benefits**

> Lightweight

> Portable

> Fast startup

> Consistent across environments

> Efficient resource utilization

Example

Without a container:

> Application works on developer laptop.

> Fails on production server due to dependency mismatch.

With a container:

Same application runs consistently everywhere.

## What is Docker?

Docker is a container platform used to:

> Build containers

> Run containers

> Package applications

> Share applications

> Docker Components

> Docker Image

**Blueprint of a container.**

Example:

Ubuntu Image

**Docker Container**

> Running instance of an image.

**Docker Registry**

> Stores Docker images.

Examples

Docker Hub
Oracle Container Registry

## Why Kubernetes?

Managing one or two containers is easy.

Managing hundreds of containers manually is difficult.

**Challenges:**

> Container crashes

> High traffic

> Load balancing

> Updates

> Scaling

> Solution:

> Kubernetes

## What is Kubernetes?

Kubernetes (K8s) is a Container Orchestration Platform.

It automates:

> Deployment

> Scaling

> Load Balancing

> Self-Healing

> Rolling Updates

## Kubernetes Components

**Pod**

Smallest deployable unit.

Contains one or more containers.

**Node**

A Virtual Machine or Physical Server.

Runs Pods.

**Cluster**

Collection of worker nodes.

Deployment

Manages Pods.

**Responsibilities:**

> Creates Pods

> Recreates failed Pods

> Scaling

> Rolling Updates

> Service

Provides a stable IP and DNS.

Even if Pod IP changes,

Service IP remains constant.

## Kubernetes Self-Healing

Example

Pod 1

↓

Crashes

↓

Deployment detects failure

↓

Creates new Pod automatically

## Kubernetes Scaling

Increase replicas

## Rolling Updates

Application Version

Version 1

↓

Version 2

Pods are updated one by one.

No downtime.

## Oracle Kubernetes Engine (OKE)

Oracle Kubernetes Engine is Oracle Cloud Infrastructure's managed Kubernetes service.

Architecture

VCN

↓

OKE Cluster

↓

Worker Nodes

↓

Pods

↓

Load Balancer

↓

Users

**Benefits**

> Managed Control Plane

> Automatic upgrades

> High Availability

> OCI IAM integration

> OCI Load Balancer integration

> OCI Block Volume integration