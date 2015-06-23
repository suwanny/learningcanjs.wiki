

### Batch Updating

```javascript
me = new can.Map({
	first: "Justin", last: "Meyer"
})
me.bind("first", function(ev){
	ev.batchNum //-> 5
}).bind("last",function(ev){
	ev.batchNum //-> 6
})
me.attr("first","Brian")
  .attr("last","Moschel")
```

```javascript
me = new can.Map({ … })
me.bind("first", function(ev){
	ev.batchNum //-> 5
}).bind("last", function(ev){
	ev.batchNum //-> 5
})

can.batch.start()
me.attr("first","Brian")
  .attr("last","Moschel")
can.batch.stop()
```

```javascript
me = new can.Map({
	first: "Justin", last: "Meyer"
})
me.bind("first", function(ev){
	ev.batchNum //-> 5
}).bind("last",function(ev){
	ev.batchNum //-> 5
})
me.attr({first:"Brian",last:"Moschel"})
```