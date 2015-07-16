This image shows how the memory region fractions look. 
* `locale_shared_fraction` is the total amount for use by Grappa, and 1-`locale_shared_fraction` is the rest of SHMMAX
* `shared_pool_memory_fraction` is the fraction of the `local_shared` to use for the shared heap (sending heap messages)
* `global_heap_fraction` is the fraction of the `local_shared` to use for global shared heap (e.g. global and symmetric arrays)

![image](https://cloud.githubusercontent.com/assets/1979690/8732082/0fabb96e-2bb0-11e5-97af-61091aa9d8d6.png)

NOTE: the image has a mistake: "rest of memory" should really be "rest of SHMMAX". Also note that the default for `local_shared_fraction` is 1, as we don't expect typical users to allocate shared memory themselves.