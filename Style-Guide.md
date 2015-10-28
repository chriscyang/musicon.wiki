## Table of Contents
1. [Import Statements](#import-statements)
1. [Naming Variables](#naming-variables)
1. [Aligning Code](#aligning-code)
1. [Quotation Marks](#quotation-marks)
1. [Equals Signs](#equals-signs)
1. [`models.py`](#modelspy)
1. [`.html`](#html)

## Import Statements
* Group import statements in the following order, with each group separated by a blank line:
  1. Python
  1. Django
  1. Application
* Sort by alphabetical order within each group.

**[⬆ back to top](#table-of-contents)**

## Naming Variables
* Always use sensible variable names.
* Shorthand variable names need to be immediately recognizable.
* One-letter variable names are acceptable in `for` loops (typically the first letter of the object being iterated over).

**[⬆ back to top](#table-of-contents)**

## Aligning Code
- Break lines at , and align = or : if it improves readability.
* If it improves readability,
  * break lines at `,`,
  * align lines around `=`, or
  * align lines around `:`.

**[⬆ back to top](#table-of-contents)**

## Quotation Marks
* Use single quotes in `.py` files and double otherwise.
* Exception: Wrap `'` with double quotes and `"` with single quotes when referring to either character as a string.

**[⬆ back to top](#table-of-contents)**

## `models.py`
* No space immediately before and after equals signs when defining field attributes.
* Order field attributes in the following order:
  1. `max_length`
  1. `null`
  1. `blank`
  1.  `choices`
* Always define a `verbose_name` for fields if possible, even when the default is the same as the desired.

**[⬆ back to top](#table-of-contents)**

## `.html`
* Order element attributes in the following order:
  1. `type`
  1. `name`
  1. `id`
  1. `class`

**[⬆ back to top](#table-of-contents)**
