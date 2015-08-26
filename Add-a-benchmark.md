Benchmarks are configured in TODO where each Benchmark author has a `.cmake` file. An example Benchmark run looks like:

```cmake
Benchmark(AUTHOR NB
	PATH T/T_1D_axi
	REQUIRED_CMAKE_OPTIONS OGS_FEM
	RUNTIME 1
	OUTPUT_FILES T_1D_axi_domain_line.tec)
```
