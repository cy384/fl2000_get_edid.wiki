so far, it seems like the absolute minimum configuration you need to do for 800x600 60Hz display is:

* 10 62 7f 00 -> 32812
* 4d 08 01 d4 -> 32828
* 9d 03 10 81 -> 32772
* 20 04 20 03 -> 32776
* 74 02 58 02 -> 32784
* 00 00 00 00 -> 32796
* 85 40 18 04 -> 112

and then to turn off video output, 4d 80 bc 0b -> 32840

## 112
always last? something about power or enable/disable? stuff looks messed but recognizable without it (sometimes?)

* 85 40 18 04 most common, active state?
* 85 60 00 04 initial state
* 85 60 10 04 being configured?
* 85 60 18 04 ready to go?
* 85 40 08 04
* 85 40 00 04
* 85 40 10 04

## 120
often near 112s

* 14 0d 01 18 initial state
* 14 0d 03 18 inactive state?

## 32768
monitor attachment or some other type of status? read-only? always checked first after an interrupt from monitor attachment.  we write e1 00 00 00 to enable the interrupt? or scan for monitor?

* 00 00 00 00 initial state
* e1 00 00 60 interrupt triggered, monitor attached?
* e1 00 00 f0
* e1 00 00 50
* 60 00 00 80
* 20 00 00 80
* e1 00 00 90
* e1 00 00 70
* c1 00 00 30
* e1 a6 17 b0

## 32772
slightly flickering unchanging noise-like pattern across top of screen if not set
* 00 00 00 00 initial state
* 9c 23 10 00 read
* 1c 03 10 00 write
* 9d 03 10 81 write, active state?
* e1 00 00 00
* 10 03 10 00

## 32776
resolution related? frequency related? image somewhat scrambled, flickers, and wrong aspect ratio if unset
* 00 00 00 00 initial state?
* 20 04 20 03 write, 800x600

## 32780
* 00 00 00 00 initial state?
* d9 00 80 00 write

## 32784
image flickers/has wrong resolultion/frequency if unset
* 00 00 00 00 initial state?
* 74 02 58 02 write

## 32788
display timings? flicker?
* 00 00 00 00 initial state?
* 1c 00 c4 01 write, 800x600 60hz?

## 32796
* 00 00 00 00 initial state?
* 00 00 85 00 read
* 00 00 00 00 write

## 32800 / 32804
pair used for EDID stuff, possible monitor attachment interrupt stuff

* 32800 is for priming the interrupt? also for setting up EDID? mostly reads
* 32804 read EDID data, only reads

### getting edid
loop until done:
* d0 00 00 cf -> 32800
* d0 00 00 48 -> 32800
* d0 ?? 00 c0 -> 32800, where ?? is the offset into the edid that you want to read at
* 32804 -> your four bytes of edid
* d0 ?? 00 50 -> 32800, where ?? is the offset last used

## 32812
almost certainly resolution
* 19 61 3f 00 initial state 720x576 38hz?
* 10 62 7f 00 800x600 60hz?
* 06 61 59 00 1920x1080?

## 32828
video output enable/configuration? resolution? timings? image flickers across top of screen if not set
* 4d 08 01 e0 initial state
* 4d 08 01 e4 written out
* 4d 08 01 c4 written later
* 4d 08 01 d4 written later; 800x600? disable?

## 32832
* 4d 08 01 e0 initial state

## 32836
* 4d 08 01 e0 initial state

## 32840
video output enable/configuration? resolution? timings?
* 04 00 00 00 initial state
* 04 80 00 00 written out
* 04 00 1e 00 read later
* 04 80 1e 00 written later
* 04 80 7d 28 800x600?
* 04 80 fd 7f 1920x1080?
* 4d 80 bc 0b definitely seems to end video output

## 32868
* 18 01 18 31 initial state

## 32888
* 18 01 18 31 initial state

## 32904
* 88 04 00 00 initial state (read in always?)
* 88 00 00 00 (written out always?)