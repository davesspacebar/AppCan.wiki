<div class="wikidoc">

**Configuration**

Configuration files you can use with an AppCan app.

A ContextDef/Region definition file often call ContextsDefs.xml.

This file allows defining of ContextDef's, the types within them and regions.

 That file can reference a somewhat standard unity configuration file like unity.config.

**The contextdefs section**

This contains one or more contextdef elements. 

Properties

unitconfigfile - This property can be set to the name of a file for using the full unity configuration options.  In the config file, Unity section names should match contextdef names to have them registered to the context.

**Contextdef element**

_Properties_

name - This is the name of the context that contained elements should be registered into.

 createop - This can be  <span style="font-family:Consolas; font-size:x-small"><span style="font-family:Consolas; font-size:x-small">ViewFirst, ViewModelFirst or  None.  This indicates which class should be created first when a context is created, this allows for View first or ViewModel first functionality.</span></span>

<span style="font-family:Consolas; font-size:x-small"><span style="font-family:Consolas; font-size:x-small"> </span></span>

_Elements_

Contains an optional registertypes element that itself will contain registertype.

Contains an optional regions element that itself will contain region elements.

**registertypes element**

Cotains registertype elements.

**registertype element**

Contained in a register types element.

_Properties_

alias - The type that must be used to resolve for the unity container (optional)

type - The underlying type that will be instatiated (required)

**regions element**

Contains region elements

region element

These are used to register types with a region (and if needed a context to resolve them from).

Properties

name - Name of the region

type - type to resolve for this region

context - (optional) the context to use to resolve the type from.

Example configuration file from HelloWorld sample Contexts.xml:

<div style="color:black; background-color:white">

<pre>

<div style="color:black; background-color:white">

<pre><span style="color:blue"><?</span><span style="color:#a31515">xml</span> <span style="color:red">version</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">1.0</span><span style="color:black">"</span> <span style="color:red">encoding</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">utf-8</span><span style="color:black">"</span> <span style="color:blue">?></span>

<span style="color:blue"><</span><span style="color:#a31515">contextdefs</span> <span style="color:red">unityconfigfile</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">unity.config</span><span style="color:black">"</span><span style="color:blue">></span>
  <span style="color:blue"><</span><span style="color:#a31515">contextdef</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorld.Shell</span><span style="color:black">"</span><span style="color:blue">></span>
    <span style="color:blue"><</span><span style="color:#a31515">regions</span><span style="color:blue">></span>
      <span style="color:blue"><</span><span style="color:#a31515">region</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MainRegion</span><span style="color:black">"</span> <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">AppCan.wpf.Views.IView,AppCan.wpf</span><span style="color:black">"</span> <span style="color:red">context</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorld.Region.MainRegion</span><span style="color:black">"</span><span style="color:blue">/></span>
    <span style="color:blue"></</span><span style="color:#a31515">regions</span><span style="color:blue">></span>

    <span style="color:blue"><</span><span style="color:#a31515">registertypes</span><span style="color:blue">></span>
      <span style="color:blue"><</span><span style="color:#a31515">registertype</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">AppCan.wpf.Views.IViewContainer,AppCan.Wpf</span><span style="color:black">"</span> <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorld.Shell, HelloWorld</span><span style="color:black">"</span> <span style="color:blue">/></span>
      <span style="color:blue"><</span><span style="color:#a31515">registertype</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">AppCan.wpf.Views.IViewModel,AppCan.wpf</span><span style="color:black">"</span> <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorld.ShellViewModel, HelloWorld</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"></</span><span style="color:#a31515">registertypes</span><span style="color:blue">></span>

  <span style="color:blue"></</span><span style="color:#a31515">contextdef</span><span style="color:blue">></span>

  <span style="color:blue"><</span><span style="color:#a31515">contextdef</span> <span style="color:red">name</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorld.Region.MainRegion</span><span style="color:black">"</span><span style="color:blue">></span>
    <span style="color:blue"><</span><span style="color:#a31515">registertypes</span><span style="color:blue">></span>

      <span style="color:blue"><</span><span style="color:#a31515">registertype</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">AppCan.wpf.Views.IView,AppCan.Wpf</span><span style="color:black">"</span> <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorldModule.Views.HelloWorldView, HelloWorldModule</span><span style="color:black">"</span> <span style="color:blue">/></span>
      <span style="color:blue"><</span><span style="color:#a31515">registertype</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">AppCan.wpf.Views.IViewModel,AppCan.wpf</span><span style="color:black">"</span> <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">HelloWorldModule.Views.HelloWorldViewModel, HelloWorldModule</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"></</span><span style="color:#a31515">registertypes</span><span style="color:blue">></span>

  <span style="color:blue"></</span><span style="color:#a31515">contextdef</span><span style="color:blue">></span>

