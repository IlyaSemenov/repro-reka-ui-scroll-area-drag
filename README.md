# Reka UI ScrollArea: the scrollbar hides while its thumb is held

Reproduction for a bug in `ScrollArea` of [Reka UI](https://reka-ui.com) 2.12.0 with `type="scroll"`.

[Open in StackBlitz](https://stackblitz.com/github/IlyaSemenov/repro-reka-ui-scroll-area-drag)

1. Scroll the list so that the scrollbar appears.
2. Press the thumb and drag it a little.
3. Hold the button without moving for a second: the scrollbar disappears.
4. Move the pointer: the list no longer scrolls. Release the button.
5. Try to select text on the page: `document.body.style.webkitUserSelect` stays `none`, as the page shows.
