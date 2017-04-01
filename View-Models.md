<div class="wikidoc">

**AppCan/Views and ViewModels**

AppCan works with views and view models like prism, except that it expects you to derive them from specific interfaces.  Prism best practice says create a specific interface for practically everything including your view and view model.  AppCan instead recomends using a standard interface IView or IViewModel.  While its not absolutely required without doing this you won't get many of the benefits. 

Using standard interfaces allows developers that what to create composites of your view or view model to do so more easily, they don't need to reference your specific interface for your class and instead could just create their own and just derive from the standard interfaces.  This can sometimes prevent the need for creating a shared library between app a modules to contain interfaces, and prevents tying to specific types in some cases.

Windows are typically derived from IViewContainer

Views (i.e. UserControls) are derived from IView

ViewModels are derived from IViewModel

ViewModel extensions are derived from IViewModelExtension

**View Model Extensions**

You may notice on the IViewModel interface and extensions property that has a dictionary that maps a string to an IViewModelExtension.  The benefit of this is for easier compositing.  If you wanted to use an existing window/view the way it was except perhaps by injecting another control, you could bind that control to an additional view model (IViewModelExtension) that you add, so that you can leave the existing view model in place.  This allows you to provide additive behaviour without having to completely rewrite a view model interface.

An example of a binding in a xaml file, this example is if you gave your view model extension the name "test":

<div style="color:black; background-color:white">

<pre>Text="{Binding ViewModelExtensions[test].MyViewModelProperty}"
</pre>

</div>

IView interface:

<div style="color:black; background-color:white">

<pre><span style="color:blue">public</span> <span style="color:blue">interface</span> IView
    {
        IContext Context { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
        IViewModel ViewModel { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
        Object DataContext { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }

    }
</pre>

</div>

IViewModel interface:

<div style="color:black; background-color:white">

<pre><span style="color:blue">public</span> <span style="color:blue">interface</span> IViewModel
    {
        IModelContainer ModelContainer { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
        IModel Model { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
        IView View { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
        IRegionManager LocalRegionManager { <span style="color:blue">get</span>; }      

        <span style="color:gray">///</span> <span style="color:gray"><summary></span>
        <span style="color:gray">///</span> <span style="color:green">View model extensions.  This will support adding additional view models</span>
        <span style="color:gray">///</span> <span style="color:green">They can be accessed from a property like this Text="{Binding ViewModelExtensions[test].MyViewModelProperty}"</span>
        <span style="color:gray">///</span> <span style="color:gray"></summary></span>
        Dictionary<<span style="color:blue">string</span>, IViewModelExtension> Extensions { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }

    }
}
</pre>

</div>

IViewContainer interface:

<div style="color:black; background-color:white">

<pre><span style="color:gray">///</span> <span style="color:gray"><summary></span>
    <span style="color:gray">///</span> <span style="color:green">IViewContainer is used for Window classes to indicate that the window can be used as a shell</span>
    <span style="color:gray">///</span> <span style="color:gray"></summary></span>
    <span style="color:blue">public</span> <span style="color:blue">interface</span> IViewContainer : IView
    {
        <span style="color:gray">///</span> <span style="color:gray"><summary></span>
        <span style="color:gray">///</span> <span style="color:green">The View Model</span>
        <span style="color:gray">///</span> <span style="color:gray"></summary></span>
        IViewModel ViewModel { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }

        <span style="color:gray">///</span> <span style="color:gray"><summary></span>
        <span style="color:gray">///</span> <span style="color:green">The context</span>
        <span style="color:gray">///</span> <span style="color:gray"></summary></span>
        IContext Context { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }

        <span style="color:green">//The data context (often points to the same thing as the ViewModel</span>
        Object DataContext { <span style="color:blue">get</span>; <span style="color:blue">set</span>; }
    }
</pre>

</div>

IViewModelExtension interface:

<div style="color:black; background-color:white">

<pre><span style="color:gray">///</span> <span style="color:gray"><summary></span>
    <span style="color:gray">///</span> <span style="color:green">Must be used by any View Model extensions.  The name will be added to the dictionary so it should be unique.</span>
    <span style="color:gray">///</span> <span style="color:gray"></summary></span>
    <span style="color:blue">public</span> <span style="color:blue">interface</span> IViewModelExtension
    {
        <span style="color:blue">string</span> ExtensionName { <span style="color:blue">get</span>; }
    }
</pre>

</div>

</div>