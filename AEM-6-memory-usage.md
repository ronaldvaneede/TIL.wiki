AEM 6 uses memory-mapped files. So it caches the repository in memory.  
However it does not uses the memory allocated to the AEM process for this.

So if a server has 4GB memory, and AEM is started with `-Xmx2048m` there is still 2048m left for the OS itself and for the memory-mapped files.

Setting the `-Xmx` setting too high will drastically degrade the performance of AEM is you have a limited amount of memory free.