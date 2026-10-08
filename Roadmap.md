## Roadmap

**Implemented features:**
- OOPS motif discovery model.
- Basic API interface and customability without the need of changing code.
- Implemented rudimentary pip installation.

**Planned for 0.1.X**
- Several optimization upgrades to the regular code.
- Implementation of parallel processing for machines that have multiple CPU cores. This will speed up the code
drastically at the cost of more computing power. The amount of cores the program will use will be customizable, but
the default will be set to 2-4 cores.
- Benchmarking script, available to anyone that wants to collaborate and run it. It will help me tune the optimization
of the code and see how it runs on multiple machines. Cluster runs are also appreciated.
- Publication on PyPi (last before 0.2.0) for easier pip install.

**0.2.0**
- Implementation of the ZOOPS algorithm, which assumes the motif can be not present inside a sequence or is present 
once. This is the standard mode motif discovery tools use and, at this point, ZOOPS will be set up as the default mode,
since it also provides the functionality that OOPS provides.

**0.3.0**
- Implementation of variable length motifs, eliminating the need to add a precise motif length.

**0.4.0**
- Implementation of the ANR algorithm, which assumes the motif appears multiple times per sequence.

**1.0.0**
- Finalization of features, debugging and mantainance.

*Roadmap may expand or reduce in size during the development of this project as needs arise.*