## IS561 Homework Assignment 2 Mihir Joshi

<div style="text-align: justify">
*	There is a class entity called “Employer” in this proposal. The fact that this proposal is only for Harvard, intuitively means that this Employer class entity will only have Harvard in its entry. Even though it is intuitive, I looked at the description for this class entity in this proposal and it conforms with my interpretation.
*	The Employee class entity only consists of a Title and Position Duration. Although it is intuitive that the term “Title” essentially means “Employee Position” in this scenario, I recommend the team to be consistent with the term “Employee Position”. Another ambiguity in the Employee class entity is that it does not specify which department the employee belongs to. The department is not fathomable from any of the attributes specified in the Employee class entity. As a result, it is not feasible to accommodate a Concurrent Employee in the Employee class entity. The solution to that would be including a “department” text attribute in the Employee class entity that can take multiple values to accommodate the Concurrent Employees.
*	Employee or Employee Position class entity does not contain any information about over-time eligible or exempt positions. The Employee entity may have two extra Boolean attributes named isEligibleForOverTime and isExempted that may take only True or False values.
*	Looking at the Regular Employee category, it is mentioned that some regular employees maybe classified as term employees even though that is not another employee category altogether. The solution is not elegant, but in an entity relationship space, we can simply add a Boolean attribute of the Employee entity class called isTermEmployee to serve the purpose.

***

*	Assumptions that can be integrated while actually creating the database by adding the right constraints in the right places: 
	*	Regular Employees:
		*	Work at least 17.5 hours a week
		*	Work at least 90 days
		*	Earn at least $15,000/year
		*	Receive all benefits
	*	Less Than Half-Time (LHT) Employees:
		*	Work less than 17.5 hours a week
	*	Temporary Employees:
		*	Work for less than 90 days
		*	May work up to 6 months if temporarily replacing a regular employee on leave
	*	Extended Part-Time Employees (EPEs)
		*	Employed for at least 9 of the last 12 months
		*	Worked for at least 360 hours in a Harvard FY as a Temporary or LHT employee

***

*	Multiple employee positions cannot have the same salary (“Determined By” is 1-to-1)
*	“Equal or Greater Amount” relationship is not an ideal name for a relationship since relationships are usually named using action words and the definition of the “Equal or Greater Amount” relationship is extremely unclear. I recommend eliminating this since is does not contribute to understanding employee type in any way.
*	The Cardinality of the relationship “Hires” cannot be many-to-many since there essentially exists only one employer i.e. Harvard. The cardinality must be one-to-many.
*	The dynamics of the Employee Position, Employee, and Employer Entity Classes around the Salary Entity Class are extremely unclear with multiple relationships like “Holds”, “Earns” and “Pays”. There are no overlapping key constraints anywhere. I recommend restructuring the dynamics by combining some of these relationships and simplifying the graph.
*	The “Employs” Relationship with the Domain as Department and Codomain as Employer is not comprehensible. I would recommend eliminating this relationship as it does not play a role in determining the type of employee in any manner.
*	The “Seeks” relationship should have a many-to-many cardinality as the 1-to-many cardinality does not make sense, since multiple departments could be seeking employees at the same time. The “Seeks” Relationship with the Domain as Department and Codomain Employee is not justified. It is difficult to comprehend any kind of relevance this relationship would have in understanding the employee type of Harvard Employees.
	It looks like the Entity Classes “Department” and “Employer are being used interchangeably wherever a relationship seeks a Domain or Codomain of that nature and there is no clear distinguishing factor between the two. I believe that the Employer class entity is not justified since Harvard is the only employer. All the occurrences of Employer must be replaced with Department.
*	The “Issued By” relationship must have a many-to-many cardinality instead of a 1-to-1 cardinality as multiple salaries can be issued by multiple departments and it is not the case that one department essentially issues only one salary as the salary depends on the employee position and not the department
</div>