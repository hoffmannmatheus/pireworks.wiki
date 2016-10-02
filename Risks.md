| Risk | Mitigation |
|------|------------|
| Audio cannot process buffers fast enough | Investigate using the [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) Python module to use all 4 cores of the RPi 3 |