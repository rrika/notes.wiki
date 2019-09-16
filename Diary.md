
Diary for the tech stuff I'm up to.

## 15 Sep 2019
Another evening I try to figure out how to speak pcie to my FPGA. I borrowed [some code from whitequark](https://github.com/whitequark/Yumewatari) but it won't establish a connection in my setup. The connecting LED flickers, my laptop becomes unresponsive until I reset the board. The project comes with some debug output that shows its way through the state machine, so I enhanced it with some extra information: the exact received words in certain states, and the values of four counters for how many TS1 and TS2 (fixed-sized pcie packets sent repeatedly during what they call "training") the circuit has ever sent or received.
```
received    TS1: 230572519
received    TS2:         0
transmitted TS1:   1004614
transmitted TS2: 308799201
```
I seem to never receive TS2 from my laptop. I have a theory that is… my laptop doesn't ever receive anything, so it just stays in the first stage forever, sending TS1. Idk how to diagnose this, dmesg is empty, the entire process is probably handled in a way the laptop CPU doesn't even notice (other than getting DoSed).

## 14 Sep 2019
Finally figured out why I couldn't get rid of the window decoration around Firefox. I launched xfce through xfce4-session instead of startxfce4, meaning XDG_CURRENT_DESKTOP doesn't get set and Firefox checks that against a whitelist.

## 13 Sep 2019
Now knowing that my ECP5 can be reconfigured while it's running I was thinking of possible applications or interesting projects around that. I don't know nextpnr's exact feature set yet but I assume I'll have to add some myself. I know you can restrict elements to be or not be in certain locations but I don't know how to make a subset of them be placed in the exact same position they were in a previous run (while not biasing it in a way that is optimal for the first configuration and worse for the second one).

I looked around the sources and UI and found that (unlike for the iCE40) the graphical overview had all the boxes but none of the connections. "I could add that maybe??" I thought. I'd need to have an idea where to put all the graphical elements though. I started looking at the pdfs and what the vendor tools (Diamond) do and what it looks like for iCE40. Diamond just draws one big switchbox rectangle and four smaller rectangles for pairs of LUTs, and most connections go through there. I was wondering if I can find some hidden structure in there. The pins in each of the four sets {A0, A1, A2, A3, B4, B5, B6, B7}, {B0, B1, B2, B3, A4, A5, A6, A7}, {C0, C1, C2, C3, D4, D5, D6, D7}, {D0, D1, D2, D3, C4, C5, C6, C7} have similar sets of sources but I can't see a way yet to use that information to make a better visualization. I also felt there's gotta be a better way to than load all that knowledge about the design space into my head, decide on one layout I like and distill it back into some hard to read C expressions. No one can reuse that. Also, shouldn't it be possible to find a nice arrangement of switchboxes and other visual elements automatically? I feel there's some optimization problem here but I don't know how to put it.

Even not knowing the exact positions of the wires, I patched nextpnr to draw a random line and it already slowed down a lot. I wondered about faster ways to draw the view. If I rasterized one cell at high resolution, instead of having three channels RGB, having one channel per visual element that can be hidden or colored (so basically, the alpha maps of all visual elements of a channel on separate layers) and then recombined these in a shader using a pre-downscaled version, I could side step all that. There are things to consider of course: at lower zoom levels it might be acceptable to conflate the visibility information of closely spaced lines. My intuition tells me there's a matrix factorization problem somewhere but the whole non-linearity through occlusion might mess it up… And ultimately from a design POV it makes sense for elements to get sligthly thicker when zooming out.

Paralyzed by the decision to do the yakshave of writing a DSL and/or layout tool for FPGA wirings or just take the easy route this time I stopped for the day. Wish I had more to show for this day, and more clarity in my head.

## 12 Sep 2019
I finally got frustrated enough with the lack of storage on my Android phone that I tried to figure out what's wrong. I connected with adb, poked around with some tools (`sm`, `cmd`, `pm`, `dumpsys` and `logcat`). As it turns out Android will try to free up memory before moving any app when memory is low, and falls over when it tries. I reported it [here](https://issuetracker.google.com/issues/140956414). This bug is in master and has been since last year, I don't know how no one noticed until now.

## 10 Sep 2019
Someone joked about making a compiler targeting Excel. I felt inspired to try for an hour. [Source code](https://gist.github.com/rrika/bc24d4e57791a6a46be0aab9dc371a5a). It doesn't handle nested loops but maybe I'll add that some time.

## 7 Nov 2018
I have some WH1000-XM2 noise cancelling headphones and was wondering how to control them via bluetooth (as the Android app does). I encountered some [weird behavior](https://twitter.com/rrika9/status/1060270708822106113) from pybluetooth and/or the linux bluetooth stack. Some queries to list what a device can do will return an empty list unless you pass magic values. By reading the decompiled Headphone Companion App I learned enough about the protocol to be able to [query the current volume](https://gist.github.com/rrika/4a4aefd420bee57ad32349128dfc1327).