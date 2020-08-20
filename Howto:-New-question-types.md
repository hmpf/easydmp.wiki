Questions roughly come in two types: Those that can be shown with a form, and those that need a formset. The former is much easier and quicker to make than the latter.

A formset is needed for multiple, number non-predetermined, rows of the same thing, where at least one thing is typed in. For instance an url (validated free text) and its title text (free text); or a cost with a sum (written number), a currency (drop down) and a description (free text).

If each row just asks for a small set of single, predetermined things there is already a ChoiceQuestion (max one) or a MultipleChoiceOneTextQuestion and the CannedAnswer model. If there more than ten predetermined things consider using one of the EEStore question types.

A simple Question like `date` consist of a proxy model inheriting from Question with an `input_type`, and a form for the `same input_type`. If it's a single field like in `date` that's it, but for a complex field like `daterange` you also need a widget.

A formset like `cost` also has a proxy model inheriting from Question, but in addition to the form it also has a formset. It is also always necessary to make a widget for combining all the fields in the form.

