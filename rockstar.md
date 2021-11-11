# Introduction
**Rockstar** is a 6d (phase-space) group finder developed by Peter Behroozi.

There is a bitbucket repository belonng to Peter Behroozi with "rockstar-galaxies" here:    
https://bitbucket.org/pbehroozi/rockstar-galaxies/

There is a github repository with some written documentation here:  
https://github.com/jwise77/rockstar-galaxies

The original rockstar did not differentiate between particles types.  rockstar-galaxies can deal with multiple particle types.  Standard [[pynbody]] currently only reads the original rockstar format.

# Working with Tipsy outputs
The standard rockstar-galaxies documentation gives the basic requirements for running rockstar.  However, for large simulations, rockstar will make some initial assumptions that can slow it down fairly badly.  The big one to worry about is the average particle spacing, as this will decide how work is split up between worker thread and the main thread.  If rockstar chooses a bad value for this, the entire simulation volume can end up being loaded and processed by a single thread.  To set a reasonable value, simply divide the box side length by the cube root of the particle number.  Then, in the rockstar.cfg parameter file add the line:

```
AVG_PARTICLE_SPACING = 0.0147 # for a 25h Mpc box with ~1.5e9 particles
```

In this repository, in `rocktar/tipsy_example`, you can find a working set of configuration files and a SLURM submission script for running rockstar-galaxies on Niagara with a snapshot from Amaroq.

_bwk 10/11/2021_
