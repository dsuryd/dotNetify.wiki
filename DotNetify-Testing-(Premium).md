DotNetify-Testing is a unit testing framework for dotNetify applications.  

Use it to thoroughly write unit test for your view models. Its main feature is a HubEmulator object that emulates dotNetify's real-time connection.  Take a look at this basic example:

```c#
[TestMethod]
public void HelloWorld_Connect_ReturnsInitialState()
{
   var hubEmulator = new HubEmulatorBuilder()
      .Register<HelloWorldVM>(nameof(HelloWorldVM))
      .Build();

   var client = hubEmulator.CreateClient();

   var response = client.Connect(nameof(HelloWorldVM)).As<dynamic>();

   Assert.AreEqual("Hello", response.FirstName);
   Assert.AreEqual("World", response.LastName);
   Assert.AreEqual("Hello World", response.FullName);
}
```

There are many more APIs that are designed to make it so easy to test real-time data flow between the client and the view model.  It even comes with a utility function to stub any interface you inject to the view model.

## Why is this not FOSS?

My core project, dotNetify, will always be free and open source. It's been fun and gratifying for me to maintain this project, but it is a lot of work.  I've been doing this for a few years now, and it's personally costing me much.  

Many people has found dotNetify to be a great tool for their business, and if you're one of them, I want to give you confidence that it's going to be around and maintained for a long time by making my work on this project sustainable through monetization of non-core features. 

## How do I get this?

I'm not ready yet to open up shop.  But I will be, soon.  Meanwhile, you can register to be notified when I'm ready by emailing me at: admin@dotnetify.net.  You can drop me a note if you want, ask me questions or give me feedback.  I'd love to hear from you!









