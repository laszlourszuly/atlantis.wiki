The Atlantis library will aid you in "mocking the Internet" on Android. It offers an isolated and ideal representation of the Internet as you want it, without intruding on your application logic.

Now, why would anyone want to do that? One interesting use case could be when performing automated end-to-end testing of your app. When relying on real servers you may find yourself in situations where network latency and server or data availability poses issues and ultimately cause false negatives in your tests. You could, of course, replace parts of your HTTP layer, but then you have that gut feeling telling you that you're not testing what you're delivering and eventually you'll be crying out loud; "Why, oh why, can't I download the Internet?". Well now you can.

### How does it work?

The Atlantis library holds a minimal web server which is started and stopped at will by the target implementation. The web server is configurable to take command over a certain local domain (`localhost`, `127.0.0.1` or alike) and serve pre-configured network responses to certain pre-configured network requests.

The configuration is a JSON based file, placed as an asset in the app. Altogether, this library and its corresponding configuration, can easily be placed in a separate build type or flavor, keeping it isolated from your production configuration, still easily at hand when needed.