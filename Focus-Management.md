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
- When the viewer is activated, the tab order is confined to the viewer container 

Unfortunately, all this means the focus needs to be actively managed by us.

#### Proposed focus behaviours

There seem to be many edge cases when managing focus and handling simultaneous keyboard and mouse interactions. These are the rules specifying how focus should be managed within (and outside) the viewer.

##### When inactive:

- Clicking an activation dialog with a mouse activates the viewer and closes the dialog
- When map object get focus, arrow keys pan the map; +/- keys zoom the map; "Enter" triggers identify; (check out how Google map does keyboard navigation)
- When the user mouse-clicks a truly focusable element, the viewer activates without showing an activatin dialog and a focus moves to that element (browser default behavour)
- When the user mouse-clicks a non-focusable element, the viewer activates without showing an activation dialog
  - ~~the focus is removed from the currently focused element and placed on the document body~~ (browser default behaviour)
  - ~~the clicked element is stored and the next time "Tab" or "Shift Tab" is pressed, the focus moves to the next or previous focusable element counting from the stored one~~ (browser default behaviour)

_**Note:**_ This implies that clicking anywhere in the viewer activates the focus manager.

##### When active:

- When the user mouse-clicks outside the viewer, the viewer deactivates
- ~~When the user mouse-clicks a truly focusable element inside the viewer, a focus - moves to that element (browser default behavour)~~ (default browser action)
- ~~When the user clicks a non-focusable element inside the viewer~~
  - ~~the focus is removed from the currently focused element and placed on the document body~~
  - ~~the clicked element is stored and the next time "Tab" or "Shift Tab" is pressed, the focus moves to the next or previous focusable element counting from the stored one~~
  - ~~the map is considered a "focusable" element here~~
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

- When the viewer is the last (focusable?) element on a host page:
  - The activation dialog is shown when the viewer gets focus
  - Pressing "Shift + Enter" (exiting the viewer) moves the focus to the address field

_**Note:**_ No solution yet, see above

- When the focus moves outside of the viewer unintentionally (selecting an option in a drop-down menu, closing a panel using a "Close" button, etc.), it's recaptured and returned to the element which had focus (or next/previous if that one was destroyed)

_**Note:**_ We don't yet determine intentional focus movements. Currently we watch for focusout events with `relatedTargets` going nowhere (`null`), a sign indicating the element with focus is being hidden/destroyed. 