## Motivation
AkiSim is a fork of the OpenSim Metaverse Server. The motivation to create a fork came in November 2011 when a bug was fixed which caused all SitTargets to be adjusted. There was a workaround created ( with some implications ) which was not accepted by the OpenSim Developers.

With the new Viewer especially the Version 3 Viewers (V3) like Firestorm, Zen, Teapot even the V3 Viewers with backported V1 User Interface like Cool VL Viewer or Singularity, we found major scalability issues especially in the mono environment, especially in the Capabilities (CAPS):

* FetchinventoryDescendents2
* Fetchinventory2
* GetTexture
* GetMesh

In a first effort we implemented extended Statistics which are written into a log file and analyzed and graphically presented using splunk>. With those analysis we were able to figure out the four caps mentioned above were the source of our problems.  

Because those caps are mostly services provided to the viewer and do not interfere with the Simulator ( SceneGraph, Scripting ) we saw no need to have those Services inside the OpenSim Region Server, negatively impacting the User Experience and stability. Because some flaws in the current mono code (Number of possible connections between two distinct IP Addresses), we decided to externalize those services.

Therefore another Project was launched named "Surabaya" which is actually a JEE Server providing the mentioned Capabilities to the Viewer. In Order to wire AkiSim and Surabaya together some minor changes had to be made to the OpenSim (AkiSim) code, which will never be part of the official OpenSim implementation.

## Flavors of Aki Sim
Currently there are several Branches in place:

* master: the trunk of the AkiSim
* develop: the development branch according to GitFlow
* [[Project: ReStructure]] major rearchitecting project

Older Stuff
* release/Aki-12: AkiSim based on OpenSim 0.7.5 with, SitTarget patch, splunk> logging and Surabaya wiring
* fixes/Aki-11: AkiSim based on OpenSim 0.7.4 with SitTarget patch, splunk> logging and Surabaya wiring
* fixes/0.7.4-metro: AkiSim with SitTarget patch, splunk> logging, adjustments for the Metropolis Grid, without Surabaya wiring
* standalone: AkiSim based on OpenSim 0.7.4 with SitTarget Patch, splunk> logging, without Surabaya wiring

## Future plans
1. Finalize release/Aki-12 ( together with Surabaya 0.5 )
2. Adding more Services to Surabaya
3. remove unnecessary code from AkiSim. Because AkiSim is a pure OpenSim Region Server. Not intended for Standalone usage, not intended for Grid Server usage, hopefully a lot of unnecessary code can be removed making the implementation better maintainable and less error prone.

In the long term AkiSim should be a minimal bare-bone light-weight RegionServer handling the LindenLab UDP protocol and a script executor and most of the heavy weight services are outsourced to the Surabaya implementation.  
