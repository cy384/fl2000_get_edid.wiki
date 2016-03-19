it's unclear what bit depth, type of compression (lossless, lossy), and pixel format(s) are used.  supposedly the device supports 24 bit output.

it seems like you don't need to send any of the ??? packets after doing the minimum config packets and before sending your image.

so far, I can display pixels by writing out pairs of bytes, as follows:

* `[green][green][green][blue][blue][blue][blue][blue]` (lower 3 green bits, 5 blue bits)
* `[???][red][red][red][red][red][green][green]` (command bit, 5 red bits, higher two green bits)

setting the first bit of the second byte in each pair to 0 seems to switch into a command mode or something for that pair

after writing out a bunch of bytes, send an empty packet which apparently signals a finished frame

a full frame is therefore 46 packets of 20480 bytes, one packet of 17920, and one empty packet

maqulainen says:

* 20480 + 20480 + 14076 = 55036 bytes as a "frame" or "tile" or whatever
* 640 x 480 = 307200 pixels 
* 307200 / 55036 = 5.58180100298 byte / pixel
* if we would have only 51200 bytes as rgb the ratio would be 6, a nice and round number
* we have 55036 - 51200 = 3836 bytes "too much". This is probably timing and padding and shit then?
* approximately 7% is magic.

mgulin says:

We can send frames by completely ignoring compression. Each pixel
consists of two bytes. The first byte, byte A, can be anything.
The second byte, byte B, needs to be over 0x80 (at least 0x79 would
create a strobe light of my display).

Some colors:

* 0x00FF is yellow
* 0xFFFF is white
* 0x80FF is black
* 0xFF80 is blue


So a 800x600 frame buffer whould consist of 
800*600*2 = 960000 bytes (ABABABAB...ABABABAB).

Sending 0xFF, 0xFF, 0x80, 0xFF, 0xFF, 0xFF, 0x80, 0xFF... would create a
checkerboard pattern.