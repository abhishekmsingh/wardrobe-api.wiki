## API Model

* The API model is defined in the `wardrobe-api` repository as Python classes, which is exposed in JSON format via the `/openapi.json` route on the backend server. 
* Our Svelte front-end fetches this JSON using the backend API and uses an OpenAPI typescript generator to generate code for models and REST calls. 
* This way we only need to maintain and change our model in our backend server, and the frontend has an NPM script to fetch the same and update the generated typescript code.

### Updating the model
Make sure your backend server is running at `localhost:8000`, if running on some other port then modify the `generate-client` script in `package.json` to point to that port.
1. This is what the NPM script looks like
```bash
openapi --input http://localhost:8000/openapi.json --output ./src/client
```
2. Generate the client for the server in the `src/client` dir, if not already present:
```bash
npm run generate-client
```
3. Modify the `OpenAPI.BASE` var to point to your backend server.