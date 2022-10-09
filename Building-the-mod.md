# Access transformer

The access transformer configuration file is defined in ```src/main/resources/META-INF/accesstransformer.cfg```

# Build pipeline

A build pipeline is implemented using GitHub Actions.
The pipeline consists of these steps:

* **Build of the mod jars**. A client and server version is built of the mod. The server mod contains the additional shadowed 3. party libraries mentioned above.
* **Creation of a container image**. A [container image](https://github.com/athrane/bassebombecraft/wiki/Container-image) is created with a Minecraft server and the server version of the mod. 
* **Test of the mod**. The Docker image is started and the mod is subjected to tests. Currently the only implicit test is that the container can start up without class loading errors.
* **Creation of a release**. A draft GitHub release is created with both the client and server version of the mod.
* **Static code analysis**. SonarCube is used to do an analysis of the source code. The result is published to [SonarCloud](https://sonarcloud.io/dashboard?id=athrane_bassebombecraft).

For more info, the pipeline is implemented in the file:
[build.yml](https://github.com/athrane/bassebombecraft/blob/master/.github/workflows/build.yml)
