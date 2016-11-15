The Atlantis library will aid you in "mocking the Internet" for your Android app. It offers means of delivering custom tailored responses to network requests made by your app, without forcing you to do massive changes to your code.

#### Testing

One interesting use case could be when performing automated end-to-end testing of your app. When relying on real servers you may find yourself in situations where network latency and server or data availability poses issues and ultimately causes false negatives in your tests. You could, of course, replace parts of your HTTP layer, achieving the same result, but then you may end up having that gut feeling telling you that you're not testing what you're delivering.

#### Early development

Another use case could be during early development, when there is a server involved, equally immature as your app. You don't necessarily want to wait for the back-end guys to finish their thing before you can start coding your gorgeous app. With Atlantis you can pretend that there indeed is a fully operational server that returns, well, exactly what you want. When both teams have reached a certain degree of maturity you can just remove Atlantis and the (real) server will respond instead. If you've done your team communication correctly, this exercise should, in your case, just be a matter of removing a few lines of code and some assets.  
