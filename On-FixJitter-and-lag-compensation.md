**How does the lag compensation work?**

Speed of events (characters' animation, camera motion etc.) is scaled
proportionally to the amount of time it took to render a frame.
For example, if last frame was rendered in 16.(6) ms (60 FPS), next frame will
have 1x speed animations; in case of 33.(3) ms it would have been 2x speed.
Note that some events always require an integral speed.

**How does the renderer synchronisation work?**

In general, frames are rendered as soon as possible so that the framerate is 60.
However, since some events require an integral speed, the framerate must be a
divisor of 60, so the synchronisation code delays the next frame accordingly. For
example, if a frame was rendered in 25 ms (40 FPS), the renderer will delay it so
the total time is 33.(3) ms (30 FPS) instead. This ensures that all animations are
smooth.

**So why is there sudden framerate drop?**

From the above two points, it should be clear that if a frame took too long to render,
at least the next frame will be delayed. In situations where framerate went from 60 FPS
to 58 FPS for a short time, this resulted in 30 FPS caps, which was quite noticeable.

**What did pre-v0.9 FixJitter do?**

The _CapFPS_ option told the synchronisation code to always limit the framerate to 30 FPS
(so the animation would always be played at 2x speed). For most setups, this resulted in
a smooth framerate.

The _AltFix_ option instead disabled the framerate limit. This resulted in stable framerate,
but broke the lag compensation, since animation speed would always be 1x.

**What does post-v0.9 FixJitter do?**

It patches synchronisation code never to limit the FPS, and makes sure that lag compensation
receives the actual amount of time it took to render the frame. Unfortunately, this makes some
kinds of animation less smooth due to the reason described above.

Alternatively, there is still CapFPS option to support older configurations.

**Why is this not an issue on PS2?**

PS2 version runs at 60 (or 50, depending on whether NTSC or PAL is used) FPS. The rendering resolution is hardcoded
and is small enough for the console to stably maintain the desired framerate. Therefore, there is no
lag compensation needed.

**Can there potentially be a better fix?**

Yes: the code for the animations in questions can be rewritten to work with non-integral speed.
However, there are at least 13 functions that need to be fixed, so this involves a substantial
amount of work.