# @zag-js/autocomplete

## 2.0.0-next.5

### Minor Changes

- [`3cd66e2`](https://github.com/chakra-ui/zag/commit/3cd66e2b3685b9a1353d69ce018a7c45fc0e876f) Thanks
  [@segunadebayo](https://github.com/segunadebayo)! - - Add the autocomplete machine, a text input with suggestions
  where the value is the text.
  - Add `mode` to control filtering and inline completion.
  - Add `submitOnSelect` to submit the form when a suggestion is chosen.

### Patch Changes

- [`08bdde4`](https://github.com/chakra-ui/zag/commit/08bdde4536ec6dc148b97fade03b1e6606785fad) Thanks
  [@segunadebayo](https://github.com/segunadebayo)! - - Replace `new ListCollection`, `new GridCollection` and
  `new PageListCollection` with `createListCollection`, `createGridCollection` and `createPageListCollection`. The class
  names are now types only.
  - Add `getSelectAllCoverage`, `selectAllValues` and `toggleSelectAll`.
  - Speed up list collections: creating one is up to 100x faster, `toString()` is cached, and filtering, `remove`,
    `moveBefore`, `moveAfter` and `getValueRange` run 3–70x faster on large lists. `filePathToTree` is about 50x faster
    for large folders.
  - Fix `moveBefore` and `moveAfter` corrupting the list when a moved value isn't in the collection.
  - Fix `Selection.canSelect` allowing disabled items.
  - Fix `GridCollection.getRows()` keeping the old layout after `columnCount` changes.
- Updated dependencies [[`4c6aa02`](https://github.com/chakra-ui/zag/commit/4c6aa02e42f6df3515731a91a7e8769c4bee6c87),
  [`3cd66e2`](https://github.com/chakra-ui/zag/commit/3cd66e2b3685b9a1353d69ce018a7c45fc0e876f),
  [`f5243b2`](https://github.com/chakra-ui/zag/commit/f5243b237c987ac391762dd0af4909a7158211d1),
  [`08bdde4`](https://github.com/chakra-ui/zag/commit/08bdde4536ec6dc148b97fade03b1e6606785fad),
  [`ac2e470`](https://github.com/chakra-ui/zag/commit/ac2e47021ce55773fd9399a18c87b6c4ff275573),
  [`3cd66e2`](https://github.com/chakra-ui/zag/commit/3cd66e2b3685b9a1353d69ce018a7c45fc0e876f),
  [`08bdde4`](https://github.com/chakra-ui/zag/commit/08bdde4536ec6dc148b97fade03b1e6606785fad),
  [`08bdde4`](https://github.com/chakra-ui/zag/commit/08bdde4536ec6dc148b97fade03b1e6606785fad),
  [`3cd66e2`](https://github.com/chakra-ui/zag/commit/3cd66e2b3685b9a1353d69ce018a7c45fc0e876f)]:
  - @zag-js/types@2.0.0-next.5
  - @zag-js/dom-query@2.0.0-next.5
  - @zag-js/collection@2.0.0-next.5
  - @zag-js/live-region@2.0.0-next.5
  - @zag-js/utils@2.0.0-next.5
  - @zag-js/core@2.0.0-next.5
  - @zag-js/dismissable@2.0.0-next.5
  - @zag-js/focus-visible@2.0.0-next.5
  - @zag-js/popper@2.0.0-next.5
  - @zag-js/anatomy@2.0.0-next.5