<span style="color:blue"></</span><span style="color:#a31515">contextdefs</span><span style="color:blue">></span>
</pre>

</div>

</pre>

<pre>Example of a somewhat standard unity.config file that is referred to by Contexts.xml file.  
This can be used to take advantage of the full power of the unity configurations.  The only  
difference is you should name the configSections, section name= to the name of the ContextDef  
you want the types to be registered with.  The Contexts.xml file refers to this file in its  
<contextdefs unityconfigfile="unity.config"> unityconfigfile property is the name of the file to  
use (optional).</pre>

<pre>

<div style="color:black; background-color:white">

<pre><span style="color:blue"><?</span><span style="color:#a31515">xml</span> <span style="color:red">version</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">1.0</span><span style="color:black">"</span> <span style="color:red">encoding</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">utf-8</span><span style="color:black">"</span> <span style="color:blue">?></span> 
<span style="color:blue"><</span><span style="color:#a31515">configuration</span><span style="color:blue">></span>

<span style="color:blue"><</span><span style="color:#a31515">configSections</span><span style="color:blue">></span>
  <section name="HelloWorld.Shell"
            type="Microsoft.Practices.Unity.Configuration.UnityConfigurationSection,
                 Microsoft.Practices.Unity.Configuration" />
<span style="color:blue"></</span><span style="color:#a31515">configSections</span><span style="color:blue">></span>

<span style="color:blue"><</span><span style="color:#a31515">HelloWorld.Shell</span><span style="color:blue">></span>

  <span style="color:blue"><</span><span style="color:#a31515">typeAliases</span><span style="color:blue">></span>

    <span style="color:green"><!-- Lifetime manager types --></span>
    <typeAlias alias="singleton"
         type="Microsoft.Practices.Unity.ContainerControlledLifetimeManager,
               Microsoft.Practices.Unity" />
    <typeAlias alias="external"
         type="Microsoft.Practices.Unity.ExternallyControlledLifetimeManager,
               Microsoft.Practices.Unity" />

    <span style="color:green"><!-- User-defined type aliases --></span>
    <span style="color:blue"><</span><span style="color:#a31515">typeAlias</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">IMyInterface</span><span style="color:black">"</span>
         <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyApplication.MyTypes.MyInterface, MyApplication.MyTypes</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"><</span><span style="color:#a31515">typeAlias</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyRealObject</span><span style="color:black">"</span> 
         <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyApplication.MyTypes.MyRealObject, MyApplication.MyTypes</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"><</span><span style="color:#a31515">typeAlias</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">IMyService</span><span style="color:black">"</span>
         <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyApplication.MyTypes.MyService, MyApplication.MyTypes</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"><</span><span style="color:#a31515">typeAlias</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyDataService</span><span style="color:black">"</span>
         <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyApplication.MyTypes.MyDataService, MyApplication.MyTypes</span><span style="color:black">"</span> <span style="color:blue">/></span>
    <span style="color:blue"><</span><span style="color:#a31515">typeAlias</span> <span style="color:red">alias</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyCustomLifetime</span><span style="color:black">"</span> 
         <span style="color:red">type</span><span style="color:blue">=</span><span style="color:black">"</span><span style="color:blue">MyApplication.MyLifetimeManager, MyApplication.MyTypes</span><span style="color:black">"</span> <span style="color:blue">/></span>

  <span style="color:blue"></</span><span style="color:#a31515">typeAliases</span><span style="color:blue">></span>

  <span style="color:blue"><</span><span style="color:#a31515">containers</span><span style="color:blue">></span>

    <span style="color:blue"><</span><span style="color:#a31515">container</span><span style="color:blue">></span>

      <span style="color:blue"><</span><span style="color:#a31515">types</span><span style="color:blue">></span>

      <span style="color:blue"></</span><span style="color:#a31515">types</span><span style="color:blue">></span>

    <span style="color:blue"></</span><span style="color:#a31515">container</span><span style="color:blue">></span>

  <span style="color:blue"></</span><span style="color:#a31515">containers</span><span style="color:blue">></span>

<span style="color:blue"></</span><span style="color:#a31515">HelloWorld.Shell</span><span style="color:blue">></span>

<span style="color:blue"></</span><span style="color:#a31515">configuration</span><span style="color:blue">></span>

</pre>

</div>

</pre>

</div>

</div>