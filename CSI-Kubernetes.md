This page describes to CSI driver developers how to deploy their driver onto a Kubernetes 1.9 cluster.

In Kubernetes 1.9 there are three main components that need to communicate with the CSI driver. Those are:

* [external-attacher](https://github.com/kubernetes-csi/external-attacher): Sidecar container that watches Kubernetes VolumeAttachment objects and triggers ControllerPublish and ControllerUnpublish operations against a CSI endpoint.
* [external-provisioner](https://github.com/kubernetes-csi/external-provisioner): Sidecar container that watches Kubernetes PersistentVolumeClaim objects and triggers CreateVolume and DeleteVolume operations against a CSI endpoint.
* [driver-registrar](https://github.com/kubernetes-csi/driver-registrar): Sidecar container that registers the CSI driver with kubelet, and adds the drivers custom NodeId to a label on the Kubernetes Node API Object




For more information, please read [_CSI Volume Plugins in Kubernetes Design Doc_](https://github.com/kubernetes/community/blob/master/contributors/design-proposals/storage/container-storage-interface.md).