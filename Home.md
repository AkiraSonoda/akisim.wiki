<script>
window.location.href = "https://github.com/AkiraSonoda/akisim/wiki/AkiSim";
</script>



# Motivation
AkiSim is a fork of the OpenSim Metaverse Server. The motivation to create a fork came in November 2011 when a bug was fixed which caused all SitTargets to be adjusted. There was a workaround created ( with some implications ) which was not accepted by the OpenSim Developers.

During the years a lot of fixes and enhancements were integrated mainly the work from Freaky Tech (ft-). But the structure was mainly kept intact in order to reduce merge Conflicts with the original OpenSim to a minimum. But the Situation was not satisfying. 

Therefore I startet [[Project: ReStructure]]. For details follow the link.

The idea: 

- The Sim must be more maintainable.
- I don't need a Standalone Sim
- I don't need a Robust Grid Server ( included is PhpGridServer from Freaky Tech )
- I want a modern build system
- I want to get rid of old Stuff at the moment Mono.Addins
- I only want Modules I really use. Sim will be purely Hypergrid
- better documentation
- better test coverage

- and many more ideas


## Flavors of Aki Sim
Currently there are several Branches in place:

* Latest tag in Production: 0.9.3.0_Aki_DotnetArriba
* develop: the development branch according to GitFlow
* [[Project: ReStructure]] major rearchitecting project

Older Stuff
* release/Aki-12: AkiSim based on OpenSim 0.7.5 with, SitTarget patch, splunk> logging and Surabaya wiring
* fixes/Aki-11: AkiSim based on OpenSim 0.7.4 with SitTarget patch, splunk> logging and Surabaya wiring
* fixes/0.7.4-metro: AkiSim with SitTarget patch, splunk> logging, adjustments for the Metropolis Grid, without Surabaya wiring
* standalone: AkiSim based on OpenSim 0.7.4 with SitTarget Patch, splunk> logging, without Surabaya wiring