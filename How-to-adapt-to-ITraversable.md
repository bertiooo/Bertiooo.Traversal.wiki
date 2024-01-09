Sometimes you will find it difficult to implement the interface `ITraversable<T>`, either because the property names of your class do not fit
or because the collection type of the children property differs from `IEnumerable<T>`. In this case, you can choose between two options:

**1. Use the `AsTraversable()` extension method to define how parent and children of the node should be retrieved.**

This will wrap a `DefaultTraversableAdapter` around your node. In order to retrieve the nodes later on, you must use the `Instance` property of the adapter.
```
MyNode node;
IEnumerable<MyNode> descendants = node.AsTraversable(n => n.CustomParent, n => n.CustomChildren).Descendants().Select(x => x.Instance);
```
or simply use the shortcut:
```
descendants = node.Descendants(n => n.CustomChildren);
```
In order to use the `AsTraversable()` or shortcut extensions, your class must implement the empty interface `ITraversalConvertible`, which does not require you to implement any properties or methods. Its purpose is to provide an interface as generic constraint for the extension methods, as an extension method for any class would be bad practice. If for some reason, you can not implement this interface on the class you want to traverse, then I recommend to copy the contents of [TraversalConvertibleExtensions.cs](https://github.com/bertiooo/Bertiooo.Traversal/blob/master/Traversal/TraversalConvertibleExtensions.cs) into your own project and override the generic constraints as you wish.

**2. Implement the `ITraversalConvertible<TInstance>` interface by defining an `AsTraversable()` method in your node class.**

```
public class MyNode : ITraversalConvertible<MyNode>
{
	private AbstractTraversableAdapter<MyNode>? adapter;

	public MyNode? CustomParent { get; set; }

	public IList<MyNode> CustomChildren { get; set; } = new List<MyNode>();

	public AbstractTraversableAdapter<MyNode> AsTraversable()
	{
		// lazy instantiation
		if(adapter == null)
		{
			adapter = new DefaultTraversableAdapter<MyNode>(this, x => x.CustomParent, x => x.CustomChildren);
		}
		
		return adapter;
	}
}
```
You can also define your own adapter by deriving from `AbstractTraversableAdapter`. This abstract adapter will take care of caching already instantiated adapters, so you don't need to worry about this in `CreateAdapter()`. 
```
public class MyNodeToTraversableAdapter : AbstractTraversableAdapter<MyNode>
{
	public MyNodeToTraversableAdapter(MyNode node) : base(node)
	{
	}

	protected override MyNode? ParentInstance => this.Instance.CustomParent;

	protected override IEnumerable<MyNode> ChildInstances => this.Instance.CustomChildren;

	protected override AbstractTraversableAdapter<MyNode> CreateAdapter(MyNode convertible)
	{
		return new MyNodeToTraversableAdapter(convertible);
	}
}
```
and return the adapter in the `AsTraversable()` method:
```
public class MyNode : ITraversalConvertible<MyNode>
{	
	private AbstractTraversableAdapter<MyNode> adapter;

	// ...

	public AbstractTraversableAdapter<MyNode> AsTraversable()
	{
		// lazy instantiation
		if(adapter == null)
		{
			adapter = new MyNodeToTraversableAdapter(this);
		}
		
		return adapter;
	}
}
```
You can then either call the `AsTraversable()` method explicitly:
```
MyNode node;
IEnumerable<MyNode> descendants = node.AsTraversable().Descendants().Select(x => x.Instance);
```
.. or simply use the shortcut:
```
descendants = node.Descendants();
```
If you need access to the derived adapter during traversal, you can make use of the `ITraversalConvertible<TAdapter, TInstance>` interface and create an adapter deriving from `AbstractTraversableAdapter<TAdapter, TInstance>`.

### Adapter for heterogeneous class hierarchies

Assume you have several classes that relate to each other, but not in a recursive way. Then you probably want to implement an adapter that handles a common interface for them.

```
public class EmployeeAdapter : AbstractTraversableAdapter<EmployeeAdapter, IEmployee>
{
	public EmployeeAdapter(IEmployee convertible) : base(convertible)
	{
	}

	protected override IEmployee ParentInstance
	{
		get
		{
			switch(this.Instance)
			{
				case CEO ceo:
					return null;
					
				case Manager manager:
					return manager.CEO;
					
				case TeamLead teamLead:
					return teamLead.Manager;
					
				case Developer developer:
					return developer.TeamLead;
					
				default:
					throw new NotImplementedException();
			}
		}
	}

	protected override IEnumerable<IEmployee> ChildInstances
	{
		get
		{
			switch(this.Instance)
			{
				case CEO ceo:
					return ceo.Managers;
					
				case Manager manager:
					return manager.TeamLeads;
					
				case TeamLead teamLead:
					return teamLead.Developers;
					
				case Developer developer:
					return Enumerable.Empty<IEmployee>();
					
				default:
					throw new NotImplementedException();
			}
		}
	}

	protected override EmployeeAdapter CreateAdapter(IEmployee convertible)
	{
		return new EmployeeAdapter(convertible);
	}
}
```
The fluent API supports callbacks for derivations:
```
IEnumerable<IEmployee> employees = ceo.Traverse()
	.Exclude<Developer>()
	.WithAction<Manager>(manager => manager.MakeDecisions())
	.WithAction<TeamLead>(teamLead => teamLead.DelegateWork())
	.GetNodes();
```
Or you may want only employees of a specific type. 
```
using System.Linq;

IEnumerable<TeamLead> teamLeads = ceo.Descendants().OfType<TeamLead>();
```