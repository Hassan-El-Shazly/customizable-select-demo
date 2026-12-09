# Two selects

A page comparing the two ways to build a dropdown: a div with JavaScript on the left, a real `<select>` on the right.

The native one is styled with `appearance: base-select`. The `<option>` elements hold real markup, so each row keeps its coloured dot, `<selectedcontent>` keeps that dot in the closed control, `::picker(select)` styles the list and `option::checkmark` styles the tick.

Everything styled sits inside `@supports (appearance: base-select)`, so a browser that does not know the feature gets a plain select and the page still works. The line under the title says which of the two you are looking at.

Live: https://hassan-el-shazly.github.io/customizable-select-demo/

The screenshot is from Chrome 157. The open picker is not in it because the picker is drawn by the browser, outside the page.
