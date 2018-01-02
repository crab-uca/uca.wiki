### Overview

* Buffers and sub-buffers are instances of OpenCL memory objects
* Memory objects are allocated against a context
* Memory objects are visible to all devices within the context
* Relaxed memory consistency model
  - the values seen in memory by an individual work-item are not guaranteed to be consistent across the full set of work-items at all times
  - blocking/non-blocking memory read/write
  - clFinish() - blocks until all pending commands for the queue have completed
  - clWaitForEvents()
    - allows application to enqueue commands to multiple multiple command queues and wait for their completion together
    - not needed in the example, why?

### APIs

* clCreateBuffer()
* clCreateSubBuffer()
* clGetMemObjectInfo()

### Reference

* OpenCL man: http://man.opencl.org/
* C++ vector: http://en.cppreference.com/w/cpp/container/vector
