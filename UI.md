The UI module is where most of the viewers visible elements can be found. Use the table below to scroll to the appropriate sub-module. Each sub-module includes a screenshot of where to visually find it on the map, as well as what should or shouldn't go into that sub-module.

| Submodule Names   |         |          |
|-------------------|---------|----------|
| [appbar](#appbar) | basemap | common   |
| details           | export  | filters  |
| help              | loader  | mapnav   |
| metadata          | panels  | settings |
| sidenav           | toc     | toolbox  |
| tooltip           |         |          |

# Appbar
![](http://i.imgur.com/rg3Yt0e.png)

Contains the functionality of the top left navigation bar as shown above. This includes the functionality for displaying:
- legend
- left side menu
- basemap selector
- context aware secondary menu (second line only visible when legend is open)

Only content that appears in either the main navigation bar or the secondary context aware bar should be added here.