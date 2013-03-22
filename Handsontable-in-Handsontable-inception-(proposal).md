As they say, one of the hardest things about programming is naming. Do you have ideas for better directive/attribute names? (same question applies to the [general syntax](https://github.com/warpech/angular-ui-handsontable/wiki/Syntax-example))

```xml
<ui-handsontable datarows="car in cars">
  <datacolumn value="car.name" title="'Car brand'"></datacolumn>
  <datacolumn value="car.year" title="'Build year'"></datacolumn>
  <datacolumn value="car.ownerId" displayvalue="people[car.ownerId].firstName + ' ' +  people[car.ownerId].lastName" title="'Owner'" type="'handsontable'">
    <ui-handsontable datarows="person in people" onchange="car.ownerId = person.id">
      <datacolumn value="person.firstName" title="'First name'"></datacolumn>
      <datacolumn value="person.lastName" title="'Last name'"></datacolumn>
    </ui-handsontable>
  </datacolumn>
</ui-handsontable>
```