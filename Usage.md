There are two main models of how to use storage in Kubernetes and CSI drivers may support one or both models. These models include either the usage of pre-provisioned volumes or dynamic provisioned volumes. Please check the documentation of your specific driver for more information.

### Pre-provisioned volumes
Pre-provisioned drivers work just as they did before, where the administrator would create a [_PersistentVolume_](https://kubernetes.io/docs/concepts/storage/persistent-volumes) specification which would describe the volume to be used. The PersistentVolume specification would need to be setup according to your driver, the difference here is that there is a new section called _csi_ which needs to be setup accordingly. Please see [Kubernetes Documentation on CSI Volumes](https://deploy-preview-6504--kubernetes-io-vnext-staging.netlify.com/docs/concepts/storage/volumes/#csi) _TODO: This link needs to be updated to the real kubernetes documentation, not the one from the PR_.

### Dynamic Provisioning
To setup the system for dynamic provisioning, the administrator needs to setup a [_StorageClass_](https://kubernetes.io/docs/concepts/storage/storage-classes) pointing to the CSI driver’s external-provisioner and specifying any parameters required by the driver. Here are a few examples:



