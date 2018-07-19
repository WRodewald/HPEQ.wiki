# Development Documentation

## Development Plan

Lets start by writing the framework, wave (impulse response) I/O, a few obligatory parameters like gain. Then we should start with the easy time-based implementation. That will run slow with a bunch of latency but at least we have something as a ground truth to implement the more complex FFT and IIR convolution algorithms. 


## Requirements

A few goal we should set. 
* The DSP processing should be independent from Juce. I assume we'll use Juce FFT implementation. In that case, write a wrapper to prevent hardcoding the dependency. 
* We should aim to write all DSP algorithms our selves. Shouldn't be to hard for most cases.
* Try to unit-test our convolution implementations, at least those that we know should be exact. (time-domain and FFT implementation) As well as any filter.
* Split parameter management from DSP coefficients.

