__DotNetify-Testing is a unit testing framework for dotNetify applications.__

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

   Assert.AreEqual("Hello", (string) response.FirstName);
   Assert.AreEqual("World", (string) response.LastName);
   Assert.AreEqual("Hello World", (string) response.FullName);

   response = client.Dispatch(new { FirstName = "Hi" }).As<dynamic>();
   Assert.Equal("Hi World", (string) response.FullName);
}
```

The APIs are designed to make it so easy to test asynchronous, real-time data flow between the client and the view model. 

## Why is this not FOSS?

My core project, dotNetify, will always be free and open source. It's been fun and gratifying for me to maintain this project, but it is a lot of work.  Many people has found dotNetify to be a great tool for their business, and if you're one of them, I want to give you confidence that it's going to be around and maintained for a long time by making my work on this project sustainable through monetization of non-core features such as this one. 

## How do I get this?

I'm not yet ready to make this available, but it will be soon.  Meanwhile, you can register to be notified when I'm ready by emailing me at: admin@dotnetify.net.  You can drop me a note if you want, ask me questions or give me feedback.  I'd love to hear from you!









