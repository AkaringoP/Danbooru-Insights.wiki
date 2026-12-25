*Common to all three apps.*

Both dashboards and the graph work on a phone or tablet with a userscript manager, and all of it can be used without a mouse.

## Touch screens

### One rule for taps

Wherever a mouse would hover and then click, a finger taps twice:

1. **The first tap shows** the item: its tooltip, card or details.
2. **A second tap on the same item, or on its tooltip, opens it** (the search, the post). What opens on a second tap says so. In a pie slice's tooltip the picture opens its post, and the rest of the tooltip the slice's search.
3. **A tap elsewhere, or a scroll, closes it.**

This holds for the graph's cells, pie slices, months of the charts, scatter dots, tag cloud words, the tag links of At a glance, and the legends of the preview popover.

### What differs on a phone

| Thing | On a phone |
|---|---|
| The preview popover | Opens from the **📋** button beside 📊 (a computer opens it by resting the mouse on 📊, unless its ⚙ is set to the button), and the browser's Back closes it. |
| The dashboards | Fill the screen. Every pair of half-width widgets is stacked in one column at 768px and below, and the pie's two rows of tabs wrap as one. |
| The browser's **Back** button | Closes an open dashboard, the preview popover or Signature Characters' whole list instead of leaving the page. |
| Touch targets | Buttons and switches are larger. |
| The settings popovers | Open below their ⚙, inside the screen. |
| The layout editor | Has no map; tap **ⓘ** for a widget's card. |
| The seasonal drawing | Left out where it would cover the header; the flags and falling pieces stay. |

"Phone" here means a device whose main pointer cannot hover. A PC with a touch screen and a mouse gets the desktop behaviour.

## Keyboard

Everything that can be clicked can be reached with **Tab** and used with **Enter** or **Space**.

| Where | Keys |
|---|---|
| The status line | Tab to 📊, ⚙ or 🧩; Enter opens it. The preview popover has a key only as a button: set **Preview** to **By a 📋 button** in ⚙, and Tab reaches 📋 too. |
| A dashboard or a settings popover | Opens as a dialog: Tab stays inside it, **Escape** closes it, and the focus returns to the button that opened it. |
| Something opened inside a dashboard (a tag's uploader card, the scatter plot's post list) | Escape closes that first, not the dashboard. |
| Tabs and switches (pie tabs, G / S / Q / E, Median, year buttons) | Enter or Space. A screen reader hears which one is pressed. |
| **Tag Cloud** | One Tab stop. **← → ↑ ↓**, **Home** and **End** move between words; Enter or Space opens a word's search. |
| **Monthly Activity** | One Tab stop, on the latest month. **← →**, **Home** and **End** move between months and show each one's tooltip; Enter opens the month's posts. |
| **Post Performance** | The switches, then the axis labels: focusing one draws its line, Enter opens its posts. |
| **Layout editor** | Tab through switches, ⓘ and handles. On a focused handle, **↑** and **↓** move the widget. |

## Reduced motion

With your system's "reduce motion" setting on, the dashboards' transitions and animations end at once: charts appear in their final state, the seasonal pieces stand still, and the Uploads card changes pane without sliding. Loading spinners keep turning, since they are the only sign that something is happening.

## High contrast

In a forced-colours mode (Windows' contrast themes), the browser repaints the pages in the system's colours. Charts and their colour keys keep their own colours so they can still be read against each other, and a selected tab or switch is marked with the system's highlight colour.

## Contrast and text

Text in the dashboards meets WCAG AA contrast (4.5:1) in both the light and the dark theme, on the seasonal backdrops too.
