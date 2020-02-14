# FICO® Xpress Insight vdlx-datagrid reference

## Tags

- [vdlx-datagrid](#vdlx-datagrid)
- [vdlx-datagrid-column](#vdlx-datagrid-column)
- [vdlx-datagrid-index-filter](#vdlx-datagrid-index-filter)
- [vdlx-datagrid-validate](#vdlx-datagrid-validate)

## vdlx-datagrid


### Example

```html
<vdlx-datagrid>
    <vdlx-datagrid-column entity="MY_ARRAY_1"></vdlx-datagrid-column>
    <vdlx-datagrid-column entity="MY_ARRAY_2"></vdlx-datagrid-column>
</vdlx-datagrid>
```




### Attributes

| attribute | description | |
| --------- | ----------- | --- |
| add&#8209;remove&#8209;row | Setting this will show the add-remove row buttons at the bottom of the grid. Set to "true" to prompt for index selection on row add. Set to __addrow-autoinc__ will switch the behaviour to allow new index values to be created, incrementing from the highest value in the set(s).  |   |
| always&#8209;show&#8209;selection | Whether to display selection on inactive grids. Set to __true__ to keep selection on a grid when it becomes inactive. Defaults to __false__.  |   |
| class | Space-separated list of the classes of the element.  |   |
| column&#8209;filter | Set this to __true__ to enable the column filters. This will show a header row with filter inputs for each column.  |   |
| export&#8209;filename | The name of the file exported from the table. A file extension will be assigned.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| freeze&#8209;columns | The number of columns to freeze in the table starting from the left hand column.  |   |
| grid&#8209;data |   | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| height | Grid height, When page-mode is set to __scrolling__ you can set the height of the grid to something other than the default __600__  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| id | Specify an element id for the grid. Useful if you later want to target the grid using a selector. If not given then an id will be generated.  |   |
| page&#8209;mode | By default the grid will show all rows in scrolling mode. Set this attribute to __paged__ to enable grid pagination.  |   |
| page&#8209;size | The number of rows to show per-page in paged mode. Defaults to __50__.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| row&#8209;filter | Expression to be used for filtering the rows of a <vdl-datagrid>. This must be an expression and should resolve to either a function or a boolean value. If a function it will be executed when grid updates. The function will have the following signature (rowData, indices) and should return a boolean. <table><thead><tr><th>Variable</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>rowData</td><td>`Array.<(string\|boolean\|number)>`</td><td>The values from each cell in the current row. The order of the row data reflects the underlying order of the array indices rather than the display order.</td></tr><tr><td>indices</td><td>`Array.<(string\|boolean\|number)>`</td><td>Data for the index columns of the row</td></tr></tbody></table> | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| save&#8209;state | Set this to __false__ to disable grid state saving. By default grid state is stored in the user's browser session so that user settings (e.g. page, sorting and search) are preserved if grid data is reloaded. Defaults to __true__.  |   |
| scenario | The default scenario to use for fetching data in the grid. This can be overridden per column but the default will be used when a column does not specify a particular scenario and the index sets will be fetched from the default scenario.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| show&#8209;export | Set this to true to display an export to CSV button.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| width | Set the grid to a fixed width, in pixels. Accepts an integer value. If set to the string __custom__ then the grid width is calculated by adding up all the widths of the columns in the grid. If a column doesn't have a width specified then it is given a default value of __100px__.  |   |


[Back to top](#Tags)

## vdlx-datagrid-column




Must be nested within one of the following elements:

- `vdlx-datagrid`


### Attributes

| attribute | description | |
| --------- | ----------- | --- |
| bottom&#8209;calc | Specify a built-in calculation, one of avg, max, min, sum, concat or count to show that calculated value, alternatively provide a custom function, as a dynamic expression. <table><thead><tr><th>Variable</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>values</td><td>`(string\|boolean\|number)`</td><td>Array of column values</td></tr><tr><td>data</td><td>`string`</td><td>All table data</td></tr><tr><td>calcParams</td><td>`Array.<(string\|boolean\|number)>`</td><td>params passed from the column definition object</td></tr></tbody></table> | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| class | CSS classes to add to the table column cells. You can provide multiple classes separated by spaces.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| editable | Whether the cells within this column are editable.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| editor&#8209;checked&#8209;value | The value to set the cell data to if input type is checkbox and it is checked.  |   |
| editor&#8209;options | An expression that results in one of the follow to be used as the select options: an array of values, an object of property to value or an array of objects containing key and value properties. This will automatically set the `editor-type` to be __select__. <table><thead><tr><th>Variable</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>value</td><td>`(string\|boolean\|number)`</td><td>The value of the cell. Its data type will match that of the array elements in this column.</td></tr><tr><td>rowData</td><td>`Array.<(string\|boolean\|number)>`</td><td>The values from each cell in the current row. The order of the row data reflects the underlying order of the array indices rather than the display order.</td></tr></tbody></table> | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| editor&#8209;options&#8209;include&#8209;empty | Allow array elements to be removed using the select input. Setting this to true will add a blank item to the top of the select list. Defaults to __false__.  |   |
| editor&#8209;options&#8209;set | Name of a set entity to use for select options. This will display labels if a labels entity is defined against this set. This will automatically set the `editor-type` to be __select__.  |   |
| editor&#8209;type | The editor type to use, in edit mode, for cells in this column. If not specified then it will be autodetected based on entity type. Possible values: __checkbox__, __select__, __text__  |   |
| editor&#8209;unchecked&#8209;value | The value to set the cell data to if input type is checkbox and it is not checked.  |   |
| entity | Name of the array entity to show in this column. Throws an error if the entity doesn't exist or is not an array or set type.  |   |
| filter&#8209;by&#8209;formatted | Use formatted values for filtering. This defaults to false unless the entity has a label in which case the default is __true__.  |   |
| format | Specify a number formatting string. Only applicable to array elements of type integer, real, decision variable and constraint. The formatting syntax is explained in the Xpress Insight Developer Guide.  |   |
| heading | A custom header for this column, will default to be the entity alias. Alternatively, you can set the title as the text contents of the <vdlx-datagrid-column> element.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| render | Reference to a custom cell renderer. Overrides any default entity rendering. This will be used to generate the cell value for rendering, filtering and sorting. It must be an expression and resolves as a function, this function should return a string. <table><thead><tr><th>Variable</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>data</td><td>`(string\|boolean\|number)`</td><td>The value of the cell being rendered. Its data type will match that of the array elements in this column.</td></tr><tr><td>type</td><td>`string`</td><td>The type call data requested - this will be __filter__, __display__ or __sort__</td></tr><tr><td>rowData</td><td>`Array.<(string\|boolean\|number)>`</td><td>The values from each cell in the current row. The order of the row data reflects the underlying order of the array indices rather than the display order.</td></tr></tbody></table> | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| scenario | The scenario id/index for this column. Not allowed on index column (when specifying a set entity)  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |
| set | Name of the set entity to show in this column. Throws an error if the entity doesn't exist or is not a set type.  |   |
| set&#8209;position | Index (zero-based) of occurrence of that index set in the index tuple for the array.Defaults to next available position.  |   |
| sort&#8209;by&#8209;formatted | Use formatted values for sorting. This is always set to enabled for calculated columns.  |   |
| sort&#8209;direction | The direction the column data should be sorted in.  |   |
| sort&#8209;order | Sets the column to be sorted by default, provide a number from 0. With multiple sorted columns the number provides the order in which sorting should be applied to the columns, so the highest number will result in the column having sorting applied last.  |   |
| width | The width, in pixels, to set the column.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |


[Back to top](#Tags)

## vdlx-datagrid-index-filter




Must be nested within one of the following elements:

- `vdlx-datagrid-column`


### Attributes

| attribute | description | |
| --------- | ----------- | --- |
| set | Name of the set entity to filter out of the indices for the column.  |  <span style="background-color: #d9534f; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">required</span> |
| value | Single value to fix the indices to.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span> <span style="background-color: #d9534f; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">required</span> |
| set&#8209;position | Index (zero-based) of occurrence of that index set in the index tuple for the array. Defaults to __0__.  |   |


[Back to top](#Tags)

## vdlx-datagrid-validate

Add a validation rule to a `<vdlx-datagrid-column>` element. You can declare multiple `<vdl-validate>` rules within a `<vdlx-datagrid-column>` and they will all be applied. Each rule can specify whether the field is allowed to save data if that rule fails (this is soft validation). The `pass` attribute defines the expression that is called every time the field or autocolumn changes. The expression is automatically given the variables: `entityName`, `value`, `indices` and `rowData` (if used with `vdlx-datagrid`). `entityName` is the name of the entity bound to the field, `value` is the current value being input, `indices` is an array of indices if the field is bound to an array element and rowData is an array containing indices and values of the current row.

### Example

```html
<vdlx-datagrid>
  <vdlx-datagrid-column entity="FactoryDemand">
    <vdl-validate pass="=value >= scenario.entities.SupportLevel.value"
                  allow-save="=scenario.entities.CanSave.value">
      FactoryDemand should be greater than or equal to SupportLevel
    </vdl-validate>
  </vdlx-datagrid-column>
</vdlx-datagrid>
```

Must be contained directly within one of the following elements:

- `vdlx-datagrid-column`


### Element contents

<span style="background-color: #777; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">Text content only</span>

Text content of the element is used as the message to display when attempting to save and validation fails

### Attributes

| attribute | description | |
| --------- | ----------- | --- |
| pass | Expression to used for validating the value of a `<vdl-field>` or `<vdl-table-column>`. This must be an expression and should resolve to either a function or a boolean value. If a function it will be executed on each change to the `vdl-field` or `vdl-table-column` and also when a save is attempted. The function will have the following signature (entityName, value, key) and should return a boolean. <table><thead><tr><th>Variable</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>entityName</td><td>`string`</td><td>Name of the entity being validated</td></tr><tr><td>value</td><td>`(string\|boolean\|number)`</td><td>Value to be validated. The data type depends on the user input binding</td></tr><tr><td>indices</td><td>`?Array.<(string\|boolean\|number)>`</td><td>Optional array indices provided when binding to an array element</td></tr><tr><td>rowData</td><td>`?Array.<(string\|boolean\|number)>`</td><td>The values from each cell in the current row. The order of the row data reflects the underlying order of the array indices rather than the display order.</td></tr></tbody></table> | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span> <span style="background-color: #d9534f; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">required</span> |
| allow&#8209;save | If set to true this will allow a field to be saved even though it is marked as invalid. Defaults to __false__.  | <span style="background-color: #337ab7; color: #fff; font-size: 90%; padding: .1em .4em .2em; margin-bottom: .2em; white-space: nowrap; border-radius: .25em;">accepts&nbsp;expression</span>  |


[Back to top](#Tags)



&nbsp;

© 2020 Fair Isaac Corporation. All rights reserved.