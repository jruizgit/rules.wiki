Durable Rules provides real-time, consistent and scalable coordination of events. A forward chaining algorithm (A.K.A. Rete) is used to evaluate massive streams of data. A simple, yet powerful meta-liguistic abstraction allows defining simple and complex rulesets. For example:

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

Durable Rules relies on state of the art technologies:
* Node.js is used as the host. This allows leveraging the vast amount of available libraries.
* Inference state is cached using redis, which lets scaling out without giving up performance.
* A web client based on d3.js provides powerful data visualization and test tools.

#### Resources  

* [Setup] (http://www.github.com/jruizgit/rules/wiki/setup)
* [Approve Tutorial] (http://www.github.com/jruizgit/rules/wiki/approve-tutorial)
* [Order Tutorial] (http://www.github.com/jruizgit/rules/wiki/order-tutorial)
* [Concepts] (http://www.github.com/jruizgit/rules/wiki/concepts)
