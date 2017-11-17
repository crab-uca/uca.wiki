### Spec

* https://www.khronos.org/registry/OpenCL/specs/opencl-2.2.pdf

### Model

#### Platform Model
* Host - Devices - CU - PE
* ND-Range = N Dimensional Range
  * N = 1: vector
  * N = 2: image processing
  * N = 3: 3D object

#### Execution Model
* Kernel
  * functions that we can call from the host and that will run on the device
  * sources files (.cl) -> program -> kernel

#### Memory Model
* Context
  * the environment within which the kernels execute and the domain in which synchronization and memory management is defined
  * the context includes:
            a set of devices
            the memory accessible to those devices
            memory attributes
            one or more command queues