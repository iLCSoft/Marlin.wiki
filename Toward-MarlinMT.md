# Parallelization of the Marlin framework: MarlinMT

This page serves at main entrance point of documentation regarding the work on a parallel version of Marlin, so called MarlinMT. You'll find different resources and TODO items toward the achievment of the project.

## Parallelization strategy

### General considerations

### Event processing scheduler

## Histograming component in Marlin

The current implementation in Marlin is done using the AIDA interface with a ROOT implementation. However nothing of this is thread safe and could be use in a MT environment for free. Some work has to be done toward achieving a simple prototype for this histograming component.

### General consideration

Parallel histogramming is a trade-off between CPU usage, RAM usage, scalability and complexity. Consider some classic strategies:

- Mutexes and atomic bins are most RAM-efficient, but cost CPU time and do not scale well to many concurrent accesses.
    * Mutex locking cost can be amortized by inserting many pieces of data at once, unclear if users can & will do it.
    * Atomics enable some concurrency as long as accesses are spread out across bins, but do not benefit from batching.
- Thread-local histograms are most scalable and cost minimal CPU, but RAM usage scales linearly with threads.
- A compromise with several locked histograms, but less than one per thread, allows fine-tuning the memory/scalability compromise at some implementation complexity cost.

A quick microbenchmark of these specific strategies can be found at https://github.com/HadrienG2/parallel-histograms-bench . Be aware that the performance numbers were measured on a meager 4-core + HT laptop and should probably be re-run on a bigger compute node with more CPU cores.

Linear RAM usage may be a concern because there are some extreme histogramming use cases around data quality monitoring, with tens of thousands of histograms. But we may not want to penalize the speed and scalability of all code just because such use cases can come up. So being able to use multiple implementation strategies would be welcome.

### Prior art and collaboration

Parallel histogramming is not a new problem, and surely we can find past experiments and learn from them.

- ROOT 6 histograms are not thread-safe, so Gaudi guards accesses to them with a lock
- ROOT 7 histograms should be built with threading in mind, the current preview should be investigated
- Parallel histogramming also came up during Geant4 studies at LAL, may want to ask Guy Barrand

ROOT histograms have had many development hours put into them, and they are what users will expect, so...

1. We probably want to reuse their API and implementation unless there is a very good reason not to.
2. Given that ROOT 6 & 7 histograms are not compatible, we may need to support both.

Many HEP experiments will need to do some sort of parallel histogramming in the medium term. So if we don't find an existing solution that we like, we may want to package our solution as a library outside of Marlin, or submit our improvements to ROOT.

### Current bottlenecks

TODO

### Wishlist of functionalities

TODO

### API description

TODO

## Conditions data handling

### Current condition data handling: LCCD

### Bottlenecks in current implementation

### Wishlist of functionalities

### Implementation with DD4hep


## LCIO library thread-safety issues

### Listing of issues for MT use

### Listing of solutions


## LCIO output writing component

### Current serial implementation

### Bottlenecks in MT world

### Possible MT implementations


## Logging in Marlin

### streamlog library

### Bottelnecks

### Thread-safety in streamlog


## Random seed generation

### General considerations

### Issues and re-implementation solutions in MT world


## Geometry access in Marlin

### Current implementation with Gear/DD4hep

### Issues and re-implementation solutions in MT world


## The ILD reconstruction chain

### General considerations

### Listing of thread safety issues

### Listing of workaround and re-implementation solutions