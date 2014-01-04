### Table of contents
* [Introduction](concepts#introduction)
* [Data Model](concepts#data-model)
* [Rules](concepts#rules)
  * [Assertions](concepts#assertions)
  * [Event Algebra](concepts#event-algebra)
  * [Actions](concepts#actions)
* [Statechart](concepts#statechart)
  * [Structure](concepts#statechart-structure)
  * [Triggers](concepts#triggers)
  * [Actions](concepts#statechart-actions) 
* [Flowchart](concepts#flowchart) 
  * [Structure](concepts#flowchart-structure)
  * [Actions](concepts#flowchart-actions)
  * [Conditions](concepts#conditions)
* [Parallel](concepts#parallel)
* [Timers](concepts#timers)
* [Scale](concepts#scale)
  * [Compute](concepts#compute)
  * [Partitioning](concepts#partitioning)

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

### Data Model
### Rules
#### Assertions
#### Event Algebra
#### Actions
### Statechart
#### Structure
#### Nested states
### Flowchart
#### Structure
### Parallel
### Timers
### Scale
#### Compute
#### Partitioning
### Benchmark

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
