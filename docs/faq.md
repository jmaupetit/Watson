# Frequently Asked Questions

## Can I delete all my frames?

Yes! To do so, delete the `frames` file in your configuration folder (see
[configuration](user-guide/configuration.md) to find its location). This cannot
be undone, so back the file up first if you may need your history later.

## Can I restore my frames from a backup?

Each time Watson saves your frames, it keeps the previous version in the
`frames.bak` file, next to the `frames` file. If the `frames` file got damaged,
copy `frames.bak` over it before doing anything else. Only the last change is
missing from it.
