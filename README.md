# TTree vs RNTuple on a University HPC Cluster

A distributed I/O performance study of ROOT's two columnar storage formats, with live JSROOT monitoring.

> **Status: planning.** There is no benchmark code and there are no results here yet. This README describes what we intend to build.

## Why

[ROOT](https://root.cern) stores most of the data produced by particle physics experiments. Its long-standing format, TTree, is being replaced by RNTuple, which is designed for the data volumes expected from the High-Luminosity LHC.

Most published RNTuple tests were run on CERN's own systems. Many universities instead have small clusters where many users share one network filesystem. This project asks how much of RNTuple's advantage remains on that kind of hardware, and whether storage, network or CPU time spent on decompression becomes the bottleneck as nodes are added.

## Goals

- Build a repeatable benchmark suite that compares TTree and RNTuple using the same data and the same analysis.
- Measure both formats on the Kathmandu University (KU) HPC cluster, from one node to several.
- Build a live monitoring page with JSROOT that shows each worker's speed and progress.
- Share the results, and any problems found in ROOT, with the ROOT developers.

## Approach

1. **Data:** convert public CMS Open Data into TTree and RNTuple files holding the same events. The planned starting point is the [2016 DoubleMuon NanoAOD dataset](https://doi.org/10.7483/OPENDATA.CMS.UZD7.Z50M), with about 49 million events in roughly 43 GB.
2. **Analysis:** run one fixed RDataFrame task, such as a dimuon mass histogram, with lighter and heavier versions that read fewer or more columns.
3. **Scaling:** start on one node, then use distributed RDataFrame with Dask on two to four nodes.
4. **Monitoring:** each worker sends progress messages to a ROOT `THttpServer`, viewed in a browser through an SSH tunnel.

### Benchmark settings

| Setting | Values to test |
| --- | --- |
| File format | TTree, RNTuple |
| Compression | zstd, lz4, zlib, none |
| Columns read | Few, many |
| Workers | 1, 2, 4, 8 and more, as the cluster allows |
| Nodes | 1, 2, 4, or as many as available |
| Storage | Shared network filesystem, node-local disk |

Each test will be repeated, and we will report the average and spread. Every run records total time, events per second, data read, file size, CPU time and memory use, saved as CSV.

## Setup

[`environment.yml`](environment.yml) is a first draft of the software environment. It has not been tested on the cluster yet. ROOT's conda packages support Linux and macOS; on Windows, use WSL.

```bash
conda env create -f environment.yml
conda activate ttree-vs-rntuple
```

## Roadmap

- [ ] Cluster access and software setup
- [ ] Data preparation and format conversion
- [ ] Single-node benchmark suite
- [ ] JSROOT live monitoring
- [ ] Distributed benchmarks with Dask
- [ ] Result analysis
- [ ] Final report

## References

- Blomer et al. (2024). [ROOT's RNTuple I/O subsystem: The path to production](https://doi.org/10.1051/epjconf/202429506020)
- Lopez-Gomez and Blomer (2023). [RNTuple performance: Status and outlook](https://doi.org/10.1088/1742-6596/2438/1/012118)
- Padulano et al. (2023). [Leveraging state-of-the-art engines for large-scale data analysis in high energy physics](https://doi.org/10.1007/s10723-023-09645-2)
- Piparo et al. (2019). [RDataFrame: Easy parallel ROOT analysis at 100 threads](https://doi.org/10.1051/epjconf/201921406029)
- Bellenot and Linev (2015). [JavaScript ROOT](https://doi.org/10.1088/1742-6596/664/6/062033)

## About

A third-year Computer Engineering project (COMP 308) at the Department of Computer Science and Engineering, Kathmandu University.
