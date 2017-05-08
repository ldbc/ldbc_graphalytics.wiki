To benchmark a graph-processing platform with Graphalytics, go through the following steps:

 1. Obtain the platform driver (platform-specific).
 2. Download the benchmark resources.
 3. Verify the necessary prerequisites (platform-specific).
 4. Adjust the benchmark configurations (platform-specific).
 5. Test the benchmark execution.
 6. Execute the benchmark.
 7. Examine the benchmark report.

Note that Step 1, 3, and 4 are platform-specific: follow also the detailed instructions in the README file of each platform.

## 1. Obtaining the platform driver of a specific platform (platform-specific)
There are three possible ways to obtain a platform driver: 

 1. **Download the (prebuild) Graphalytics platform driver**: Graphalytics maintains a list of (prebuilt) platform drivers distribution that are publicly available, which can be downloaded from our website.
  - (TODO: upload stable releases.)
  - (TODO: provide a url pointing to the repository page.)

 2. **Build the platform drivers from the source code**: Find in our website the corresponding Github repositories to build from the source code. See also [[Build Management|Documentation:-Build Management]] for more details.

 3. **Develop a platform driver for a new platform**: Graphalytics can be easily extended by developing platform drivers for platforms that are not yet supported. See [[Implementing Driver|Tutorial:-Implementing Driver]] for more details.

## 2. Download the benchmark resources.
To execute the benchmark, necessary benchmark resources must be available in the cluster environment:
 1. **Input datasets**: real-world and synthetic graphs selected for the benchmark.
 2. **Validation datasets**: reference outputs cross-validated by multiple platforms.

Download from our website the required benchmark resources into your cluster environment.
 - (TODO: create specific url pointing to the dataset webpage.)

## 3. Verify the necessary prerequisites (platform-specific).
Large-scale graph-processing platforms are usually complex distributed or parallel systems, which might require various platform-specific dependencies. Follow the detailed instructions in the README file of each platform to configure the cluster environment properly.

## 4. Adjust the benchmark configurations (platform-specific).
The Graphalytics distribution includes a `config-template` directory containing (template) configuration files for the Graphalytics core and the platform extension. Before editing any configuration files, it is recommended to create a copy of the `config-template` directory and name it `config`.


### Benchmark configuration
You can specify in the Graphalytics configuration a subset of graphs and algorithms to run. By default, all algorithms are run on all the available graphs. This can be changed by creating a "run" properties file in `config/runs/`. See `config/runs/example.properties` for an example. A particular run can be selected by editing `config/benchmark.properties` and including a different file from the `runs` subdirectory.

### Data configuration
Large-scale graph dataset can take enormous data storage. Place the downloaded dataset in the proper storage device.

```
graphs.root-directory = /local/graphs/
(TODO): graphs.input-directory: input graphs datasets (dataset.v and dataset.e).
(TODO): graphs.cache-directory: formatted graph datasets (with only essential edge properties).
(TODO): graphs.intermediate-directory: converted graph datasets (with platform-specific format).
(TODO): graphs.output-directory = output graph datasets (results of executing algorithms).
(TODO): graphs.validation-directory = validation graph datasets (reference outputs).
```

See [[Benchmark Process|Documentation:Benchmark-Process]] for detailed description of the graph data lifecycle in Graphalytics.

### System configuration
The performance of the system-under-test (platform + environment) can be greatly impacted by proper tuning and optimization. Follow the detailed instructions in the README file of each platform driver to fine-tune the system configuration.

## 5. Test the benchmark execution.
Executing the benchmark can be a very time-consuming process. To verify that Step 2 (verify the necessary prerequisites) and Step 3 (adjust the benchmark configurations) are properly done, the benchmark suite provides an optional `test` benchmark which executes 6 core algorithms on 2 very small graph datasets, example-directed and example-undirected. Configuration errors are more likely to be caught before the actual benchmark starts.


## 6. Execute the benchmark
Run `sh/benchmark.sh` to execute the benchmark. The benchmark suite:

 1. summarizes the targeted benchmark execution.
 2. submits a list of benchmark jobs to the platform.  
 3. generates the benchmark report.

See [[Benchmark Lifecyle|Documentation:Benchmark-Lifecyle]] for detailed description of the benchmark lifecycle.

## 7. Examine the benchmark report
After the benchmark is completed (successfully), the report for each benchmark can be found in the `report` directory. Each report contains the following elements:

 - `report.htm` and `html` directory: the (human-readable) HTML report summarizing the benchmark results.
 - `json` directory: the (machine-readable) data archive of the benchmark results.
 - `archive` directory (optional): performance archives of each platform run for finer-grained analysis.

To submit your benchmark result, see [[Submitting Results|Tutorial:-Submitting-Result]] fore more detailed instructions.