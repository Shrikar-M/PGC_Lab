Recorded timings are observations from the hardware and software environments described in the experiment records.
They are not guaranteed performance targets. Re-running a program on a different processor, GPU, virtual machine,
compiler version or thread configuration may produce different results.

For a fair comparison:

- Use the same input dimensions and initialization across compared implementations.
- State the number of threads or MPI processes used.
- Identify whether timing includes setup, communication and memory transfers.
- Run multiple trials when possible and report the measurement method.
- Preserve the actual program output and do not edit screenshots to imply a result that was not produced.
- Clearly distinguish recorded historical results from newly reproduced measurements.

## 10. Learning outcomes

On completion of these practicals, the learner should be able to explain the major parallel execution models, implement basic parallel workloads, select synchronization mechanisms for shared data, describe cache-coherence behaviour, identify false sharing, interpret a constrained NUMA environment and validate GPU computations against a CPU reference.
