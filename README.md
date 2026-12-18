# Pong-But-There-Is-a-Boss

The client controls joining the lobby and readying up, The host controls the creation of the lobby/room and starting the match after all players ready up, and either host or client should be able restart the match (I think. I don't really remember)

Relay is being used how it's supposed to, as it appeared in the multiplayer sessions code. It activates when the host creates a lobby, which is somehow when the ball physics and the boss become tangible and interact with each other with seemingly Dynamic physics. I don't know how that happened either when network rigidbodies are kinematic by default. It's magic, but I'm not about to start complaining LMAO. 

One known networking problem is that my game does not connect in the editor, and its either because of A) school wi-fi firewall, B) it cannot test locally, or C) my macbook is cursed. Im hoping it works on your end, but I've run out of time and patience to continue testing this thing ~v~
