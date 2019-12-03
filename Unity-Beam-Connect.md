_User arrives here from [SPLASH](Unity-Beam-Splash) screen._

At the start of this mode/screen a new BeamGameInstance is created and P2P comms are initiated.

For some fixed period of time the game will just sit and listen for new peer/bike announcements and respond by creating the bikes, probably focusing the camera on the most recent one (with some minimum "sticky" time). 

At some point a [JOIN](Unity-Beam-Play) button will appear which will send the user into [PLAY](Unity-Beam-Play) mode.

I guess there oughta be a [CANCEL](unity-Beam-Splash) button as well to send 'em back to the [SPLASH](Unity-Beam-Splash) screen.