# ``pfcon`` overview

## Abstract

`pfcon` is a coordinator/controller service for ``pman``.


## Flags

* `--ip=X.X.X.X`
   
   The IP of this service (i.e. the host on which the service is running). `pfioh` will self-discover this if not specified. To limit communication only from `localhost` set this to `localhost`.

* `--port=5055`

   The port on which to run. Defaults to `5055`.

* `--storeBase <storagePath>`
   A file system location in the network space accessible to ``pfcon`` that is used to unpack received files and also store results of processing.
