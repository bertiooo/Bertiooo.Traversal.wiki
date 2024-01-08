There are other ways to traverse a hierarchy than in depth-first or breadth-first order. To accomplish this, you must provide a custom candidate selector to the traverse extension methods. 

As an example, we want to traverse an employee hierarchy where employees with higher skills will be preferred in the order of traversal. The general direction of traversal will still be from top to bottom, but the more children get added to the candidate selector, the more the order of visited nodes will change.

Here is what the candidate selector could look like:

```
using Bertiooo.Traversal.Selectors;
using System.Collections.Generic;
using System.Linq;

internal class HighSkillsPreferredSelector : ICandidateSelector<Employee>
{
	private readonly SortedSet<Employee> sortedEmployees;

	public HighSkillsPreferredSelector()
	{
		var comparer = new EmployeeSkillsComparer();
		sortedEmployees = new SortedSet<Employee>(comparer);
	}

	public bool HasItems => sortedEmployees.Count > 0;

	public void Add(Employee item)
	{
		sortedEmployees.Add(item);
	}

	public Employee Next()
	{
		var employee = sortedEmployees.First();
		sortedEmployees.Remove(employee);

		return employee;
	}

	public void Reset()
	{
		sortedEmployees.Clear();
	}
}

internal class EmployeeSkillsComparer : IComparer<Employee>
{
	public int Compare(Employee x, Employee y)
	{
		// we want higher skills to be ordered first
		return x.SkillFactor.CompareTo(y.SkillFactor) * -1;
	}
}
```
To use this candidate selector:
```
var selector = new HighSkillsPreferredSelector();

IEnumerable<Employee> employees = ceo.Descendants(selector);

// or
employees = ceo.Traverse()
	.Use(selector)
	.WithAction(employee => employee.RaiseSalary())
	.CancelIf(() => BudgetIsEmpty())
	.GetNodes();
	
// or
ceo.Traverse(employee => employee.RaiseSalary(), selector);
```