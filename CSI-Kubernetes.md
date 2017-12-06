This page describes to CSI driver developers how to deploy their driver onto a Kubernetes 1.9 cluster.

## Overview
In Kubernetes 1.9 there are three main components that need to communicate with the CSI driver. Those are:

* [external-attacher](https://github.com/kubernetes-csi/external-attacher): Sidecar container that watches Kubernetes _VolumeAttachment_ objects and triggers CSI _ControllerPublish_ and _ControllerUnpublish_ operations against a driver endpoint.
* [external-provisioner](https://github.com/kubernetes-csi/external-provisioner): Sidecar container that watches Kubernetes _PersistentVolumeClaim_ objects and triggers CSI _CreateVolume_ and _DeleteVolume_ operations against a driver endpoint.
* [driver-registrar](https://github.com/kubernetes-csi/driver-registrar): Sidecar container that registers the CSI driver with kubelet, and adds the drivers custom NodeId to a label on the Kubernetes Node API Object. It does this by communicating with the _Identity_ service on the CSI driver and also calling the CSI _GetNodeId_ operation.

The following image shows the workflow between each of these components:

**TBD**

## Deploying


## More information
For more information, please read [_CSI Volume Plugins in Kubernetes Design Doc_](https://github.com/kubernetes/community/blob/master/contributors/design-proposals/storage/container-storage-interface.md).