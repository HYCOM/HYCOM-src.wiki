# HYCOM Overview

The HYbrid Coordinate Ocean Model (HYCOM) uses conventional Primitive Equation 2nd order finite volume dynamics in the horizontal and solves the layered continuity equation.  However, in the vertical it uses the Arbitrary Lagrangian Eulerian (ALE) approach to extend its range of applicability beyond that of a standard layered Ocean General Circulation Model (OGCM).

Traditional vertical coordinate choices [z-level, terrain-following (sigma), isopycnic] are not by themselves optimal everywhere in the ocean.
Ideally, an OGCM should (a) retain its water mass characteristics for centuries (a characteristic of isopycnic coordinates), (b) have high vertical resolution in the surface mixed layer (a characteristic of z-level coordinates) for proper representation of thermodynamical and biochemical processes, (c) maintain sufficient vertical resolution in unstratified or weakly-stratified regions of the ocean, and (d) have high vertical resolution in coastal regions (a characteristic of terrain-following coordinates).

The hybrid coordinate used in HYCOM is one that is isopycnal in the open, stratified ocean, but smoothly reverts to a terrain-following coordinate in shallow coastal regions, and to z-level coordinates in the mixed layer and/or unstratified seas. 
The hybrid coordinate extends the geographic range of applicability of traditional layered or isopycnic coordinate circulation models toward shallow coastal seas and unstratified parts of the world ocean. 
In HYCOM, each coordinate surface is assigned a target isopycnal. 
The model continually checks whether or not grid points lie on their reference isopycnals and, if not, tries to move them vertically toward the latter. 
However, the grid points are not allowed to migrate when this would lead to excessive crowding of coordinate surfaces. 
Thus, in shallow water, vertical grid points are geometrically constrained to remain at a fixed depth while being allowed to join and follow their reference isopycnals over the adjacent deep ocean.

In the mixed layer, grid points are placed vertically so that a smooth transition of each layer interface from an isopycnic to a constant-depth surface occurs where the interface outcrops into the mixed layer. 
HYCOM therefore behaves like a conventional sigma model in very shallow and/or unstratified oceanic regions, like a z-level coordinate model in the mixed layer or other unstratified regions, and like an isopycnic-coordinate model in stratified regions. 
The figure is a three year mean of potential temperature from the surface to 1000m (top) and 1000m to 6000m (bottom) at 180W a 41-layer 1/12º global HYCOM simulation, illustrating isopycnal layers outcropping into fixed depth layers near the surface and at high latitudes.  Thin lines are interface locations and the thick black line is the mixed layer depth.


![HYCOM_Section](https://github.com/HYCOM/HYCOM-docs/blob/master/Images/Wiki_src/HYCOM_overview.gif)

