The Atlantis library will aid you in "mocking the Internet" on Android. It offers an isolated and ideal representation of the Internet, as you want it, without intruding on your application logic.

##### *Now, why would anyone want to do that?*

* One interesting use case could be when performing automated end-to-end testing of your app. When relying on real servers you may find yourself in situations where network latency and server or data availability poses issues and ultimately causes false negatives in your tests. You could, of course, replace parts of your HTTP layer, achieving the same result, but then you may end up having that gut feeling telling you that you're not testing what you're delivering.

* Another use case could be during early development, when there is a server involved, equally immature as your app. You don't necessarily want to wait for the back-end guys to finish their thing before you can start coding your gorgeous app. With Atlantis you can pretend that there indeed is a fully operational server that returns, well, exactly what you want. When both teams have reached a certain degree of maturity you can just remove Atlantis and the (real) server will respond instead. If you've done your team communication correctly, this exercise should, in your case, just be a matter of removing a few lines of code and some assets.  

* There may be as many other use cases as developers out there. Atlantis is intended to fill a need when you temporarily just must have full control over your network responses. If you have other stories, feel free to share them. Do you miss a feature? File a ticket (tag it as a "feature request") and let's have talk about it.

### How does it work?

The Atlantis library holds a minimal web server which is started and stopped at will by the target implementation (your code). The web server is configured to take command over `http://localhost:8080` and serve pre-configured network responses to any corresponding network requests (targeting `http://localhost:8080`).

The configuration is a JSON based file, placed as an asset along your app resources. A recommended approach is to place Atlantis and it's necessary configuration in a separate build type or flavor, keeping it isolated from your production configuration, still easily at hand when needed. This setup can be seen in action in the sample code as well.