You have several options to define the order in which the nodes should be traversed. As a node gets visited, its children are added to a candidate selector. There the order of all added nodes is determined. Because of this, the general direction will still be from top to bottom, but the more nodes are added to the candidate selector, the more the order will change.

**1. Define TraversalMode**

You can specify one of the following traversal modes (Enum `TraversalMode`):
1. Depth First
2. Breadth First

Usage:
```
IEnumerable<Node> descendants = node.Descendants(TraversalMode.DepthFirst);
node.Traverse().Use(TraversalMode.BreadthFirst).WithAction(...).Execute();
node.Traverse(node => node.DoSomething(), TraversalMode.DepthFirst);
```
Due to the nature of the [depth first implementation](https://github.com/bertiooo/Bertiooo.Traversal/blob/master/Traversal/Selectors/DepthFirstSelector.cs), by default, the order of the nodes being traversed is reversed. You can change this behaviour by using the method `ReverseOrder()` on the fluent API.

**2. Define an `IComparer<Node>`**

Create a comparer class that implements `IComparer<Node>` to define which node to prefer over the other during traversal.

```
internal class EmployeeSkillsComparer : IComparer<Employee>
{
	public int Compare(Employee x, Employee y)
	{
		return x.SkillFactor.CompareTo(y.SkillFactor);
	}
}

// to use it
var comparer = new EmployeeSkillsComparer();

IEnumerable<Employee> employees = ceo.Descendants(comparer);

// or
ceo.Traverse()
	.Use(comparer)
	.WithAction(employee => employee.RaiseSalary())
	.CancelIf(() => BudgetIsEmpty())
	.Execute();
	
// or
ceo.Traverse(employee => employee.RaiseSalary(), comparer);
```
The methods take a second parameter with which you can define whether the nodes should be sorted in ascending or descending order. Default is in descending order.

It is important to notice that the nodes will _not_ be completely ordered according to the `IComparer<Node>`. The order is influenced by the hierarchy as well as the `IComparer`. To order the nodes by some criteria use the Linq extension `OrderBy()` after invoking `GetNodes()`.

**3. Implement `ICandidateSelector<Node>`**

If you have a custom data structure you want to use to sort the incoming nodes, you can implement the `ICandidateSelector<Node>` interface and use it there.

```
using Bertiooo.Traversal.Selectors;
using System.Collections.Generic;
using System.Linq;

internal class NodesOrderedByCustomDataStructureSelector : ICandidateSelector<Node>
{
	private readonly CustomDataStructure<Node> sortedNodes;

	public NodesOrderedByCustomDataStructureSelector() 
	{
		sortedNodes = new CustomDataStructure<Node>();
	}
	
	public NodesOrderedByCustomDataStructureSelector(IEnumerable<Node> nodes) 
	{
		sortedNodes = new CustomDataStructure<Node>(nodes);
	}

	public bool HasItems => sortedNodes.Count > 0;

	public void Add(Node item)
	{
		sortedNodes.Add(item);
	}

	public Node Next()
	{
		var node = sortedNodes.First();
		sortedNodes.Remove(node);

		return node;
	}

	public void Reset()
	{
		sortedNodes.Clear();
	}

	public object Clone()
	{
		return new NodesOrderedByCustomDataStructureSelector(sortedNodes);
	}
}
```
To use this candidate selector:
```
var selector = new NodesOrderedByCustomDataStructureSelector();

IEnumerable<Node> descendants = node.Descendants(selector);
node.Traverse().Use(selector).WithAction(...).Execute();
node.Traverse(node => node.DoSomething(), selector);
```
When an adapter is involved (see [How to adapt to ITraversable](https://github.com/bertiooo/Bertiooo.Traversal/wiki/How-to-adapt-to-ITraversable)), then the selector is wrapped in an `AdapterSelector` which uses a dictionary to map the adapters with the instances (see [AdapterSelector.cs](https://github.com/bertiooo/Bertiooo.Traversal/blob/master/Traversal/Selectors/AdapterSelector.cs)). This can have negative impact on your performance, depending on the scale of your hierarchy and the required performance of your application. 
To resolve this, either use the first or second method, or implement a candidate selector for the adapter (not for the node itself) and hand it over as parameter while explicitly calling `AsTraversable()` to work with the adapter instead of the node.