### Ruleset
```javascript
var d = require('durable');
d.run({
    approve: {
        r1: {
            when: { $gt: { amount: 1000 } },
            run: function(s) { console.log('denied'); }
        },
        r2: {
            when: { $lte: { amount: 1000 } },
            run: function(s) { console.log('approved'); }
        }
    }
});   
```
### Timers
```javascript
var d = require('durable');
d.run({
    approve: {
        r1: {
            when: { $gt: { amount: 1000 } },
            run: function(s) { console.log('denied'); }
        },
        r2: {
            when: { $lte: { amount: 1000 } },
            run: function(s) { s.startTimer('timeout', 300); }
        },
        r3: {
            when: { $t: 'timeout' },
            run: function(s) { console.log('timed out'); }
        },
    }
});   
```
### Actions
### Inference

```javascript
var d = require('durable');
d.run({
    approve: {
        r1: {
            whenAll: {
                $s: { $nex: { state: 1 } }, 
                $m: { $gt: { amount: 1000 } }
            }
            run: deny
        },
        r2: {
            whenAll: {
                $s: { $nex: { state: 1 } }, 
                $m: { $lte: { amount: 1000 } }
            }
            run: requestApproval
        },
        r3: {
            whenAll: {
                $s: { state: 'pending' },
                $m: { subject: 'approved' } 
            },
            run: approve
        },
        r4: {
            whenAll: {
                $s: { state: 'pending' },
                m$any: {
                    m: { subject: 'denied' },
                    t: { $t: 'timeout' }
                } 
            },
            run: deny
        }
    }
});
```
### Statechart
```javascript
var d = require('durable');
d.run({
        approve$state: {
        input: {
            deny: {
                when: { $gt: { amount: 1000 } },
                run: deny,
                to: 'denied'
            },
            request: {
                when: { $lte: { amount: 1000 } },
                run: requestApproval,
                to: 'pending'
            }
        },
        pending: {
            request: {
                whenAll: {
                    $s: { $lt: { i: 3 } },
                    $m: { $t: 'timeout' }
                },
                run: requestApproval,
                to: 'pending'
            },
            approve: {
                when: { subject: 'approve' },
                run: approve,
                to: 'approved'
            },
            deny: {
                whenAny: {
                    $m: { subject: 'deny' },
                    s$all: {
                        $s: { $gte: { i: 3 } },
                        $m: { $t: 'timeout' }
                    }
                },
                run: deny,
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