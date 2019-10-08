**Artifacts**

You and your best friend Shiela decide to battle each other using clay figurines.

In order to do this, you first get your hands on the raw material - clay. In the first attempt, you manage to create a simple one with just a head, hands and legs. You keep it aside because that's the best you've got right now. On your next attempt, you learnt from your first figurine and added a sword as well. You keep that aside as well. On your 3rd attempt, you manage to add a little hat to your figurine. Each of those figurines that you kept aside is an "artifact" that you can use in your super-hero battle. For some reason, in your battle, if your 3rd figurine is destroyed, you can bring out the next best thing you've got (and so on and so forth).

In CI/CD systems, artifacts refer to the output of your build process that you would deploy. This could be a jar, tar or binary. You then deploy these artifacts onto your production servers. If you encounter issues with your current deployed binary, you could revert back to an earlier build artifact and ensure that your system continues to run (albeit with fewer features because it's the output of older code).

***
**Artifactory**

Artifactory is a product by JFrog that serves as a binary repository manager. That said very often one will use an **'artifactory' **as a synonym of the more general binary repository.

The binary repository is a natural extension to the source code repository, in that it will store the outcome of your build process, often denoted as artifacts. Most of the times one would not use the binary repository directly but through a package manager that comes with the chosen technology.

In most cases these will store individual application components that can later be assembled into a full product - thus allowing a build to be broken in smaller chunks, making more efficient use of resources, reducing build times, better tracking of binary debug databases, etc.

***
**HELM**
**Helm** is a package manager for Kubernetes that allows developers and operators to more easily package, configure, and deploy applications and services onto Kubernetes clusters. It's just like YUM, APT or Python's PIP

Helm is an official Kubernetes project and is part of the **Cloud Native Computing Foundation**, a non-profit that supports open source projects in and around the Kubernetes ecosystem.

Helm provides this functionality through the following components:
* A command line tool, helm, which provides the user interface to all Helm functionality.
* A companion server component, tiller, that runs on your Kubernetes cluster, listens for commands from helm, and handles the configuration and deployment of software releases on the cluster.
* The Helm packaging format, called charts.
* An official curated charts repository with prepackaged charts for popular open-source software projects.

***
**Garbage Collection**

The role of the Kubernetes garbage collector is to delete certain objects that once had an owner, but no longer have an owner.

Some Kubernetes objects are owners of other objects. For example, a ReplicaSet is the owner of a set of Pods.