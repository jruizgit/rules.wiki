## Ruleset
```javascript
var d = require('durable');
d.run({
    approval: {
        r1: {
            when: { $gt: { amount: 1000 }},
            run: function(s) { console.log('denied'); }
        },
        r2: {
            when: { $lte: { amount: 1000 }},
            run: function(s) { console.log('approved'); }
        }
    }
});   
```
## Timers
```javascript
var d = require('durable');
d.run({
    approval: {
        r1: {
            when: { $gt: { amount: 1000 }},
            run: function(s) { console.log('denied'); }
        },
        r2: {
            when: { $lte: { amount: 1000 }},
            run: function(s) { s.startTimer('timeout', 300); }
        },
        r3: {
            when: { subject: 'approved' },
            run: function(s) { console.log('approved'); }
        },
        r4: {
            when: { $t: 'timeout' },
            run: function(s) { console.log('denied'); }
        },
    }
});   
```
## Inference

```javascript
var d = require('durable');
d.run({
    approval: {
        r1: {
            whenAll: {
                $s: { $nex = { state: 1 }}, 
                $m: { $gt: { amount: 1000 }}
            }
            run: function(s) { 
                s.state = 'denied';
                console.log('denied'); 
            }
        },
        r2: {
            whenAll: {
                $s: { $nex = { state: 1 }}, 
                $m: { $lte: { amount: 1000 }}
            }
            run: function(s) { 
                s.state = 'pending'; 
            }
        },
        r3: {
            whenAll: {
                $s: { state = 'pending' },
                $m: { subject: 'approved' } 
            },
            run: function(s) { 
                s.state = 'approved';
                console.log('approved'); 
            }
        },
        r4: {
            whenAll: {
                $s: { state = 'pending' },
                $m: { subject: 'denied' } 
            },
            run: function(s) { 
                s.state = 'denied';
                console.log('denied'); 
            }
        }
    }
});
```