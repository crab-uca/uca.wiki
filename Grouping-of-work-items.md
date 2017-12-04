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
cl_int clEnqueueNDRangeKernel(cl_command_queue command_queue,
                              cl_kernel kernel,
                              cl_uint work_dim,
                              const size_t *global_work_offset,
                              const size_t *global_work_size,
                              const size_t *local_work_size,
                              cl_uint num_events_in_wait_list,
                              const cl_event *event_wait_list,
                              cl_event *event)
```