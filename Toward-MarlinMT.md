# Parallelization of the Marlin framework: MarlinMT

This page serves at main entrance point of documentation regarding the work on a parallel version of Marlin, so called MarlinMT. You'll find different resources and TODO items toward the achievment of the project.

## Parallelization strategy

### General considerations

### Event processing scheduler

## Histograming component in Marlin

The current implementation in Marlin is done using the AIDA interface with a ROOT implementation. However nothing of this is thread safe and could be use in a MT environment for free. Some work has to be done toward achieving a simple prototype for this histograming component.

### General consideration

### Current bottlenecks

### Wishlist of functionalities

### API description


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