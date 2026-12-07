# CSS Grid Layout

Grid Layout - CSS layout mode that divides a webpage into a rectangular grid in which to position pages elements. Unlike Flexbox, this is a two-dimensional layout.

Grid container - any element that has the CSS property display set to grid to create a block-level grid container or inline-grid.
EX> <div style="display: grid;"></div>

Grid item - a child element of a grid container that is by default placed into a single grid cell

grid-template-columns - this is the property that defines the grid container's number of columns and optionally the width of each column.

EX>  grid-template-columns: 50px 90px auto auto;
= 4 column grid, 1st 50px wide, 2nd 90px wide, 3rd & 4th = with split evenly across whatever space is left

# Controlling the grid container

gap - this property defines the gap between each grid row and column
EX>. gap: 5px 25px

grid-template-rows - this property defines the height of each row
EX>   grid-template-rows: 20px 40px;    1st row 20px.2nd row 40px.

justify-content - the property horizontally aligns the grid items inside the grid container using values:
start, end, center, stretch, space-around, space-between, space-evenly

align-content- this property vertically aligns the grid itmes inside the grid container using values:
start, end, center, stretch, space-around, space-between, space-evenly

# Controlling grid item placement


grid-row - this property lists the grid item's starting and ending row line numbers.
EX>   grid-row: 1 / 3;

grid-column - This property lists the grid item's starting and ending column line numbers
EX>   grid-column 1 / 4;

grid-area - this property lists the grid item's starting and ending row and column numbers.
EX>   grid-area: 2 / 3 / 4;

# Naming Grid items (sections)
grid-area - this concept names sections of the grid and allows you to assign elements to certain sections

grid-template-areas - this property specifies the grid layout using the named grid items