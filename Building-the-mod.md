# Access transformer

The access transformer configuration file is defined in ```src/main/resources/META-INF/accesstransformer.cfg```

# Build pipeline

A build pipeline is implemented using GitHub Actions.
The pipeline consists of these steps:

* **Build of the mod jars**. A client and server version is built of the mod. The server mod contains the additional shadowed 3. party libraries mentioned above.
* **Creation of a release**. A draft GitHub release is created when code is commited into the main branch.

For more info, the pipeline is implemented in the file:
[build.yml](https://github.com/athrane/monomagic/blob/3b5988a80e1801f9216c189c5b4a06799196c694/.github/workflows/build.yml)
