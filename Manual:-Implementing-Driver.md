## How to build platform driver?
The Graphalytics benchmark suite consists of several Git repositories: the core repository (`graphalytics`) and one additional repository per supported graph-processing platform (`graphalytics-platform-${name}`). To build Graphalytics, you must clone the core repository and the platform repositories of any platforms you intend to benchmark.

 1. Run `mvn install` once in the core repository to install the Graphalytics core to a local Maven repository.
 2. Run `mvn package` in the platform repository to create a binary of the platform extension and a distributable archive ("Graphalytics distribution").

After building the benchmark, the created archive is available in the root of the platform repository. This archive should be extracted on the machine controlling the benchmark process. Configuring and executing the benchmark will be done in the extracted directory.
