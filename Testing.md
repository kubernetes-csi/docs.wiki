This document describes to developers how they can test their CSI clients or drivers.

# Clients
If you are writing a CSI client, like a CO or a side car container, then you can use some of the following methods to test your application.

* _csi-test unit test mock driver_: The csi-test repo provides an automatically generated Golang mock code to be used for unit tests.
* _mock-driver_: This driver can be used as an external service to test your gRPC calls.
* _hostPath driver_: This driver can be used on a single node to tests for mounting and unmounting of storage.

# Drivers