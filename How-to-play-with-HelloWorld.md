# Preparation & Execution

* Environment
  - Ubuntu16.04.3
  - amdgpu-pro with OpenCL support
* Install amdgpu-pro stack with AMD card
```Shell
./amdgpu-pro-install -y --opencl=legacy,rocm
sudo dpkg -i rocm-amdgpu-pro-opencl-dev*.deb
```
* Install g++
* Build sample code
    g++ -I /opt/amdgpu-pro/include ./HelloWorld.cpp -o hw -L /opt/amdgpu-pro/lib/x86_64-linux-gnu -l OpenCL

# Analysis

## Platform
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
cl_command_queue clCreateCommandQueueWithProperties(
    cl_context context,
    cl_device_id device,
    const cl_queue_properties *properties,
    cl_int *errcode_ret)
```
Create a command queue for a specific device

## Program

```C++
cl_program clCreateProgramWithSource(cl_context context,
                                     cl_uint count,
                                     const char **strings,
                                     const size_t *lengths,
                                     cl_int *errcode_ret)
```
Create a program with kernel source code as text string in __strings__ array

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
Build the source code

```C++
cl_kernel clCreateKernel(cl_program program,
                         const char *kernel_name,
                         cl_int *errcode_ret)
```
Create a kernel in program object by function name declared with ____kernel__

