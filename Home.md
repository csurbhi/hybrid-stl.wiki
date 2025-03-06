## Welcome to the hybrid-stl wiki!

Shingled Magnetic Recording (SMR) drives offer higher data density and lower cost than Conventional Magnetic Recording (CMR) drives, but with a limitation: they only accept sequential writes. To handle random writes, SMR drives rely on a Shingled Translation Layer (STL) that converts random writes into SMR-acceptable sequential writes. In Device-Managed SMR drives, the STL resides in the drive's firmware, whereas, in Host-Managed SMR drives the STL resides in the host operating system. 

We reverse engineer the on-device STL design to determine its cache eviction process and introduce a host-based STL that mimics the on-device STL but performs better. This STL implements the classic hybrid cache architecture similar to what is found in the Flash Translation Layers.
It is implemented as a Linux kernel device mapper.

To test this, follow these steps:
1. ./format <device name>
2. copy the last line of the output from the above step. It will look as follows: "/sbin/dmsetup create TL1 --table ...."
This will create a block device that is exported without any write restrictions.
3. Now you can format your filesystem of choice and start using this. Alternatively you can run fio tests on top of this.

The code for our log structured STL can be found at: _https://github.com/csurbhi/fstl/wiki_

