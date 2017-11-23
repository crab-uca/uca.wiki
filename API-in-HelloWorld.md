## procedure in Host side

1. Get a list of available platforms
1. Select device
1. Create Context
1. Create command queue
1. Create memory objects
1. Read kernel file
1. Create program object
1. Compile kernel
1. Create kernel object
1. Set kernel arguments
1. Execute kernel (Enqueue task)
1. Read memory object
1. Free objects


## Platform and Device
```C++
cl_int clGetPlatformIDs (cl_uint num_entries, cl_platform_id *platforms, cl_uint *num_platforms)
```
* `num_entries` is the number of cl_platform_id entries that can be added to platforms.
* `platforms` returns a list of OpenCL platforms found.
  - If `platforms` is not NULL, the `num_entries` must be greater than zero.
* Reference
  [opencl_platform_layer.txt](https://github.com/KhronosGroup/OpenCL-Docs/blob/master/opencl_platform_layer.txt)

## Context
```C++
cl_context clCreateContextFromType(const cl_context_properties *properties,
                                   cl_device_type device_type,
                                   void(CL_CALLBACK *pfn_notify)
                                       (const char *errinfo,
                                        const void *private_info,
                                        size_t cb,
                                        void *user_data),
                                   void *user_data,
                                   cl_int *errcode_ret)
```
Create a context from a specific device type
* `properties`: a list of context properties, including names and corresponding values
* `device_type`: usually GPU device as `CL_DEVICE_TYPE_GPU`
* `pfn_notify`: error callback
* `user_data`: a pointer to user applied data
* `errcode_ret`: error return value

```C++
cl_int clGetContextInfo(cl_context context,
                        cl_context_info param_name,
                        size_t param_value_size,
                        void *param_value,
                        size_t *param_value_size_ret)
```
Query context info, e.g. device buffer size

## Command queue

```C++
cl_command_queue clCreateCommandQueue(cl_context context,
                                      cl_device_id device, 
                                      cl_command_queue_properties properties, 
                                      cl_int *errcode_ret) 

```
Create a command queue for a specific device.
Returns the command queue and errcode_ret is CL_SUCCEESS.

* todo
  * clEnqueueNDRangeKernel()
  * clEnqueueReadBuffer()

## Program and Kernel

```C++
cl_program clCreateProgramWithSource(cl_context context,
                                     cl_uint count,
                                     const char **strings,
                                     const size_t *lengths,
                                     cl_int *errcode_ret)
```
Create a program with kernel source (OpenCL C) as text string in __strings__ array.
* OpenCL C++ is not supported as an online-compiled kernel language through this interface.
* `lengths` is an array with the number of each string(string length). If it's 0, its accompanying string is null-terminated.
* `strings` is an `count` size pointer array, each of which is pointing to the kernel file.
  - only one kernel source, `count` is 1
  - strings could be read from iostream(std::ifstream, std::ostringstream) in C++.

```C++
cl_int clBuildProgram(cl_program program,
                      cl_uint num_devices,
                      const cl_device_id *device_list,
                      const char *options,
                      void (CL_CALLBACK *pfn_notify)
                          (cl_program program,
                          void *user_data),
                      void *user_data)
```
Build the source code or binary.
* `device_list` is a pointer to a device list associated with `program`. If it's NULL, the `program` is built for all devices associated with `program`

```C++
cl_kernel clCreateKernel(cl_program program,
                         const char *kernel_name,
                         cl_int *errcode_ret)
```
Create a kernel object in program object by function name declared with ____kernel__

## Buffer Objects

```C++
cl_mem clCreateBuffer(cl_context context,
                      cl_mem_flags flags,
                      size_t size,
                      void *host_ptr,
                      cl_int *errcode_ret)
```
Create a buffer object in context.
* `flags` is bit-filed to specify the buffer usage information.