The Atlantis library will aid you in "mocking the Internet" on Android. It offers an isolated and ideal representation of the Internet, as you want it, without intruding on your application logic.

#### Testing

One interesting use case could be when performing automated end-to-end testing of your app. When relying on real servers you may find yourself in situations where network latency and server or data availability poses issues and ultimately causes false negatives in your tests. You could, of course, replace parts of your HTTP layer, achieving the same result, but then you may end up having that gut feeling telling you that you're not testing what you're delivering.

#### Early development

Another use case could be during early development, when there is a server involved, equally immature as your app. You don't necessarily want to wait for the back-end guys to finish their thing before you can start coding your gorgeous app. With Atlantis you can pretend that there indeed is a fully operational server that returns, well, exactly what you want. When both teams have reached a certain degree of maturity you can just remove Atlantis and the (real) server will respond instead. If you've done your team communication correctly, this exercise should, in your case, just be a matter of removing a few lines of code and some assets.  

### How does it work?

The Atlantis library holds a minimal web server which is started and stopped at will by the target implementation (your code). The web server is configured to take command over `http://localhost:8080` and serve pre-configured network responses (by you) to any corresponding network requests targeting `http://localhost:8080`.

The server is positioned between your app, still in your apps sandbox, though, and the real Internet, hence, it doesn't require any modification to your internal HTTP layer what so ever; you are testing what you're delivering and you're delivering what you're developing. No temporary code, no mocked objects, only real and lovable code.

The *configuration* can either be done in a JSON based file, placed as an asset along your app resources, or be built programmatically as an object tree. A recommended approach when integrating with Atlantis is to place it and any additional configuration JSON assets or object initialization code in a separate build type or flavor, keeping it isolated from your production build, still easily at hand when needed. This setup can be seen in action in the sample code, where the `debug` build type holds the Atlantis stuff.