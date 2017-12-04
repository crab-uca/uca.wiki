### Grouping of work-items

[[https://raw.githubusercontent.com/wiki/crab-uca/uca/work-item-grouping-into-work-groups-and-wavefronts.png]]

### Built-in work-item functions

```C++
uint get_work_dim()
size_t get_global_size(uint dimindx)
size_t get_global_id(uint dimindx)
size_t get_local_size(uint dimindx)
size_t get_local_id(uint dimindx)
size_t get_global_offset(uint dimindx)
```
[[https://raw.githubusercontent.com/wiki/crab-uca/uca/work-item-functions.png]]

### clEnqueueNDRangeKernel

```C++

```