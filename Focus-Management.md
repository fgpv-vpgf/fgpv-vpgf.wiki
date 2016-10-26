### Focus Management

To be accessible and WCAG 2 compliant, the viewer needs to support keyboard users as well as mice-wielding ones (by extension, dual-class power users who use both devices also need to be thought of). The focus manager is therefore responsible for allowing users to navigate through the viewer seamlessly, making content easy to reach no matter what input device is used.

#### Important concepts you should know

Before we go into how it works, there are some key concepts you'll need to be aware of that affect all parts of the viewer:

- The `$rootElement` has an `rv-trap-focus` property set in `bootstrap.js` (more on this later)
- Any element which is not a descendent of `$rootElement` but should be considered a part of the viewer must have an `rv-trap-focus` property set with a value equal to the `$rootElement` id property
- The javascript prototype functions `focus`, `preventDefault`, `stopPropagation`, and `stopImmediatePropagation` are disabled for all elements and descendents of an `rv-trap-focus`.
    - To set focus, use `focusService.setFocus(myElement)`
    - `preventDefault`, `stopPropagation`, and `stopImmediatePropagation` can be used by passing an extra parameter `true` as in `$('#myElement').preventDefault(true)`. You should never prevent or stop the bubbling of `mousedown`,`keydown` or `keyup` as they are needed for the focus manager to work effectively.
- The tabindex of all focusable elements inside the viewer (except for the map) is set to -1. You should not set or rely on tabindex for proper tab order.

#### rv-trap-focus

An element with this property ensures that focus will not leave, unless the element itself is destroyed or hidden. When the last element is reached and the `tab` key is pressed the first focusable element is focused. 

#### How it works

When focus reaches the viewer in an embedded page, a dialog appears asking if the user would like to enter the viewer, or provides the option to skip over it. In full screen viewers, or when navigated to by mouse, the viewer is activated automatically. If the user chooses to skip the viewer, the tab key moves focus to the next element outside the viewer. Since all viewer elements have a tabindex of `-1`, this is handled natively by the browser itself. If the user chooses to enter the viewer, the focus manager intercepts all tab key presses and handles the focus movement.

It's common for focused elements to be destroyed or hidden during normal viewer use such as when a panel is closed or a menu disappears. When this happens, the last known focusable element is automatically focused. 

To escape the viewer the user must press `escape` + `tab`. This disables focus management and the tab key naturally moves to the next focusable element outside the viewer. Mouse clicking outside the viewer also disables it.

#### When to use the focus manager

There are two instances you should use the focus manager:

- When a user action (like a click or keypress) changes the viewer and you'd like focus moved to some other area of the viewer. A common scenario is when a dialog opens and you'd like focus moved to the close button.
- When you want to override the default focus movement behaviour between two elements. This is done automatically in table of contents when you select `settings` and the settings panel opens. A link between the toc layer and the setting panel has been created. 


***


### Previous notes (to be revised/removed as appropriate) 

- the viewer is embedded into a host page and although it's boxed off from the rest of the content, drop-down menu are rendered outside of that container messing up the tab order (the focus is lost when the menu is closed and it goes back to the top of the page)
- the focus is lost and goes to the top of the page when closing a panel
- the host page might steal the focus from the viewer

The viewer needs its internal tab order, independent from the tab order of the host page (which is out of our control anyway) and the viewer should be represented by a single focusable target in the host page tab order. Being represented as a single target, lets users skip the viewer quickly by tabbing on (an alternative would be to provide skip links, similar to ones added to the top of the page and let the user tab through the viewer otherwise; however, I think opting-out from using the viewer is more imposing on users as they might not be interested in the map).

Interacting with the viewer:

- When focused, the viewer should present a dialog explaining how to activate/deactivate the viewer (the text of this dialog should be mirrored in the aria description)
  - Enter - activates the viewer
  - Tab - skips to the next focusable element on the page after the viewer container
  - Shift + Enter - exists the viewer and moves focus to the next focusable element
  - Shift + Tab - goes to the previous focusable element
  - Suggestion:  Pressing "Esc" multiple times shows a notification explaining that "Shift + Enter" can be used to exit the viewer; just "Esc" cannot be used as pressing it closes open panels; as an option, if no panel/menu can be closed, "Esc" exits the viewer
