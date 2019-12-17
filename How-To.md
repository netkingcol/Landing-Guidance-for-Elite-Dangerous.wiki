This section takes you through the steps to install, set up, and use the Landing Guidance package.

### Prerequisites

The Landing Guidance package was written to run as a VoiceAttack profile using the EDDI plug-in. It requires the following versions of these components:

* VoiceAttack version 1.7.3 or later.
* EDDI version 3.4.1 or later.

If you don't already have these applications installed, you can acquire them through the links on the [[Software Download |Software Download]] page.

### Contents  
[How to install the Landing Guidance package](#how-to-install-the-landing-guidance-package)\
[How to define where you want to land](#how-to-define-where-you-want-to-land)\
[How to set up a waypoint command](#how-to-set-up-a-waypoint-command)\
[How to specify an ad-hoc landing location](#how-to-specify-an-ad-hoc-landing-location)\
[How to use Landing Guidance](#how-to-use-landing-guidance)\
[How to stop Landing Guidance](#how-to-stop-landing-guidance)\
[How to review the landing target](#how-to-review-the-landing-target)\
[How to change the Landing Guidance reporting interval](#how-to-change-the-landing-guidance-reporting-interval)

### How to install the Landing Guidance package

1. Download the Landing Guidance VoiceAttack profile to your computer [from the Releases page](https://github.com/netkingcol/Landing-Guidance-for-Elite-Dangerous/releases/tag/v1.4.0).
1. Open VoiceAttack and decide where you want to put the commands contained in the profile. You can import them into an existing profile (such as EDDI.vap) or you can keep them separate. 

    In the first case you edit the target profile and use the 'Import commands' option, specifying the Landing Guidance profile in the open file dialogue that pops up. 

    To keep Landing Guidance as a separate profile you use the 'Import profile' option on the main screen of VoiceAttack, again specifying the Landing Guidance profile in the open file dialogue. 

    If you have stored Landing Guidance in its own profile and you want to make its commands available while running a different profile (e.g. EDDI.vap), you can use the 'Include commands from other profiles' option, which can be found on the 'Options and overrides for this profile' window when editing your main profile, .

1. Close VoiceAttack and open the EDDI application.
1. Select the SpeechResponder tab and find the 'Near surface' event.
1. Select 'Edit' and insert the following lines of script: 

    ```
    
    {SetState("body_radius", 0.0)}

        {if event.approaching_surface:

            {_ Fetch from context}
            {set reportbody to BodyDetails(event.bodyname, event.systemname)}

        {if reportbody.name && reportbody.name != "":
            {SetState("body_radius", reportbody.radius)}
        }
    }

    ```    
    (Thanks to MarkAusten for this)

1. Close the EDDI application and restart VoiceAttack.

### How to define where you want to land

Landing Guidance needs to know a number of things, set up in VoiceAttack variables, in order to help you land on a planet or moon. Two scenarios are envisaged:

* You want to land at a given location on a known body. Maybe it's the location where you plan to meet other players as part of an expedition, or it's a well-known place, like Dav's Hope that you want to go back to a number of times.
* You want to make an ad-hoc landing at a given location on a body in your current system.

To accommodate these scenarios, two methods are available for specifying where you want to land:

* The first method involves setting up and storing in your VoiceAttack profile a 'waypoint' command which creates the appropriate variables. This command is available for repeated use.
* The ad-hoc method allows you to speak the latitude and longitude of your chosen landing zone. There variables are used during the landing guidance and are cleared when you arrive at your destination.

In both scenarios, the radius of the target body is needed to perform the landing guidance calculations; this is determined as you approach the body. The means of finding it are discussed (TODO - link to radius determination). 

### How to set up a waypoint command

For the long-term storage of landing locations, you set up 'waypoint' commands each of which holds the following information:

* The full name of the body on which you want to land.
* The latitude and longitude on that body of the place you want to land.

You set up a waypoint command by following these steps:

1. In VoiceAttack, edit the profile that contains Landing Guidance.
1. Create a new command by clicking the New Command button or by duplicating an existing waypoint command. A sample waypoint command is supplied as part of the Landing Guidance profile.
1. Give the command a suitable name - one that you can easily recognise. One suggestion is to include the name of the target body in the command name.
1. Create the following statements, substituting your target body name for the example given here. Also put in your own target latitude and longitude values, which don't have to be integers; you can specify them to four decimal places if you wish, as seen in the HUD of your ship.
    ```
    Set Text [targetBodyName] to 'Flyue Hypae LD-S e4-9 a 1 a
    Set decimal [targetLatitude] value to 25
    Set decimal [targetLongitude] value to 65
    Write [Blue] 'latitude {DEC:targetLatitude}, longitude {DEC:targetLongitude}' to log
    Write [Blue] 'Waypoint is on body {TXT:targetBodyName}' to log
    Say, 'Waypoint set'
    ```
1. Save the command by clicking OK.

You can create as many waypoint commands as you like in advance of using them. A typical scenario might be you are joining an expedition and the places where you will meet other commanders have been scouted and published. You can set up all of these places in waypoint commands and use each one in turn when the time comes to land. By saving locations in waypoint commands you can return to a given place as many times as you like; just execute the waypoint command as you approach the target body.

### How to specify an ad-hoc landing location

In this scenario, you've decided to land at a given location on a body that you're approaching. To allow you to specify the landing co-ordinates, the Landing Guidance profile lets you speak the position using the Latitude and Longitude commands. In fact the profile has a generalised number capture ability which is used in a number of ways. Clearly, to perform these actions your microphone must be enabled and VoiceAttack must be listening for your commands. To capture a latitude, use the following steps:

1. Say 'latitude'. The profile responds with, 'Tell me the latitude.'
2. Say the first digit of the latitude, or 'minus' if the latitude is south of the equator. The digit, or minus sign, will be displayed in the VoiceAttack log, to show you that's it's been detected.
3. Say the second and subsequent digits of the latitude slowly and carefully, allowing enough time for the profile to display the number as you construct it. Say 'point' to include a decimal point in your latitude (You can only specify one 'point' in a number; subsequent 'points' are ignored).
4. When you have spoken all of the digits of the latitude, say 'number complete'.
5. The profile checks that the latitude is in the range [-90..90]. If the spoken value is out of this range, a message is spoken and the number is ignored. You must speak a valid latitude to use Landing Guidance in this scenario.
6. If the spoken latitude is valid, the profile will report the value that was captured.

You specify the longitude in the same way, remembering that longitude values fall in the range [-180..180].

### How to use Landing Guidance

This section describes how to use Landing Guidance in the scenario when you are using pre-defined waypoint commands. If you are using the ad-hoc approach and have specified a landing zone by speaking its latitude and longitude, begin at step 2.

With a waypoint command created and having travelled to the system that contains the target body, you are ready to be guided to the location it defines. As delivered, Landing Guidance is initiated by pressing * on the numeric keypad (note you can change this by editing the 'Landing Guidance' command if it conflicts with an existing binding or if you don't have a numeric keypad). The following steps refer to this as the 'activation key'.

1. Execute the waypoint command that specifies the landing zone. You can do this at any time, even while at some distance from the target body. 
1. Approach the target body until you enter orbital cruise. At this time you can start Landing Guidance by saying the phrase 'Landing Guidance' or by pressing the activation key. 

    If you try to start Landing Guidance when no target is defined (you didn't execute step 1.) a warning is issued and Landing Guidance is stopped. You need to execute step 1. to tell Landing Guidance where you want to land, and then start Landing Guidance again.

    Landing Guidance will validate the latitude and longitude that you have specified. Latitude must be in the range [-90..90] and longitude must be in the range [-180..180]. If these conditions are not met then warning messages are issued and Landing Guidance is stopped.

    The radius of the target body is required to calculate the range and slope from your current position to the destination. The radius becomes available to Landing Guidance after you enter orbital cruise, that's why you don't start Landing Guidance while you are at a higher altitude. If you try to start Landing Guidance before you are in orbital cruise, a warning is given and Landing Guidance is stopped.

    As you enter orbital cruise the name of the body you are orbiting becomes available. When you start Landing Guidance it will check that this is the same body as specified in the waypoint command. It warns you if you are orbiting the wrong body and Landing Guidance is stopped.

1. If a valid waypoint is defined, and the radius of the body is available, and you are orbiting the right body, then Landing Guidance starts to calculate and report the heading you need to fly to take you to the destination. It also tells you the range in kilometres and the slope below the horizontal to the destination.

    Steer your ship onto the given heading. It can be helpful to fly 'side-on' to the body so pulling back on your joystick increases your heading, pushing it decreases your heading.

    Listen to the reports of slope and range. As you approach the target location the slope will increase and the range will fall. This is where your judgement is required. While still several thousand kilometres from your destination you can fly quickly in the 'blue-zone' of orbital cruise, but as you come closer you need to throttle back and start to lower the nose.

    You need to be aware of and control your altitude so you don't drop into the glide too soon. It's also a factor that it takes several seconds to tell you the range, so be aware that you are closer to the destination than the distance reported because you're moving. With care and practice you will soon be landing within a few kilometres of where you want to be.

### How to stop Landing Guidance

If at any time you want stop the landing guidance profile you can say 'Stop Guidance'. 

Landing Guidance will be stopped automatically when you fly within 500 metres of your target location. At this time the waypoint details are cleared.

### How to review the landing target

If you aren't sure which waypoint, if any, you have set up, you can have VoiceAttack write the details to the log by saying 'Show Target'.

### How to change the Landing Guidance reporting interval

By default, the Landing Guidance profile will report heading, range, and slope as quickly as it can. If you find that this is too frequent - for instance if you want to land on a particularly large body, then you can change the reporting interval.

1. Speak the command 'set Landing Guidance interval'. The profile responds with 'speak a number between one and nine.' The number referred to is the pause in seconds between reported calculations.
1. Speak the interval you require, for example: 'five', followed by 'number complete'. The profile will respond with the message: 'The Landing Guidance interval is set to five seconds'.