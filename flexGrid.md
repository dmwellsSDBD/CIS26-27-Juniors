Flexible Box / Flexbox - A CSS layout mode that provides an efficient way to lay out elements in a container so the elements behave predictably when the container is resized or viewed on a different screen sizes.

Flex Container - an element that has the CSS property of display set to flex
    .items {
        display: flex;
    }

Flex item - is a child element of a flex container that is positioned and sized according to various CSS flexbox properties.

# Flex Container Properties

flex-direction - property defines the direction of flex items within the container using values: row, row-reverse, column, column-reverse

gap -  property defines the space between flex items
Ex:   gap: 10px;

justify-content - property justifies the flex items within the container using values: flex-start, flex-end, center, space-between, space-around space-evenly

flex-wrap - property determines if or how flex items wrap onto multiple rows when the container is not wide enough to hold all items, using values: nowrap, wrap, wrap-reverse

# Flex Item Properties

flex-basis - property sets the initial length of a flex item. The values can be auto, a percentage, or a length unit (px, em, rem)

flex-grow - property sets a proportion that determines how much of the available container space should be assigned to the item. The default is 0, meaning the size should be based on the items.

flex-shrink - property sets a proportion that determines the item's minimum size. The default is 1, meaning the size should shrink at the same rate as other items when the container width shrinks. A value of 0 means the item should not change sizes when the container width shrinks.

# The flex property
the shorthad property flex specities flex-grow, flex-shrink, and flex-basis together.
Ex.  flex: 0 1 auto;