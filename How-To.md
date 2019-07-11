This section takes you through the steps to install, set up, and use the Landing Guidance package.

### Prerequisites

The Landing Guidance package was written to run as a VoiceAttack profile using the EDDI plug-in. It requires the following versions of these components:

* VoiceAttack version 1.7.3 or later.
* EDDI version 3.4.1 or later.

If you don't already have these applications installed, you can acquire them through the links on the [[Software Download page|Download Required Software]]

##### Table of Contents  
<project URL#<wow to set up a waypoint command to specify where you want to land>
[How to install the Landing Guidance package](How to install the Landing Guidance package)  
[How to set up a waypoint command to specify where you want to land][### How to set up a waypoint command to specify where you want to land]

### How to install the Landing Guidance package

1. Download the Landing Guidance VoiceAttack profile to your computer. TODO place link to Releases here.
1. Open VoiceAttack and import the profile. You can embed the profile's commands into an existing profile (such as EDDI.vap) or keep them separate.
1. Close VoiceAttack and open the EDDI application.
1. Select the SpeechResponder tab and find the 'Near surface' event.
1. Select 'Edit' and insert the following lines of script: 

    >  
    >    {SetState("body_radius", 0.0)}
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

### How to set up a waypoint command to specify where you want to land


