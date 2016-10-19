### Focus Management

To be accessible and WCAG 2 compliant, the viewer needs to support keyboard users as well as mice-wielding ones (by extension, dual-class power users who use both devices also need to be thought of). Angular Material does a lot up-front to support keyboard accessibility, but not everything that is needed. Some things that go wrong: 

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