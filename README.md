# Vertex

A kernel exploit for all devices on iOS 14 - 16.6.1. The vulnerabilities exploited are the same ones used in the PhysPuppet (CVE-2023-23536) and landa (CVE-2023-41974) PUAFs in [kfd](https://github.com/felix-pb/kfd) (huge credit to felix-pb for these bugs and the kfd project). The IOSurface kernel read/write technique used was originally used in [weightBufs](https://github.com/0x36/weightBufs) and then adapted for kfd in [opa334's fork](https://github.com/opa334/kfd). The socket kernel read/write primitive was originally used in DarkSword.

This code was originally published alongside my blog post on how to write a kernel exploit, which you can find [here](https://alfiecg.uk/2024/09/24/Kernel-exploit.html).