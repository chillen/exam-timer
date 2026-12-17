# Exam Timer

A simple timer to use for in-class exams. Code supported by Opus 5.5.

- By default, tries to keep the browser awake.
- Remembers the running timer for the tab, so an accidental refresh doesn't lose it
- Allows for simple notes to show on screen, resizing text, light mode and dark mode, hides distracting seconds by default and only shows seconds when <= 1 minute remains
- Pausing and resetting require a double press to avoid accidental pausing and resetting of the timer

## Keys

| Key | |
| --- | --- |
| digits, Enter | set hours, minutes and seconds, start |
| P P | pause (press twice) / P resume |
| R R | reset (press twice) |
| + / - | bigger / smaller |
| S | show seconds on / off |
| C | switch between timer and clock |
| D | light / dark |
| / | write a note (Enter or Esc to finish) |
| W | keep the screen awake on / off (on by default) |

Controls appear at the bottom when the mouse moves.

## Links

Settings can also be set in the URL. The address bar updates as you change things so that it's easy to share or set up in advance. 

Options go after a `?` and are joined with `&`:

```
https://chillen.github.io/exam-timer/?t=2h30m&theme=dark&note=Calculators+allowed
```

| Option | Values | Default | |
| --- | --- | --- | --- |
| `t` | e.g. `2h30m`, `45m30s`, `90m` | none | Duration. Loads the time; press Enter to start. |
| `end` | 24-hour time, e.g. `14:30` | none | Count down to that time today. Starts on its own, so every room ends together. Overrides `t`. |
| `view` | `clock` | timer | Show the current time with "Ends at ..." underneath. |
| `seconds` | `on` | off | Show `HH:MM:SS` instead of `HH:MM`. |
| `size` | percent, e.g. `80`, `120` | `100` | Text size. |
| `theme` | `light`, `dark` | system | Colour scheme. |
| `awake` | `off` | on | Let the screen sleep. |
| `note` | any text | none | Note under the timer. Use `+` or `%20` for spaces. |
