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
```
g++ -I /opt/amdgpu-pro/include ./HelloWorld.cpp -o hw -L /opt/amdgpu-pro/lib/x86_64-linux-gnu -l OpenCL
```

# Analysis