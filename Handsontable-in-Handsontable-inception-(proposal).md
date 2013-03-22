```xml
<ui-handsontable datarows="car in cars">
  <datacolumn value="car.name" title="'Car brand'"></datacolumn>
  <datacolumn value="car.year" title="'Build year'"></datacolumn>
  <datacolumn type="'handsontable'" value="car.ownerId" title="'Owner'" 
            displayvalue="people[car.ownerId].firstName + ' ' +  people[car.ownerId].lastName">
    <ui-handsontable datarows="person in people" onchange="car.ownerId = person.id">
      <datacolumn value="person.firstName" title="'First name'"></datacolumn>
      <datacolumn value="person.lastName" title="'Last name'"></datacolumn>
    </ui-handsontable>
  </datacolumn>
</ui-handsontable>
```

Notes:

1. As they say, one of the hardest things about programming is naming. Do you have ideas for better directive/attribute names? (same question applies to the [general syntax](https://github.com/warpech/angular-ui-handsontable/wiki/Syntax-example))

2. Proposed usage of `displayvalue` looks very powerful to me, but unfortunately requires eval which is doomed to be slow. Any better ideas?

3. `type="'handsontable'"` implies that there will be `<ui-handsontable></ui-handsontable>` inside, so as a syntax sugar maybe I can make this tag optional? The above syntax could be expressed as: 
```xml
<datacolumn type="'handsontable'" value="car.ownerId" title="'Owner'" 
          displayvalue="people[car.ownerId].firstName + ' ' +  people[car.ownerId].lastName"
          datarows="person in people" onchange="car.ownerId = person.id">
  <datacolumn value="person.firstName" title="'First name'"></datacolumn>
  <datacolumn value="person.lastName" title="'Last name'"></datacolumn>
</datacolumn>
```
But maybe I am asking for trouble here? Because this implies that the inner-Handsontable would inherit all attributes of the parent `datacolumn` as its settings. I would prefer to avoid potential name collisions.