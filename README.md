# Marketplace meetup check (Node liveness, JavaScript)

Lets two people confirm each other before a sale meetup. Built for Node liveness in JavaScript.

Each party verifies a selfie in-app so both know the other matches their profile photo.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Worth knowing

There is no auth on this endpoint. Put it behind something before you expose it.

## Going further

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

This is example code, not production. Tune the thresholds before shipping.
