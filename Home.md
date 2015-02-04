# scratch4acmeboards

**scratch4acmeboards** allows Scratch 1.4 by MIT to manage the GPIO pins of Arietta, a Linux embedded module by Acmesystems s.r.l based on an Atmel mcrocontroller.


In this early release all the pins are in OUTPUT mode. In the future releases the GPIO pins will be also managed in INPUT mode.

## Getting started

1. Connect Arietta to your PC through USB port
1. If needed update the **ablib** with the last release on github [here](https://github.com/tanzilli/ablib)
1. Install the **scratchpy** client from [here](https://github.com/pilliq/scratchpy)
1. Download scratch4acmeboards files and put them on Arietta. Then, as root, run the command
> `root@arietta.local# python ./scratch4acmeboards.py`

1. Start on your PC **Scratch 1.4**: it must have **Mesh** enabled. To enable Mesh on Scratch 1.4 please follow the [instructions here](http://wiki.scratch.mit.edu/wiki/Mesh#Mesh_by_Modification_of_Scratch) 

Detailed instruction on how to use **scratch4acmeboards** will be described here as soon as possible.