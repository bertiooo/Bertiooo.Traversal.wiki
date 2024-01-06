Sometimes you will find it difficult to implement this interface, either because the property names of your class do not fit
or because the collection type of the children property differs from `IEnumerable<T>`. In this case, you can choose between two options:

**1. Use the `AsTraversable()` extension method to define how parent and children of the node should be retrieved.**

This will wrap a `DefaultTraversableAdapter` around your node. In order to retrieve the nodes later on, you must use the Instance property of the adapter.
```
// this requires a separate namespace 
using Bertiooo.Traversal.NonConvertible;

MyNode node;
IEnumerable<MyNode> descendants = node.AsTraversable(n => n.CustomParent, n => n.CustomChildren).Descendants().Select(x => x.Instance);

// or simply use the shortcut:
descendants = node.Descendants(n => n.CustomChildren);
```

The "non-convertible" extensions are extensions on any class and will be suggested by the code editor on any class.
This can be sort of annoying. Consider using the second method instead.

**2. Implement the `ITraversalConvertible<TAdapter, TInstance>` interface by defining an `AsTraversable()` method in your node class.**

```
public class MyNode : ITraversalConvertible<DefaultTraversableAdapter<MyNode>, MyNode>
{
        private readonly Lazy<DefaultTraversableAdapter<MyNode>> lazyAdapter;
		
	public MyNode() 
	{
		lazyAdapter = new Lazy<DefaultTraversableAdapter<MyNode>>(
			() => new DefaultTraversableAdapter<MyNode>(this, x => x.CustomParent, x => x.CustomChildren));
	}

	public MyNode? CustomParent { get; set; }

	public IList<MyNode> CustomChildren { get; set; } = new List<MyNode>();

	public DefaultTraversableAdapter<MyNode> AsTraversable()
	{
		return lazyAdapter.Value;
	}
}
```
You can also define your own adapter by deriving from `AbstractTraversableAdapter`:
```
public class MyNodeToTraversableAdapter : AbstractTraversableAdapter<MyNodeToTraversableAdapter, MyNode>
{
	public MyNodeToTraversableAdapter(MyNode node) : base(node)
	{
	}

	protected override MyNode? ParentInstance => this.Instance.CustomParent;

	protected override IEnumerable<MyNode> ChildInstances => this.Instance.CustomChildren;

	protected override MyNodeToTraversableAdapter CreateAdapter(MyNode convertible)
	{
		return new MyNodeToTraversableAdapter(convertible);
	}
}
```
and return it in the `AsTraversable()` method:
```
public class MyNode : ITraversalConvertible<MyNodeToTraversableAdapter, MyNode>
{	
	private readonly Lazy<MyNodeToTraversableAdapter> lazyAdapter;
		
	public MyNode() 
	{
		lazyAdapter = new Lazy<MyNodeToTraversableAdapter>(
			() => new MyNodeToTraversableAdapter(this));
	}

	// ...

	public MyNodeToTraversableAdapter AsTraversable()
	{
		return lazyAdapter.Value;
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