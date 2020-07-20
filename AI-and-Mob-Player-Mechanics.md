### Movement

Player movement has 3 stages based on his state. Out of combat, he is the fastest. When aggro'd, there is a natural movement decrease represented by his overall fear, depending on the monster, he may be faster than them. Other monster types mixed in cause the shackle effect, snaring the player and hindering their escape that much more.

His backwards movement is reduced compared to forward movement as well.

### Player no-control sequences
Players at times will be put on a railed experience, typically after an interaction. For example, if they try the "mount" interaction on the horse, they will lose control and be played through a sequence, experiencing the bucking of the horse and ultimately falling into the water, almost drowning (if we keep this in). It also may be there is a log laying on the forest, and if you try to [e] stand on it, it will slide down and deal damage to you, putting you somewhere inaccessible before.

### Detection

Most creatures see forward, a frontal cone radius, and have an overall limited distance (~30m?) vision compared to the player (~60m?). This gives the player opportunities to observe their guard patterns and make plans of how to either engage or evade combat, as running into creatures should be discouraged for a number of reasons.

### Social Aggro

* When a create engages you, they have a small radius (~30m?) check to see if any other creatures are in line of sight. if they are, they also aggro.
* As a creature chases you, and is moving, it does a periodic pulse (~5m?) where if it happens to path near another creature, it will cause them to aggro as well if they aren't yet.

### Pathfinding and behaviors

* Mobs use A* and typically walk very predictable paths, stopping as well. Others idle standing in one place.
* When they aggro you, depending on their movement type, they will use A* or simply go straight for you. We can expand this for other creature types by designing a "Hide" system, where the monster picks a random location opposite of you to go hide, and may lose aggro based on this
* Aggro is tracked by a (30s?) timer in the mob, with a tick update to see if the player is within it's normal aggro threshold (~30m?) vision and if so resets the timer. Once timer is hit, the mob will return to it's spawn location, continuing whatever it was doing better.