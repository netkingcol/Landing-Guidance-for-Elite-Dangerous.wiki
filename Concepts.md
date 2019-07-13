In this section some of the underlying behaviour of Elite Dangerous, VoiceAttak, and EDDI are described. It is not intended to give detailed information on the inner workings of these components (who, after all, knows what they are?), rather just enough information is provided for you to appreciate what is happening during a Landing Guidance sequence. This in turn offers an explanation of why the timing of your actions is linked to the interactions between these three software components.






### Elite Dangerous reports events

Of particular value to Landing Guidance is that, as you play the game, Elite Dangerous generates a lot of information about what you do and writes that information, as events, in a journal file on your computer.

![Journal Snapshot](https://cdn.discordapp.com/attachments/235791311221948416/599207548477898762/Journal_snapshot.png)

The journal file is available for third-party applications to read and use.

### EDDI reads the journal file

The EDDI application is one such third-party application. EDDI is designed to run as a VoiceAttack plug-in. As such, it shares with VoiceAttack much of the information it extracts from the journal. This in in the form of variables that VoiceAttack can acquire and use in its commands. The information that EDDI provides to VoiceAttack can be found here:

[EDDI-VoiceAttack Integration](https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration)

On that page you will see among the Status variables the following entries:
```
{DEC:Status latitude} a decimal value indicating the ship's current latitude (if near a surface)
{DEC:Status longitude} a decimal value indicating the ship's current longitude (if near a surface)
{DEC:Status altitude} a decimal value indicating the ship's current altitude (if in flight near a surface)
```
These values represent the ship's current position and are key to the calculation of bearing, range, and slope to the target destination.

There are two more ways that EDDI can make data available to VoiceAttack:

* Through use of the SetState() function. This feature is used in Landing Guidance to acquire the radius of the planet or moon where the user wants to land.
* As variables that become set when EDDI triggers [events](#eddi-triggers-events) that VoiceAttack can handle.

### VoiceAttack can use journal data in its commands

The variables that EDDI makes available to VoiceAttack can be used in VoiceAttack commands just like any other variable.

### EDDI triggers events

Many of the events that EDDI finds in the Elite Dangerous journal are of interest to VoiceAttack users, so the designers of EDDI provided a way to trigger events in VoiceAttack, passing information about the event in the form of variables. Through timely notification of events by EDDI, VoiceAttack developers can add richness and depth to the experience of playing Elite Dangerous.

A list of the events that EDDI triggers, and information about the values available to VoiceAttack, can be found here: [Events triggered by EDDI](https://github.com/EDCD/EDDI/wiki/Events)

Of interest to Landing Guidance is the [Near surface event](https://github.com/EDCD/EDDI/wiki/Near-surface-event) which is triggered when your ship enters the gravity well of a body - which is the point at which you enter orbital cruise. At this time, the name of the body is available to VoiceAttack. Furthermore, as part of the near surface event handling that EDDI performs, and by use of the SetState function, the radius of the body becomes available to Landing Guidance.

### What this means for Landing Guidance

As explained in the [[How to set up a waypoint command|How to#how-to-set-up-a-waypoint-command]] topic of the [[How to|How to]] section, you define where you want to land on a body by creating and executing a VoiceAttack command that specifies:

* The full name of the body.
* The latitude and longitude on that body where you want to land.

You can execute a waypoint command at any time, though it makes most sense to execute it when you are in the system that contains the body where you want to land and landing is the next thing you want to do. It's important to execute the waypoint command before you enter orbital cruise around the target body. The reasons for this are explained below.

Once the landing point is defined, you fly towards the target body. When you're still some distance away, the current position, in terms of latitude, longitude, and altitude, are not available. Only when they start to be displayed in the HUD can EDDI detect them and pass them to VoiceAttack as the variables listed above. 

For that reason, you can't start Landing Guidance until those values are available. Note, that although these numbers are available just before you enter orbital cruise, there are other reasons why you can't start Landing Guidance until you _are_ in orbital cruise.

Landing Guidance wants to check that you are orbiting the body that's specified in the waypoint command. This is available only when the 'Near surface' event is raised, and that is triggered when you enter orbital cruise.

Also, the radius of the target body, which is essential for calculating range and slope, is only available when the 'Near surface' script in EDDI is executed (see [[How to install the Landing Guidance package|How to#how-to-install-the-landing-guidance-package]] for further details).

Once you start Landing Guidance, EDDI continually updates the current position of the ship, and this allows VoiceAttack to calculate heading, range, and slope, and talk you down to the target location.