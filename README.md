source: https://arjunsreedharan.org/post/148675821737/memory-allocators-101-write-a-simple-memory

how to run: gcc -o memalloc.so -fPIC -shared memalloc.c
The -fPIC and -shared options makes sure the compiled output has position-independent code and tells the linker to produce a shared object suitable for dynamic linking.
