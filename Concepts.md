### Table of contents
* [Introduction](concepts#introduction)
* [Data Model](concepts#data-model)
* [Rules](concepts#rules)
  * [Assertions](concepts#assertions)
  * [Event Algebra](concepts#event-algebra)
  * [Actions](concepts#actions)
  * [Forward Chaining](concepts#forward-chaining)
* [Statechart](concepts#statechart)
* [Nested Statechart](concepts#nested-statechart)
* [Flowchart](concepts#flowchart) 
* [Parallel](concepts#parallel)
* [Timers](concepts#timers)
* [Scale](concepts#scale)
  * [Compute](concepts#compute)
  * [Partitioning](concepts#partitioning)
* [Benchmark](concepts#benchmark)  

### Introduction
Durable rules is designed for coordinating real time events with long lasting program state. This is a very useful pattern to model applications that coordinate interactions with external services or require human intervention.

[Rules](concepts#rules) are the basic building blocks of the system. A rule is composed by an antecedent, which is a set of conditions on events and an action as the consequent. [Forward chaining](concepts#forward-chaining) is used to enable inference, which logically can be described as the repeated application of modus ponens on a set of rules. [Statechart](concepts#statechart) and [Flowchart](concepts#flowchart) are two different ways of organizing a rule set.

Durable rules is based on the json type system through and through: it exposes a REST interface for posting event messages as json objects, it stores the program state in Redis as json objects and rule sets are defined as a json objects. The result is a simple, intuitive and consistent meta-linguistic abstraction as well as optimal system performance because resources are not wasted in type system mappings. 

Node.js is the program hosting environment and Redis is used to store the user as well as inference state. The single thread execution model of both systems allows optimal resource utilization. [Scale out](concepts#scale) is achieved by simply adding Node processes and Redis servers.

Durable Rules provides a management web interface based on svg and driven by d3.js. The user interface provides visualization of program structure as well as state overlays. This enables the analysis of code execution sequences, provides an intuitive set of actions for testing and repairing program instances.  

[top](Concepts#table-of-contents)  

### Data Model
[top](Concepts#table-of-contents)  

### Rules
[top](Concepts#table-of-contents)  

#### Assertions  

$and, $or 
$gt, $lt, $eq, $lte, $gte  
$ex, $nex  
[top](Concepts#table-of-contents)  

#### Event Algebra  

$all, $any
[top](Concepts#table-of-contents)  

#### Actions
[top](Concepts#table-of-contents)  

#### Forward Chaining  

Consider the following ruleset:
```javascript
var d = require('durable');
d.run({
    approve: {
        r1: {
            when: { $lt: { amount: 1000 } },
            run: function(s) { s.status = 'pending' }
        },
        r2: {
            whenAll: {
                $m: { subject: 'approved' },
                $s: { status: 'pending' } 
            },
            run: function(s) { console.log('approved'); }
        }
    }
});
```
Below is the tree constructed by Durable Rules when running the ruleset above. 
* The solid circles are called alpha nodes. Alpha nodes have one parent and multiple child nodes. They represent filters or conditions.
* The dashed circle is called beta node. All beta nodes have multiple parents and one child node. They represent joins of conditions.
* The squares are called action nodes. They are the tree leafs and can have multiple parents.

![Rete tree](https://raw.github.com/jruizgit/rules/master/rete.jpg)  

1. Let's start by posting the following message:
```javascript
http://www.durablejs.org/examples/simple/1
{
    id: 1,
    amount: 500
}
```
 1. The request comes through the Node.js post handler and the message is run through the ruleset's Rete tree. 
 2. The message is first pushed to the alpha node `type = '$m'`, which pushes the message to the next alpha node.
 3. The message meets the condition `$m.amount < 1000`, so it is pushed to the action node. 
 4. Now an action is added to the action queue of the ruleset. 
 5. The message is stored in the ruleset message hashset. The response is sent to back to the user at this point.
2. The action is picked up by the background dispatch loop:  
 1. The action is dequeued and executed. During the action execution the state will be changed `s.status = 'pending'`.
 2. The new state is pushed to the alpha node `type = $s`, which pushes the state the the next alpha node.  
 3. The state meets the condition `s.status = 'pending'`, so it is pushed to the beta node.
 4. The 'all' join in the beta node is not complete yet. The left side is remembered.
 5. The message that triggered the action is removed from the ruleset message hashset.
 6. The new state is stored in the ruleset state hashset.
3. Now let's post the message:
```javascript
http://www.durablejs.org/examples/simple/1
{
    id: 2,
    subject: 'approved'
}
```
 1. The request comes through the Node.js post handler and the message is run through the ruleset's Rete tree.
 2. The message is pushed to the alpha node `type = '$m'`, which pushes the message to the next alpha node.
 3. The message meets the condition `$m.subject = 'approved'` and is pushed to the beta node.
 4. The 'all' join is now satisfied so the message is pushed to the action node.
 5. Now an action is added to the action queue of the ruleset. 
 6. The message is stored in the ruleset message hashset. The response is sent to back to the user at this point.
4. The action is picked up by the background dispatch loop.
 1. The all join state is deleted.
 2. The action is dequeued and dispatched. 
 3. The message that triggered the action is removed from the ruleset hashset. 

[top](Concepts#table-of-contents)  

### Statechart
[top](Concepts#table-of-contents)  

### Nested Statechart
[top](Concepts#table-of-contents)  

### Flowchart
[top](Concepts#table-of-contents)  

### Parallel
[top](Concepts#table-of-contents)  

### Timers
[top](Concepts#table-of-contents)  

### Scale
#### Compute
[top](Concepts#table-of-contents)  

#### Partitioning
[top](Concepts#table-of-contents)  

### Benchmark
[top](Concepts#table-of-contents)  

