# Node liveness: Badge face login

Opens coworking doors and desks with a face instead of a badge. This is the Node liveness version, written in JavaScript.

Members enrol once. The door reader sends a capture and gets back a member id or nothing.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Notes

There is no auth on this endpoint. Put it behind something before you expose it.

Feel free to copy any of this into your own project.
