# Ruleset
```javascript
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
# Inference

