# Short Name

Run a Drupal website on Kubernetes

# Short Description

Leverage the power of Kubernetes to manage a Drupal deployment.

# Offering Type

Cloud

# Introduction

Drupal is a popular free and open source content management system used as the backend for millions of web sites worldwide. This code pattern demonstrates how to break a Drupal site into microservices for speed and resiliency.

# Author

By Matt Langbehn

# Code

* https://github.com/mlangbehn/drupal-on-kubernetes-sample

# Demo

* [![](http://img.youtube.com/vi/fQY8q6CjU68/0.jpg)](https://youtu.be/fQY8q6CjU68)

# Video

* [![](http://img.youtube.com/vi/fQY8q6CjU68/0.jpg)](https://youtu.be/fQY8q6CjU68)

# Overview

In this Code Pattern, we will setup a Drupal site using Kubernetes and Postgres. Drupal is a popular free and open source content management system used as the backend for millions of web sites worldwide. By splitting out the services into containers, we have the ability to leverage the power of Kubernetes.

When the reader has completed this code pattern, they will understand how to:

* Configure an app running multiple containers in Kubernetes
* Run a website hosted via Kubernetes
* Use Kubernetes persistent volumes to maintain configurations between container restarts

# Flow

![](link to architecture.png)

1. User interacts with the Drupal web interface.
2. The Drupal container uses its persistent volume to store website data (but not content).
3. Drupal container connects to PostgreSQL container to access website content.
4. PostgreSQL container uses its persistent volume to store the database contents.

# Included components

* [Kubernetes Cluster](https://console.bluemix.net/docs/containers/container_index.html): Create and manage your own cloud infrastructure and use Kubernetes as your container orchestration engine.
* [PostgreSQL](https://www.postgresql.org/): Sophisticated open-source Object-Relational DBMS supporting almost all SQL constructs.

# Featured technologies

* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.

# Blog

## Blog Title

The popularity of Drupal meets the power of Kubernetes

## Blog Author

Matt Langbehn

## Blog Content

Drupal is one of the most popular content management frameworks available, and Kubernetes is a container orchestration powerhouse. This pattern combines these two free and open source tools to host a provider-agnostic website in the cloud.

Thanks to Kubernetes, keeping up with Drupal's rapid release cycle is easily automatable. This allows simple security patches, and new features as soon as they are made available. With this pattern, it is also possible to modify a deployment to handle autoscaling, and load balancing (if your cluster supports it).

# Links

* **Kubernetes on IBM Cloud**: Deliver your apps with the combined the power of [Kubernetes and Docker on IBM Cloud](https://www.ibm.com/cloud-computing/bluemix/containers)