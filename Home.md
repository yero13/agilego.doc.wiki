_Planning is endless process. Nevertheless planning efforts should be reasonable._

# What is Agilego?

Agilego is add-on to Jira that provides the following functionality
* Resource allocation sheet for certain sprint
* Validates sprint plan consistency
* Illustrates sprint activities schedule on Gantt chart
* Tracks progress against baseline

# Why is it needed?

Currently Scrum is very popular methodology for software development even for complex cross-functional and big scale projects. Lot of IT companies and their customers prefers Scrum as due to frequent and quick delivery of functionality, so it allows to ensure the product corresponds to expectations, react on changes promptly, etc. However Scrum has some cons, e.g. its recommendations are 
* delivering incremental **independent** snippets of the product
* **full time** team member allocation on the project
* team is **cross-functional** and everyone has sufficient knowledge about QA, UX, integrations and all used technologies

There are discrepancies with all above listed theory and reality - dependencies between tasks, lack of resources with required expertise, etc. In result story points based capacity planning and burn-down charts are not effective as expected. How to fix this nonconformity? Some of possible options: 
* dedicate more time to daily meetings or build enhanced reporting system in order to detect and fix issues with capacity, expertise bottlenecks or disregarded dependencies 
* try to grow cross-functional developers with BA/QA/SME/etc expertise.
Both try to change reality to conform Scrum principles.       

Another possible option - combine Scrum and Waterfall practices. Such approach allows to ensure frequent deliveries and gives additional transparency from waterfall tools like resource sheet, Gantt chart, critical path, etc. 

# How does Agilego work?

![](https://raw.githubusercontent.com/yero13/agilego.doc/master/flow.jpg)
Agilego exports sprint, backlog, components and project employees data, transforms them and saves to MongoDB. Once data is exported you can configure team and allocate resources to sprint backlog tasks.



## Team management

![](https://raw.githubusercontent.com/yero13/agilego.doc/master/team.jpg)

You need to create a group and associate it with one or more components. Association with components means the group members have corresponding expertise. After that please assign employees to group and define number of hours per sprint that employee can dedicate to group planned tasks. Please note according to agile practices it is not recommended to plan tasks on 8 hours per day basis - it is better to keep some contingency for unplanned activities. The group's capacity is calculated as sum of individuals capacity.

## Resources allocation
![](https://raw.githubusercontent.com/yero13/agilego.doc/master/allocsheet.jpg)

Agilego provides functionality similar to MS Project Resource Usage View. You can allocate resource to task dropping task from backlog into corresponding cell in the grid timeline/resource.

![](https://raw.githubusercontent.com/yero13/agilego.doc/master/resalloc.jpg) 

If resource allocation violates some validation rules, e.g.
* employee or group sprint capacity exceed
* schedule conflict with dependencies
* due date passed
* group has no required expertise 
* task allocated hours exceeded original estimate

corresponding message will be shown. Validation checks can be configured and/or extended please refer to [na3x](https://github.com/yero13/na3x/wiki).

## Gantt chart

![](https://raw.githubusercontent.com/yero13/agilego.doc/master/gantt.jpg)

Agilego builds Gantt chart based on block/blocked by dependency links from Jira. Task duration is calculated on resource allocations data or estimate/due data data from Jira. Also chart shows external dependencies - blockers and blocked tasks out of sprint scope.

## Plan vs Actual

![](https://raw.githubusercontent.com/yero13/agilego.doc/master/diff.jpg)

Agilego builds plan vs actual report that shows
* scope changes
* baseline variance: planned start/end date vs actual status, assignee, hours 

# Future plans

* UI improvments
* Intelligent plan vs actual analysis, scheduling recommendations
* Automate deployment, improve testing and performance
* Ability to work with several sprints simultaneously  