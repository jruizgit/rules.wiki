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
* The green nodes are called alpha nodes. They have one input and multiple output nodes. They represent filters or conditions.
* The blue nodes are the beta nodes. They have multiple inputs and one output. They are in charge of joining the alpha or other beta nodes.
* The orange nodes represent the actions. They have multiple inputs and no outputs.  

![Rete tree](https://raw.github.com/jruizgit/rules/master/rete.jpg)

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

