There is a special project type “Ghost Adapter Tester” for testing and debugging an adapter included in the adapter package. When created you will simulate the message processing and build your Link from code instead from the Ghost Studio. You should create the Tester project in the same solution as the adapter you want to test.
The Link generation is done by creating a MockupSetup class in which you add adapters, create Nodes and do all the bindings that will form the Link.
```C#
MockupSetup setup = new MockupSetup(new MockupSettings
{
    UseRx = false,
    EnableMultiThreading = true,
    //Proxy = new WebProxy("http://proxy.domain.com:8080")
    //{
    //    UseDefaultCredentials = true
    //}
});
```
There are two ways of adding an Adapter; by local code or by a NuGet package.
```C#
AdapterConfigInfo file_FileSourceAssembly = new AdapterConfigInfo
{
  NuGetPkg = "GhostNodes.SourceAssembly.File"
};
```
Or
```C#
AdapterConfigInfo file_FileSourceAssembly = new AdapterConfigInfo
{
  FullPath = @"D:\GhostLabs\GhostNodesGit\Adapters\SourceAdapters\File\bin\Debug\netstandard2.0\GhostNodes.SourceAssembly.File.dll",
};

setup.Adapters.Add(file_FileSourceAssembly);
```
When adapter is loaded from a NuGet package the adapter will be downloaded from the Ghost NuGet repository. This is so you may use existing adapters to build a Link with your own custom adapter you want to debug and test.

In the other option you need to point to the adapter assembly file which should be on your local file system.

To configure the adapter, you will need to create a NodeConfigInfo object that uses the adapter.
```C#
NodeConfigInfo file_SourceNode = new NodeConfigInfo()
{
    Name = "S1",
    NodeType = NodeType.Source,
    AdapterConfigInfo = file_FileSourceAssembly,
    Parameters = new List<Param>()
    {
        Param.Create("Path", @"D:\GhostNodes Test\FileDrop3"),
        Param.Create("Filter", "*.*")
    }
};
```
Here you will need to match the NodeType correctly and at a minimum add Params for all mandatory properties.
To finally build the Link you need to add and bind the Nodes.
```
setup.AddNode(file_SourceNode);
setup.AddNode(void_DestinationNode, new List<Guid>() { file_SourceNode.UniqueId });
``` 
Then the Link is finally ready to be processed. This is done by starting the Message-Engine
 ``` 
setup.StartEngine();
``` 

Set Adapter Tester project as “Startup Project” and set some breakpoints in the Adapter. 
Hit F5 to start debugging…

