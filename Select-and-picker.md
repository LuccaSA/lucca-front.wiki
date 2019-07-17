# tl;dr

here are the underlying principles used for the select, how it goes from the [most basic-est](http://prisme.lucca.io/components/form/select?example=basique) select to the [user-select](http://prisme.lucca.io/components/user/select)

# Input with a picker

the first basic notion used here is the notion of an input with a picker.

the input handles
- the 2 way data binding - via implementing the logic behind the ng control value accessor
- when to open/close the picker - via implementing popover trigger and target
- listens to its picker to update the value when the picker wnats to change it

while the picker
- diplays a way too pick a value
- highlights the current value
- notifies its input when a new value is selected

this definitions allow us to tackle all kind of inputs

- a select with a list of options
- a date input with a date picker, a la [MatDatePicker](https://material.angular.io/components/datepicker/overview)
- a color picker like [this one](https://www.syncfusion.com/angular-ui-components/angular-color-picker)
- a text input with an [auto complete](https://material.angular.io/components/autocomplete/examples)

they can all be summerized by
- an input handling 2-way data binding
- a picker allowing selection of a value in a user friendly way

so then any type of input can be coupled with any kind of picker, a date input with a option-picker instead of a calendar for example.

for now only 2 kinds of picker exist in LF
- option picker allowing you to select one or more options in a list of options
- tree option picker, same but the options are displayed as a tree, and the logic behind selecting multiple options changes a bit, see [department select](http://prisme.lucca.io/components/form/department-select)

> you can find the interfaces definitions here
> - [input](https://github.com/LuccaSA/lucca-front/blob/master/packages/ng/libraries/core/src/lib/input/input.model.ts#L8)
> - [picker](https://github.com/LuccaSA/lucca-front/blob/master/packages/ng/libraries/core/src/lib/input/picker/input-picker.model.ts)
> as you can see a picker panel extends a popover panel - see guide on popovers for more info on how the popovers work

# Select and displayer - WIP

# Option picker - WIP

# Tree picker - WIP

# All in one select components - WIP
