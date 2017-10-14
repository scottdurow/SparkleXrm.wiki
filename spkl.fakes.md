spkl.fakes provides a simple way of mocking the Dynamics 365 Plugin/Workflow and Organization Service.

```
using (var pipline = new PluginPipeline(
                FakeMessageNames.Create, 
                FakeStages.PreOperation, 
                new Entity("account")))
{
    var plugin = new AccountPlugin();
    try
    {
        pipline.Execute(plugin);
    }
}
```

spkl.fakes is different to other unit test frameworks for Dynamics 365 in that it uses Microsoft fakes and adopts a emulator approach rather than trying to reimplement the whole of the Dynamics run time. 

You provide the expected calls that your code will call and spkl.fakes will report if anything unexpected happens.

