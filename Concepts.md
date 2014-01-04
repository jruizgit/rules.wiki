### Table of contents
* [Introduction](concepts#introduction)
* [Data Model](concepts#data-model)
* [Rules](concepts#rules)
  * [Assertions](concepts#assertions)
  * [Event Algebra](concepts#event-algebra)
* [Statechart](concepts#statechart)
* [Flowchart](concepts#flowchart) 
* [Parallel](concepts#parallel)
* [Timers](concepts#timers)
* [Scale](concepts#scale)

### Introduction
1. Rules are the basic building blocks of the system. 
2. A rule is defined as a set of assertions followed by an action. 
3. Assertions can be made on events (messages) and user state. 
4. Actions are executed when a rule is satisfied. 
5. Actions are guaranteed to be executed at least once. 
6. Rules, events and user state are expressed in the JSON type system.
7. Forward chaining (a modification of the RETE algorithm) is used to enable rule inference. 
8. To scale the system out, redis is used as a memory cache to keep the join state.
9. More complex constructs such as state machines and flow charts are transformed into rulesets.

# Topics
Data Model
Events and user state
Assert events and user state
$and, $or 
$gt, $lt, $eq, $lte, $gte
$ex, $nex
Algebra
$all, $any
Ruleset
Assertions
Actions
Inference
Statechart
Triggers
Actions
Flowchart
Actions
Conditions
Paralel
Timers
