# Copy room state from 1 room to another

Including EVERYTHING:

* Instrument preset banks
* Instrument live settings
* SEquencer live settings & banks
* Room patches & metadata
* Graffiti

probably other stuff... well there's no 1-click way to do this but it's possible with a tiny bit of JSON editing.

1. copy server state, which will be an array of rooms
2. isolate the one you want to copy; just remove all the other rooms.
3. change the roomID to the one you want to paste to.
4. Paste the edited server state. bam.

This will only work when the instrument closets are exactly the same. Otherwise I have no idea what would happen, and should be tested in dev first.