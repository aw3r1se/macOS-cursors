# macOS Cursors

A lightweight set of macOS-style mouse cursors shipped as a single CSS file.

Drop it into any web project and replace the default pointers with macOS ones in seconds — no JavaScript, no build step.

🔗 **[Live demo](https://aw3r1se.github.io/macOS-cursors)**

## Installation

```sh
npm i macos-cursors
```

## Usage

Import the stylesheet once, anywhere in your CSS:

```css
@import 'macos-cursors/style.css';
```

The default cursor is applied globally to the `html` element on import.
To set a specific cursor, add the matching class to an element:

```html
<button class="cursor-pointer">Click me</button>
<div class="cursor-grab">Drag me</div>
```

## Available cursors

| Class                 | Fallback      | Cursor                                |
|-----------------------|---------------|---------------------------------------|
| *(default)*           | `auto`        | <img src="cursors/auto.cur">          |
| `.cursor-pointer`     | `pointer`     | <img src="cursors/pointer.cur">       |
| `.cursor-text`        | `text`        | <img src="cursors/text.cur">          |
| `.cursor-move`        | `move`        | <img src="cursors/move.cur">          |
| `.cursor-grab`        | `grab`        | <img src="cursors/grab.cur">          |
| `.cursor-grabbing`    | `grabbing`    | <img src="cursors/grabbing.cur">      |
| `.cursor-crosshair`   | `crosshair`   | <img src="cursors/crosshair.cur">     |
| `.cursor-not-allowed` | `not-allowed` | <img src="cursors/not_allowed.cur">   |
| `.cursor-help`        | `help`        | <img src="cursors/help.cur">          |
| `.cursor-zoom-in`     | `zoom-in`     | <img src="cursors/zoom_in.cur">       |
| `.cursor-zoom-out`    | `zoom-out`    | <img src="cursors/zoom_out.cur">      |
| `.cursor-ns-resize`   | `ns-resize`   | <img src="cursors/ns_resize.cur">     |
| `.cursor-ew-resize`   | `ew-resize`   | <img src="cursors/ew_resize.cur">     |
| `.cursor-nw-resize`   | `nw-resize`   | <img src="cursors/nw_resize.cur">     |
| `.cursor-ne-resize`   | `ne-resize`   | <img src="cursors/ne_resize.cur">     |
| `.cursor-writing`     | `auto`        | <img src="cursors/writing.cur">       |
| `.cursor-alter`       | `auto`        | <img src="cursors/alter.cur">         |

Each cursor falls back to the listed native CSS value if the `.cur` image
fails to load.

## Contributing

Contributions are welcome!

1. Fork the repo and create a branch.
2. Commit with a `feat:` / `fix:` prefix.
3. Test locally (open `index.html` in a browser).
4. Open a pull request.

---

macOS is a trademark of Apple Inc. This project is not affiliated with,
endorsed by, or sponsored by Apple Inc.
