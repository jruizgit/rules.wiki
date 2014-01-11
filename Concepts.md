### Table of contents
------
* [Introduction](concepts#introduction)
* [Abstraction](concepts#abstraction)
  * [Rules](concepts#rules)
  * [Statechart](concepts#statechart)
  * [Flowchart](concepts#flowchart) 
  * [Expressions](concepts#expression)
  * [Event Algebra](concepts#event-algebra)
  * [Actions](concepts#actions)
  * [Parallel](concepts#parallel)
* [Event Sources](concepts#event-sources)
  * [Messages](concepts#messages)
  * [Timers](concepts#timers)
* [Advanced Topics](concepts#advanced-topics)
  * [Inference](concepts#inference)
  * [Consistency](concepts#consistency)
  * [Scale](concepts#scale)
  * [Benchmark](concepts#benchmark)  

### Introduction
------
Durable rules is designed for coordinating real time event streams with long running program state. This is a very useful pattern to model applications that coordinate interactions with external services or require human intervention.

[Rules](concepts#rules) are the basic building blocks of the system. Rules define actions for event patterns. Event patterns can be defined with a rich expression abstraction. An [inference](concepts#inference) algorithm enables ultra fast event pattern evaluation. More complex coordinations such as [Statechart](concepts#statechart) and [Flowchart](concepts#flowchart) are just different ways of organizing a rule set.

Durable rules is based on the JSON type system through and through: a REST interface is exposed for posting event messages as JSON objects, program state is stored in Redis as a JSON object and rulesets are defined as a JSON objects. The result is a simple, intuitive and consistent meta-linguistic abstraction as well as optimal system performance because resources are not wasted in type system mappings. 

Node.js is the program hosting environment and Redis is used to store the user as well as inference state. The single thread execution model of both systems allows optimal resource utilization. [Scale out](concepts#scale) is achieved by simply adding Node processes and Redis servers.

Durable Rules provides a management web interface based on svg and driven by d3.js. The user interface provides visualization of program structure as well as state overlays. This enables the analysis of code execution sequences, provides an intuitive set of actions for testing and repairing program instances.  

[top](Concepts#table-of-contents)  

### Abstraction
-----
[top](Concepts#table-of-contents)  

#### Rules
* A ruleset has a name.  
* A ruleset contains a set of named rules.  
* Each rule consists of  
  * Antecedent (when): which is an expression.  
  * Consequent (run): which is typically a function, but can also be a set of child rulesets.  

```javascript
var d = require('durable');
d.run({
    aruleset: {
        rule1: {
            when: { $and: [
                { subject: 'approve' },
                { $gt: { amount: 1000 }}
            ]},
            run: function(s) { }
        },
        rule2: {
            when: { $and: [
                { subject: 'approve' },
                { $lte: { amount: 1000 }}
            ]},
            run: function(s) { }
        }
    }
});
```
[top](Concepts#table-of-contents)  

#### Statechart
A statechart has a name postfixed by `$state`.  
A statechart contains a set of named states.  
Each state contains a set of named transitions.  
A state can also contain a child statechart, which name is postfixed by `$state`.  
Each transition consists of:  
Trigger: which is an expression.  
Action: which is typically a function, but can also be a set of child rulesets.  
Destination: which the state to transition to.  
[top](Concepts#table-of-contents)  

```javascript
var d = require('durable');
d.run({
    achart$state: {
        input: {
            deny: {
                when: { $gt: { amount: 1000 }},
                run: function(s) { },
                to: 'denied'
            },
            request: {
                when: { $lte: { amount: 1000 }},
                run: function(s) { },
                to: 'pending'
            }
        },
        pending: {
            approve: {
                when: { subject: 'approved' },
                run: function(s) { },
                to: 'approved'
            },
            deny: {
                when: { subject: 'denied' },
                run: function(s) { },
                to: 'denied'
            }
        },
        denied: {
        },
        approved: {
        }
    }
});
```
#### Flowchart
A flowchart has a name postfixed by `$flow`.  
A flowchart contains a set of named stages.  
Each stage consists of:  
Action: which is typically a function, but can also be a set of child rulesets.  
A set of conditions arranged as a set of:  
Condition Name: is the stage to go to if the condition is met.  
Condition: which is an expression.  
[top](Concepts#table-of-contents)  

```javascript
var d = require('durable');
d.run({
    achart$flow: {
        input: {
            to: {
                request: { $and: [
                    { subject: 'approve' },
                    { $lte: { amount: 1000 }}
                ]},
                deny: { $and: [
                    { subject: 'approve' },
                    { $gt: { amount: 1000 }}
                ]}
            }
        },
        request: {
            run: requestApproval,
            to: {
                approve: { $s: { status: 'approved'} },
                deny: { subject: 'denied'},
                request: {
                    $any: {
                        a: { subject: 'approved' },
                        b: { subject: 'ok'}
                    }
                }
            }
        },
        approve: {
            run: approved
        },
        deny: {
            run: denied
        }
    },
});
```
#### Expressions  
$and: []  
$or: []  
$gt: { name: number }  
$lt: { name: number }  
$eq: { name: number }  
$neq: { name: number }  
$lte:  { name: number }  
$gte: { name: number }    
$ex: { name: 1 }  
$nex  
[top](Concepts#table-of-contents)  

#### Event Algebra  

$all  
$any  
[top](Concepts#table-of-contents)  

#### Actions
[top](Concepts#table-of-contents)  

#### Parallel
[top](Concepts#table-of-contents)  

### Event Sources
------
[top](Concepts#table-of-contents)  

#### Messages
[top](Concepts#table-of-contents)  

#### Timers
[top](Concepts#table-of-contents)  

### Advanced Topics
-------
[top](Concepts#table-of-contents)  

#### Inference  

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

#### Consistency
[top](Concepts#table-of-contents)  

#### Scale
[top](Concepts#table-of-contents)  

#### Benchmark
[top](Concepts#table-of-contents)  

