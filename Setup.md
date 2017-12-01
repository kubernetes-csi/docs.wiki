This page shows the user how to setup their Kubernetes cluster enable support for CSI drivers.

## Cluster Requirements
Kubernetes v1.9 must be setup to support the new technologies required to enable CSI integration. To enable this new technology both the feature gate `CSIPersistentVolume=true` and the runtime config `storage.k8s.io/v1alpha1=true` must be set on the Kubernetes API servers.

For example, you can add the following arguments to your API server:

```
--feature-gates=CSIPersistentVolume=true \
--runtime-config=storage.k8s.io/v1alpha1=true
```

Once the system is up, to confirm if the runtime config has taken effect, the following command should return that there are no resources and not return an error:

```bash
$ kubectl get volumeattachments
```

To confirm that the feature gate has taken effect, submit the following fake PersistentVolume specification. If it is accepted, then we can confirm that the feature gate has been set correctly, and you may go ahead and delete it:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
    name: fakepv
spec:
    capacity:
        storage: 1Gi
    accessModes:
        - ReadWriteMany
    csi:
        driver: fake
        volumeHandle: "1"
        readOnly: false
```

## CSI Driver Deployment
Now that Kubernetes has been setup to 