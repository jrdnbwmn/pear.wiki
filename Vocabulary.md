Pear uses some specific vocabulary in its directories and design system. The wording is based off of Object–Oriented CSS (OOCSS) and "design system" principles. 

*Objects* in Pear are divided into three types:

_**Elements:**_ Elements are basic building blocks; they have distinct properties and can’t be broken down further without losing their meaning.

_**Components:**_ Components are elements grouped together, which take on new properties as a result; they are groups of elements that function together as a unit like a form label, search input, and button combining to form a search form.

_**Blocks:**_ Blocks are distinct chunks of a webpage; they are groups of components and sometimes solitary elements.

Pear also has a pattern for including skins:

_**Skins:**_ In OOCSS, "skins" are defined as repeating visual features (like borders, backgrounds, margins, paddings, and so forth) or any extension to an object that you can define separately and then mix-and-match with your various objects to achieve visual variety, while remaining visually consistent and writing much less code. 

There's a folder called "utilities" in the SCSS directory.

_**Utilities:**_ For Pear, utilities are defined as tools we use to improve coding, such as normalization and mixin tools. Utilities don't necessarily have anything to do with the design system or OOCSS, so they are kept separate. 