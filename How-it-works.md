#### Minimal web server

The Atlantis library holds a minimal web server which is started and stopped at will by the target implementation (your code). The web server is configured to take command over `http://localhost:8080` and serve pre-configured network responses (by you) to any corresponding network requests targeting `http://localhost:8080`.

#### How it integrates with your app

The server is positioned between your app, still in your apps sandbox, though, and the real Internet, hence, it doesn't require any modification to your internal HTTP layer what so ever; you are testing what you're delivering and you're delivering what you're developing. No temporary code, no mocked objects, only real and lovable code.

#### How it's configured

The *configuration* can either be done in a JSON based file, placed as an asset along your app resources, or be built programmatically as an object tree. A recommended approach when integrating with Atlantis is to place it and any additional configuration JSON assets or object initialization code in a separate build type or flavor, keeping it isolated from your production build, still easily at hand when needed. This setup can be seen in action in the sample code, where the `debug` build type holds the Atlantis stuff.