## Create a room

In the [Element](https://element.io) app:

1. Click the `+` next to "Rooms" in the sidebar and click "Create new room"
2. Give the room a name
3. If you want anyone to be able to join, toggle to make it public, and give it a room address (e.g. `#my-new-room:matrix.joshmock.com`); just be warned that anyone, from any Matrix server, will be able to find and join that room if they look around long enough.
4. Click "Create Room"

## After creating a room

1. In the sidebar, hover over your new room and click "Settings"
6. Under "Security & Privacy" update "who can access this room?" to "Anyone who knows the room's link, including guests"

This allows users to join channels even if their account is on another Matrix server (e.g. matrix.org, probably the largest public server). [See details about federation](https://www.matrix.org/faq/#what-does-federated-mean%3F) if this is confusing. The important thing is that these settings help to ensure participation in the channel is possible for anyone.

## Notes

These settings will create a room that anyone, on any Matrix server, can discover and join. This means that, right now, any public room on `matrix.joshmock.com` only has the _illusion_ of privacy because of the server's relative [obscurity](https://en.wikipedia.org/wiki/Security_through_obscurity).

If, in the future, we want to prevent any random person from joining, observing or participating in a room, we can lock things down by making rooms invite only or experiment with getting rid of room addresses and not publishing rooms to the server's public room directory.