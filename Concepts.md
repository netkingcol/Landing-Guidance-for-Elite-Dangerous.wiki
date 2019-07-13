In this section some of the underlying behaviour of Elite Dangerous, VoiceAttak, and EDDI are described. It is not intended to give detailed information on the inner workings of these components, rather just enough information is provided for you to appreciate what is happening during a Landing Guidance sequence. 






### Elite Dangerous reports events

Of particular value to Landing Guidance is that, as you play the game, Elite Dangerous generates a lot of information about what you do and writes that information, as events, in a journal file on your computer.

![Journal Snapshot](https://cdn.discordapp.com/attachments/235791311221948416/599207548477898762/Journal_snapshot.png)

The journal file is available for third-party applications to read and use.

### EDDI reads the journal file

The EDDI application is one such third-party application which is designed to run as a plug-in to the VoiceAttack application. Information that EDDI provides to VoiceAttack can be found here:

[EDDI-VoiceAttack Integration](https://github.com/EDCD/EDDI/wiki/VoiceAttack-Integration)



https://github.com/EDCD/EDDI/wiki/Events

{DEC:Status latitude} a decimal value indicating the ship's current latitude (if near a surface)
{DEC:Status longitude} a decimal value indicating the ship's current longitude (if near a surface)
{DEC:Status altitude} a decimal value indicating the ship's current altitude (if in flight near a surface)