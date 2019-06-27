Suggested new format for addon:

# components/tables/ 

tables/basic

tables/responsive

# components/forms/
**requires controls/button**

form/basic - Basic form

form/edit - Edit aware form

form/ember-model - Ember model aware form

forms/inputs/-input-wrapper - component for helping with labels/errors/hints

forms/inputs/checkbox

forms/inputs/date - `<input type=date>`

forms/inputs/datepicker - https://ember-power-calendar.com/cookbook/datepicker

forms/inputs/debounce 
- Would it be worth adding this as an option to most inputs? `onDebounce=(action)`

forms/inputs/email

forms/inputs/number

forms/inputs/masked 
- Would it be worth adding this as an option to most inputs? `mask=<>`

forms/inputs/password

forms/inputs/radio-group

forms/inputs/range

forms/inputs/search

forms/inputs/selects/multi - https://ember-power-select.com/

forms/inputs/selects/multi-lazy

forms/inputs/selects/native

forms/inputs/selects/single - https://ember-power-select.com/

forms/inputs/selects/single-lazy

forms/inputs/telephone

forms/inputs/text

forms/inputs/time

forms/inputs/url

# components/modals/ 
modals/basic

modals/ember-model **requires modals/form**

modals/form **requires forms/**

# components/controls/ 
controls/button - Our async aware buttons

controls/dropdown - https://ember-basic-dropdown.com/

controls/pagination

# services/
services/alert - Our alerts and confirmations service

# mixins/
mixins/routes/pagination - pagination mixin for working with api_me

mixins/routes/sorted - pagination mixin for working with api_me
