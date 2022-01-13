Tutorial: Debugging remind code

================

What to do in case of GAMS errors

load full.lst with vi and type / \\\\\

what's up with my run:

rs2

nashstat in output subfolder

What this means: https://mattermost.pik-potsdam.de/rd3/pl/5fphecj5cjnkmyk5xsdmhur3qh

run does not converge

vi /repy

infeasibilities

debug run

@schreyer: A faster and more convenient way might be to run it again in parallel mode with ckeepiteration_gdxes = 1. And then start a debug run that uses the fulldata_07.gdx (or the first iteration in which this occurs) of this first run as a input gdx in path_gdx. That way, you should see where the infeasibility is in the first iteration of the debug run already and not have to wait until the 7th iteration.

