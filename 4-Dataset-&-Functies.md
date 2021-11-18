# Barchart

## sortFromHighToLow()

Sorteert liedjes van hoog naar laag aantal plays.

```javascript
function sortFromHighToLow(data) {
  data = data.sort(function(a, b) { return b.playCount - a.playCount });
  return data;
}
```

## sortFromLowToHigh()

Sorteert liedjes van laag naar hoog aantal plays.

```javascript
function sortFromLowToHigh(data) {
  data = data.sort(function(a, b) { return a.playCount - b.playCount });
  return data;
}
```

## filterTop()

Veranderd het aantal rijen van de gegeven array.

```javascript
function filterTop(data, amount) {
  data = data.slice(0, amount); 
  return data;
}
```

