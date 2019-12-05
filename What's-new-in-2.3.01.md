## Significant changes in 2.3.01


a) Added blkdat variable _oneta0_.  1+eta is the scale factor from depth
to depth + non-steric_SSH.  So 1+eta=0.0 is dry land, which isn't allowed.
_oneta0_ sets a minimum on 1+eta.  A typical value is 0.1, and there
will be entries in the model .log file if oneta is clipped to oneta0.

b) Added blkdat variable _lbmont_.  When HYCOM is run with _sshflg=2_ the
Montgomery potential is offset so that _montg1_ in an archive file
represents steric SSH.  This makes tidal analysis easier since non-steric
SSH (including tides) is _srfhgt-montg1_.  The Browning & Kreiss barotropic
open boundary reads _montg1_, and it needs to know if this is the original
field or the field corrected via _sshflg=2_.  Hence the new blkdat variable
_lbmont_.  This only has an effect when _lbflag=2_, and in all legacy cases
_lbmont_ will be 0 (false).

c) Added _lmask_rdnest_. Mean archives can contain large layer velocities
near the bottom because of a mismatch between the p-grid layer thickness
mean projected onto cell faces and u-grid and v-grid layer thickness means.
These no longer occur for means calculated by the running model, but old
in-line means and off-line means (e.g. monthly or annual) still have this
issue.  To prevent these large velocities effecting the baroclinic nesting,
rdnest_in has a compile time parameter, _lmask_rdnest_, that, when .true.,
masks nest velocities (sets _rmunv_ to zero) when they are outside the
near-surface range.  It is .false. unless CPP macro **RDNEST_MASK** is set.

d) The Browning & Kreiss (latbdt) and Flather (latbdtf) barotropic nesting
routines have been overhauled.  Flather now uses p-grid nested velocities,
[uv]pnst, as in Browning & Kreiss.  The Browning & Kreiss normal transport now
always has an along port 1-2-1 smoother applied to it.  Added a compile
time parameter, _npline_, to control how often _pline_ is updated in latbdt.
It is set to 1 unless the CPP macro **LATBDT_NPLINE3** sets it to 3.

e) A new variable, _sports_, has been optionally added to ports.input.  It is
a scale factor that is applied to all the nested barotropic velocities.  Use
1.0 (the default if it is absent) to get the orignal velocities.  If present,
it is the 1st line of ports.input:  

       1.2   'sports' = scale factor for nested velocity (typically 1.0).  
       6     'nports' = number of boundary port sections

f) Added _wndflg=-4,-5_.  When _wndflg_ is set to 4 or 5 U10 winds are read in
and wind stress is calculated inside HYCOM using a bulk parameterization.
This can be based either on absolute winds (U10) or relative winds (U10-Uocn).
Previously, _wndflg=4_ always used relative winds and _wndflg=5_ recently used
absolute winds (although the original Large & Yeager parameterizion used
relative winds, and code for relative winds was included but commented out).
Now, _wndflg=4,5_ uses relative winds and the new options _wndflg=-4,-5_ use
absolute winds.  Note that 2.3.00's _wndflg=5_ becomes 2.3.01's _wndflg=-5_.