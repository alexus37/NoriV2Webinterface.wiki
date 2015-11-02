# Backend

Python/Flask/Tornado based. Renders the usual HTML stuff. Handles Requests to render a scene on the backend and establishes a WebSocket connection to return the rendered image piece by piece.

## Image generation

The renderer generates 50x50 sized subimages with a certain name schema and comunicates with the WebApp when a new subimage is generated. The WebApp forwards the new rendered image(address) to the user, which displays it by placing a new div or img tag at the corresponding location. 
When all subimages are generated a final image will be transmitted to replace all the subimages (we can afford the transfer of the extra image in favor of giving the user the possibility to save the image out of the browser).