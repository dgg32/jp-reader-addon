# Changelog

## Unreleased

Collected here until the next version bump; that release takes them under its own heading.

- Furigana: kanji numbers with units are read as one number. 百十歳 is ひゃくじゅっさい (was 百 + 十歳 とおさい),
  百十八歳 ひゃくじゅうはっさい, 八十二歳 splits as 八十二 + 歳, 一千万 いっせんまん.
- Furigana: 自分ち is 自分(じぶん) + ち ("my place"), no longer 自(じ) + 分ち(わかち).
- Dictionary popup: the "|" between glosses is bold, in the accent colour and more widely spaced, so multi-word
  glosses ("it's different when ... but | it's not so bad when ... but") read as separate.
- Top bar: fully see-through; its buttons keep their pills, and the title and status sit on lighter frosted pills
  without an outline. Solid with "Reduce transparency" on.
- Top bar: the 読む title fades 5 seconds after the page opens, and the status 5 seconds after it last changed
  (work in progress, "…", stays until it ends).
- 译 in the dictionary popup opens the translation where the popup was, no longer at the bottom of the screen.
- iPhone/iPad: Add to Home Screen opens the reader as a web app of its own (no Safari bars), with a 読 icon; the
  bar, text, chat and popups keep clear of the notch and the home indicator.

## 1.7.1

- First release from the add-on repository: Home Assistant downloads a ready-built image instead of building one
  on the device, and offers new versions as updates.
