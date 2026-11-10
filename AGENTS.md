# Repository guidance

## Keymap layout and alignment

- Edit `boards/shields/toucan/toucan.keymap` as the canonical keymap.
  `config/toucan.keymap` is a relative symlink; preserve it.
- Show each layer as three main rows of twelve bindings, followed by a
  separate, horizontally centered row of six thumb bindings.
- Group each main row into six left-hand and six right-hand bindings, with
  a clear, consistent gap between hands. Group thumbs three per hand.
- Align each main key column across all three rows within a layer. Size
  columns for their longest complete binding, including its arguments.
  Expand padding across every row when a binding becomes wider.
- Give thumbs six dedicated, equally sized columns on their own row, using
  the longest complete thumb binding as the column width for that layer.
  The two innermost thumbs occupy their own columns INSIDE the main rows'
  wide center gap, as in ACC. Do not place them under the innermost main
  keys or copy the main rows' wide gap into the thumb row.
- Separate thumb columns with one space and thumb hands with four spaces,
  after padding each column to its full width. Reserve two thumb-column
  widths plus six spaces between the main hands. Start the innermost left
  thumb one space after the left main hand's column area; start the right
  main hand one space after the innermost right thumb's column area.
  This centers the thumb grid around the main rows' center gap, regardless
  of unequal main-hand widths. Keep the manually aligned ACC as a reference.
- Use spaces for alignment and four-space indentation for nested nodes.
  Long keymap rows are intentional; do not wrap individual bindings.
- Formatting-only changes must preserve binding order and behavior.

## Behavior and documentation

- Keep H/J/K/L mapped to Left/Down/Up/Right arrow keys on MOVE.
  MOUSE and EXTRA use those positions for pointer movement via `&mmv`.
- Preserve layer indices unless a change explicitly requires renumbering.
  MOVE is index 4; MOUSE is index 5 and must stay above MOVE so either thumb
  order can access mouse controls. The trackpad touch processor uses MOUSE.
- Check layer references, combo positions, and trackpad processors when
  changing layer access or physical key positions.
- Accent macros target macOS Option/dead-key sequences. Preserve modifier
  release between the prefix and following key.
- Update `docs/keymap.md` when changing bindings or layer access.
- Respect existing uncommitted work and keep edits scoped to the request.

## Validation and style

- Check every layer has 42 bindings in rows of 12, 12, 12, and 6, with
  vertically aligned main columns and a dedicated thumb grid centered on
  the main rows' inter-hand gap.
- Review the diff for unintended binding changes and run `git diff --check`.
- For firmware changes, use the ZMK build matrix in `build.yaml` and the
  repository's GitHub Actions workflow when available. Report clearly if a
  firmware build was not run.
- Preserve the checkout-relative `ZMK_CONFIG` arguments in `build.yaml` so
  the keymap symlink resolves during builds.
- Never leave trailing whitespace. Wrap Markdown prose at 80 characters.
- Commit only when requested; use lowercase commit messages.
