When pairing grid-column-start and grid-column-end, you might assume that the end value has to be greater than the start value.

grid-column-start: 1;
grid-column-end: 3;
grid-row-start: 1;
grid-row-end: 3;

Instead of defining a grid item based on the start and end positions of the grid lines, you can define it based on your desired column width using the span keyword. Keep in mind that span only works with positive values.

Grid-column is a shorthand property that can accept both values at once, separated by a slash. For example, 
grid-column: 2 / 4;

Shorthand for grid-column and grid-row is grid-area: 1 / 1 / 3 / 6; which does both.

The CSS Grid Garden gets very challenging in the 20's. Needed a youtube video for assistance.