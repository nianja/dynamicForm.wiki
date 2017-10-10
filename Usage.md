* ### ### # Instructions
***

This plugin has been specifically designed to be easy to use.

1. Import jQuery, and then this plugin.
2. Create a master template of the section you want to use.  This section is normally hidden from view, but the plugin will copy all properties directly, so it is easiest to place the template inside `<div>` tags, and make that layer hidden, rather than the template itself.
3. Create an anchor for where you want the dynamic section to appear.  It is not necessary for the two to be within any specific proximity, but it is cleaner to keep them close.
4. Specify the anchors and the corresponding templates.
5. Initialise the templates.

# Structure
`$(document).dynamicTemplate(action, key, value, options);`
### Example

    $(document).ready(function() {
        $(document).dynamicTemplate('set', '#anchor', '#template')
            .dynamicTemplate('init');
    });

# Actions
Please note that all actions are case-sensetive.
## set
Register an anchor and its corresponding template
### Example
`$(document).dynamicTemplate('set', '#anchor', '#template');`.

## unset
Unregisters an anchor.
### Example
`$(document).dynamicTemplate('unset', '#anchor');`.

## init
Loops through all registered anchors, and copies the template once to enable further input.
### Example
`$(document).dynamicTemplate('init');`.

## add
Add this to the `onclick` event of a button in the template, to allow users to add more fields.

NB: It is required to include `this` in this field.
### Example
`$(document).dynamicTemplate('add', '#anchor', this);`.

## remove
Add this to the `onclick` event of a button in the template, to allow users to remove the corresponding fields.

NB: It is required to include `this` in this field.
### Example
`$(document).dynamicTemplate('remove', '#anchor', this);`.

# Options
As with many jQuery plugins, you can change some options to suit your specific needs.

## debug
Options: `true || false`

Default: `false`

Set to `true` to output information messages to console.  Requires `silent` to be `false` in order to output.

## silent
Options: `true || false`

Default: `true`

Set to `false` to output information messages to console.  Setting this to `true` and `debug` to `false` will display error messages only.

## domElements
Options: _any dom elements whose attributes must be amended to ensure uniqueness_

Default: `'input, select, label'`

Used in conjuction with `domElementAttr`.  If an input has an `id` of `'name_0'` in the template, this will change the `id` to `'name_1'` in the first copy of this field, and 2 on the second etc.  The number always increases to ensure no duplicates, even if entries are deleted.

## domElementAttr
Options: _any attributes which must be amended to ensure uniqueness_

Default: `['for', 'id', 'name']`

Used in conjuction with `domElements`.  If an input has an `id` of `'name_0'` in the template, this will change the `id` to `'name_1'` in the first copy of this field, and 2 on the second etc.  The number always increases to ensure no duplicates, even if entries are deleted.

## withDataAndEvents
Options: `true || false`

Default: `false`

See jQuery API documentation for description - [jQuery - clone()](http://api.jquery.com/clone/).

## deepWithDataAndEvents
Options: `true || false`

Default: `false`

See jQuery API documentation for description - [jQuery - clone()](http://api.jquery.com/clone/).

## Error messages
The following options can also be set, although usage is limited, as error messages are only shown in console.

* `notImplemented`
* `targetNotExist`
* `templateNotExist`
* `unknownAction`
* `emptyRegister`
* `minimumElements`