The Aldrin Autopilot is designed with the goal of achieving a soft landing, on any airless body, within 1km of a target landing site. This is achieved by simulating a descent and formulating a descent plan to follow, then utilising relatively simple feedback loops to guide a craft down to it's landing site.

The main use-case for the program is in Realism Overhaul, where the difficulty of performing the landing, and the signal delay to robotic spacecraft render manual guidance difficult or impossible. Being able to target specific landing sites allows scientific missions to target specific biomes, or spacecraft to land in close proximity to each other for the facilitation of surface outpost operations.

The landing autopilot features three modes for selecting a landing target. These are checked in order and once any target is found, it will not check further, nor ask for confirmation:

Waypoint guidance- if a waypoint named "Aldrin LZ" exists, this is set as the target landing zone

Target Vessel guidance- if there is no waypoint, but a ship or flag is targeted which is landed on the planet/moon below, the target ship's position is used, offset a certain distance towards the start of the descent burn to avoid overflying the target Vessel

"Unguided"- if no target is selected, the ship instead sets the target to be a quarter orbit ahead of its current position. USE WITH CARE; see the limitations page for details