- When the viewer is activated, the tab order is confined to the viewer container 

Unfortunately, all this means the focus needs to be actively managed by us.

#### On Intention Detection

To determine if a click (mouse, keyboard, or a tab) happened outside the viewer, instead of trying to check when the clicked element is located, the visual positioning should be used instead. If the coordinates of the click event are inside the viewer container, the click is considered inside the viewer and the focus should be re-captured if it escapes; otherwise, the click is considered belonging to the host page and the focus should not be recaptured (the viewer must deactivate at this point)

For elements that might "poke" out of the viewer container, (like the drop down menu for example), check if that item or any of its parents (up to `body`) has a `rv-*` class set. This will indicate relationship to the currently active viewer (you can't open a menu in another viewer without activating it first - an act of opening the menu will activate it).
Its is conceivable that a dialog can be rendered outside the viewer container, then, if there are several viewers on the page, switching to a different viewer and clicking on the dialog, will be mistakenly interpreted as a click on something belonging to the active viewer. To avoid this, all elements that may poke out of the viewer container need to tagged (actual node attribute or a data attribute) with a viewer id.

#### Proposed focus behaviours

There seem to be many edge cases when managing focus and handling simultaneous keyboard and mouse interactions. These are the rules specifying how focus should be managed within (and outside) the viewer.

##### When inactive:

- Clicking an activation dialog with a mouse activates the viewer and closes the dialog
- When map object get focus, arrow keys pan the map; +/- keys zoom the map; "Enter" triggers identify; (check out how Google map does keyboard navigation)
  - a modifier key to pan slower when using keyboard
  - instead of crosshairs use a shape (a circle or a box that matches the identify buffer size) (good to have for touch as well)

- When the user mouse-clicks a truly focusable element, the viewer activates without showing an activatin dialog and a focus moves to that element (browser default behavour)
- When the user mouse-clicks a non-focusable element, the viewer activates without showing an activation dialog
  - browser default behaviour
- Tabbing to the viewer and focusing on it actually focuses on the map; after activation, arrow keys should pan the map


_**Note:**_ This implies that clicking anywhere in the viewer activates the focus manager.

##### When active:

- When the user mouse-clicks outside the viewer, the viewer deactivates
- ~~When the user mouse-clicks a truly focusable element inside the viewer, a focus - moves to that element (browser default behavour)~~ (default browser action)
- ~When the user clicks a non-focusable element inside the viewer
  - the map is considered a "focusable" element here
    - clicking on the map with a mouse, sets focus on the map
    - triggering identify with a keyboard sets focus on the close button on the identify panel

- When the viewer is a single-page app (https://github.com/fgpv-vpgf/fgpv-vpgf/issues/834):
  - The viewer is activated automatically
  - The activation dialog is not shown at any point
  - The tab order is not restricted to the viewer container (the user can tab to the address field)
  - "Shift + Enter" combination - moves the focus to the address field
- When the viewer is the first (focusable?) element on a host page:
  - Pressing "Tab" after the page loads focuses on the viewer
  - The activation dialog is shown when the viewer gets focus
  - Pressing "Shift + Tab" when the activation dialog is displayed moves the focus to the address field

_**Note:**_ There is no solution yet to determine first element condition. For example, when there are multiple maps on a page, one viewer may mistakenly believe it is a first element if it is first to load.

***Further Note:*** a css selector for finding focusable elements can be updated to include the viewer container; bootstrap can be made to announce when a new map is dynamically injected into the host page

- When the viewer is the last (focusable?) element on a host page:
  - The activation dialog is shown when the viewer gets focus
  - Pressing "Shift + Enter" (exiting the viewer) moves the focus to the address field

_**Note:**_ No solution yet, see above

- When the focus moves outside of the viewer unintentionally (selecting an option in a drop-down menu, closing a panel using a "Close" button, etc.), it's recaptured and returned to the element which had focus (or next/previous if that one was destroyed)

_**Note:**_ We don't yet determine intentional focus movements. Currently we watch for focusout events with `relatedTargets` going nowhere (`null`), a sign indicating the element with focus is being hidden/destroyed. 