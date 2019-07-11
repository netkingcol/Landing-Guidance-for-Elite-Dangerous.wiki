This section takes you through the steps to install, set up, and use the Landing Guidance package.

### Prerequisites

The Landing Guidance package was written to run as a VoiceAttack profile using the EDDI plug-in. It requires the following versions of these components:

* VoiceAttack version 1.7.3 or later.
* EDDI version 3.4.1 or later.

If you don't already have these applications installed, you can acquire them through the links on the [[Software Download page|Download Required Software]]

### Contents  
[How to install the Landing Guidance package](#how-to-install-the-landing-guidance-package)\
[How to set up a waypoint command](#how-to-set-up-a-waypoint-command)

### How to install the Landing Guidance package

1. Download the Landing Guidance VoiceAttack profile to your computer. TODO place link to Releases here.
1. Open VoiceAttack and import the profile. You can embed the profile's commands into an existing profile (such as EDDI.vap) or keep them separate.
1. Close VoiceAttack and open the EDDI application.
1. Select the SpeechResponder tab and find the 'Near surface' event.
1. Select 'Edit' and insert the following lines of script: 

    >  
    >    {SetState("body_radius", 0.0)}
    >
    >        {if event.approaching_surface:}
    >
    >            {_ Fetch from context}
    >            {set reportbody to BodyDetails(event.bodyname, event.systemname)}
    >
    >        {if reportbody.name && reportbody.name != "":
    >            {SetState("body_radius", reportbody.radius)}
    >        }
    >    }
    >
    
 
1. Close the EDDI application and restart VoiceAttack.

### How to set up a waypoint command

Landing Guidance needs to know a number of things in order to help you land on a planet or moon.

* The full name of the body on which you want to land.
* The latitude and longitude on that body of the place you want to land.
* The radius of the target body.

The radius of the body is determined as you approach it and the means of finding it are discussed (TODO - link to radius determination). You provide Landing Guidance with the other pieces of information by creating and executing a VoiceAttack command. In Landing Guidance these are called Waypoint commands.

1. In VoiceAttack, edit the profile that contains Landing Guidance.
1. Create a new command by clicking the New Command button or by duplicating an existing Waypoint command.
1. Give the command a suitable name, one that you can easily recognise. One suggestion is to include the name of the targe body in the command name.
1. Create the following statements, substituting your target body name for the example given here. Also put in your own target latitude and longitude values, which don't have to be integers; you can specify them to four decimal places if you wish, as seen in the HUD of your ship.

    `Set Text [targetBodyName] to 'Flyue Hypae LD-S e4-9 a 1 a'`\
    `Set decimal [targetLatitude] value to 25`\
    `Set decimal [targetLongitude] value to 65`\
    `Write [Blue] 'latitude {DEC:targetLatitude}, longitude {DEC:targetLongitude}' to log`\
    `Write [Blue] 'Waypoint is on body {TXT:targetBodyName}' to log`\
    `Say, 'Waypoint set'`
1. Save the command by clicking OK.

 The name of the body is needed so that Landing Guidance can check that you are approaching the right planet/moon and the latitude and longitude define the landing zone. You need to put this information into a VoiceAttack command and execute that command


