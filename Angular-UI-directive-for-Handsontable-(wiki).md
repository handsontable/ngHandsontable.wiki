## Syntax example

```html
<ui-handsontable minSpareRows="1" stretchH="'last'" manualColumnMove="true" manualColumnResize="true" columnSorting="true" selectedIndex="MySelectedIndex" rowheaders="true" HeIgHT="myHeight" datarows="item in items">
  <datacolumn width="50" value="item.id" title="'ID'"></datacolumn>
  <datacolumn width="100" type="grayedOut" value="item.name.first" title="'First Name'" readOnly></datacolumn>
  <datacolumn width="100" type="grayedOut" value="item.name.last" title="'Last Name'" readOnly></datacolumn>
  <datacolumn width="120" value="item.address" title="'Address'"></datacolumn>
  <datacolumn width="120" value="item.Product.Description" title="'Favorite food'" type="'autocomplete'">
    <optionlist datarows="option in item.Product.Options" clickrow="item.Product.Description = option.Description">
      <img ng-src="{{option.Image}}" style="width: 16px; height: 16px; border-width: 0"> {{option.Description}}
    </optionlist>
  </datacolumn>
  <datacolumn type="'numeric'" width="50" value="item.price" format="'$ 0,0.00'" title="'Price'"></datacolumn>
  <datacolumn width="65" type="'checkbox'" value="item.isActive" title="'Is active'" checkedTemplate="'Yes'"
              uncheckedTemplate="'No'"></datacolumn>
</ui-handsontable>
```