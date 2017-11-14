# Preparation & Execution

* Environment
  - Ubuntu16.04.3
  - amdgpu-pro with OpenCL support
* Install amdgpu-pro stack with AMD card
```
./amdgpu-pro-install -y --opencl=legacy,rocm
sudo dpkg -i rocm-amdgpu-pro-opencl-dev*.deb
```
* Install g++
* Build sample code

    g++ -I /opt/amdgpu-pro/include ./HelloWorld.cpp -o hw -L /opt/amdgpu-pro/lib/x86_64-linux-gnu -l OpenCL

# Analysis

* Query platform

    cl_int clGetPlatformIDs (cl_uint num_entries, cl_platform_id *platforms, cl_uint *num_platforms)

  - _num_entries_ is the number of cl_platform_id entries that can be added to platforms.
    - If _platforms_ is not NULL, the _num_entries_ must be greater than zero.
  - _platforms_ returns a list of OpenCL platforms found
* 
* Reference
  [opencl_platform_layer.txt](https://github.com/KhronosGroup/OpenCL-Docs/blob/master/opencl_platform_layer.txt)