## Overview of Setup
![](https://github.com/fronzbot/githass/blob/master/images/HA_setup.png)

Currently, Home Assistant is at the mercy of both Ecobee's and Wink's server statuses.  In order to actually control the lights, HA has to communicate to Wink's servers which then communicates to the Wink Hub to send commands to the individual lights.  This process has noticeable latency, but it's not intolerable.  Still, being able to remove control dependencies on the cloud is a long-term priority.  

The Ecobee thermostat has the same limitation in that HA has to communicate with Ecobee's servers in order to issue HVAC commands which is not ideal.  In terms of raw temperature control, HA has very limited functionality in my setup which is (sort of) intended.  HA's whole purpose with the thermostat is to enable/disable based on the temperature outside (no need to run AC if the temperature outside is below my setpoint) as well as to intelligently enable home/away mode.  Ecobee's sensor data is inconsistent in terms of presence detection (and there's a two-hour window where it considers a room occupied after motion detection).  Part of the inconsistency is due to my thermostat placement which has a pretty terrible view of the room.

The Shield TV control is very limited since HA is only able to detect if google cast is being used.  Ideally, I'd like to see if anything is playing on it (if someone is watching netflix, HA reports the shield as being 'off').  Low priority item.  I also have a PLEX server that I currently do not have HA monitoring which I'll eventually change.

In terms of device tracking, I am using NMAP to scan devices every 2 minutes.  I notice no battery degradation and my devices still go into doze mode (Android 6.0 feature) while still being able to detect that the device is 'home'.  This allows for very efficient home presence detection without gps tracking (which was important for me).

