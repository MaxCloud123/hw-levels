# A booster...
A level that originally wasn't meant to even exist... Until Santa somehow came through alive for long enough to touch the finish line and complete the level XD</br>
So I decided to polish it up a little bit for upload and added an "anti-cheese", so you couldn't just use the Helicopter Guy and skip the entire point of the level....

## Anti-cheese fun facts
It was surprisingly quite difficult to setup the anti-cheese correctly. It needed to be strict enough to trigger when attempting to fly over,
but lax enough so that if you did touch the booster but got bounced up or even back, it wouldn't trigger.

And if **that** wasn't hard enough, the wall that's above the booster (to permanently prevent any shenanigans) can fuck-up the "launch", 
because the characters **actually hit it** (even if it doesn't look like it).
But I think, I did a pretty good job preventing any cheeses while allowing the booster to do... whatever...

### Random van wheels flying
So, it turns out that there's no way to remove vans from the level (at runtime); no joke, I even tried `NaN` density object to "delete" them, but **nope!**
They just phase through it, as if it didn't exist at all...

So, I've decided to yeet the vans into space when the anti-cheese gets disarmed; using triggers, for some reason...
This causes them to crash into each other and the wheels to break off, which causes some of them to actually hit the booster.</br>
This was quite funny, so I decided to keep it as is; wheels don't start interfering till a couple of seconds after the booster, so it's fineeee XD

### Not fool-proof
[One of the replays by `Photon_Resonance`](https://totaljerkface.com/happy_wheels.tjf?replay_id=69990545) shows that using Moped Couple and their motorcycle with broken boost physics, 
it **is** possible to barely trigger the "Anti-cheese disarm" trigger while (somehow) not touching the booster itself;
this causes the wall to delete itself and the cheese trigger to disable.

The only obstacles past that point, is the flying mach 5 van wheels; hope RNJesus is on your side XD
