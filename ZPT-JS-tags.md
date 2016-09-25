The name of tags are not the same because if they were the resulting HTML douments will not be well formed. The list of tags with their equivalences are:

| ZPT tag name | ZPT-JS tag name | Description |
|----------|:-------------:|------:|
| metal:define-macro | data-mdefine-macro | Defines a macro |
| metal:define-slot | data-mdefine-slot | Defines a slot to make possible to fill it later |
| metal:fill-slot | data-mfill-slot | Fills a slot |
| metal:use-macro | data-muse-macro | Invokes a macro |
| tal:attributes | data-tattributes | Replace the value of one or more attributes |
| tal:condition | data-tcondition | Display or hide nodes depending on a condition |
| tal:content | data-tcontent | Replace the content of the element |
| tal:define | data-tdefine | Define one or more variables |
| tal:on-error | data-ton-error | Handle errors |
| tal:omit-tag | data-tomit-tag | Remove an element, leaving the content of the element |
| tal:repeat | data-trepeat | Repeat an element |
| tal:replace | data-treplace | Replace the content of an element and remove the element leaving the content |

The tags can be changed. Customize the `defaultTag` variable in `js/app/jsptContext.js` file. You can also use `jsptContext.setTags( tags )` to define the tags programmatically.

Important: **after this point we will refer to tags as the ZPT-JS tag name**.