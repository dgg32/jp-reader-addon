# Changelog

## Unreleased

Collected here until the next version bump; that release takes them under its own heading.

- A lookup no longer fails now and then with "502: Bad Gateway": the server keeps idle connections open longer than
  Home Assistant reuses them, and the page retries the rare one left.
- iPhone Home Screen: back from the background, the reader works again without switching panels. When Home
  Assistant refuses the old session (401), the page asks HA for a new one itself, or waits up to ~75 s for HA to
  renew it ("Reconnecting to Home Assistant…").
- Reopening or reloading a text is about 20× faster: the server keeps what it analyzed (up to ~32 MB).
- Furigana and lookups: 曲って after の is 曲(きょく) + って; あらぬ, いらぬ open their adjectives; やってきた opens
  やって来る; セリちゃんと is ちゃん + と; の後に reads あと; かもしれない, つまらない, たまらない open their own entries.
- Backups: the sentences you read (kept as test material in /data/read_sentences.txt) are left out of HA
  backups, like the speech cache.
- Furigana: kanji numbers with units are read as one number. 百十歳 is ひゃくじゅっさい (was 百 + 十歳 とおさい),
  百十八歳 ひゃくじゅうはっさい, 八十二歳 splits as 八十二 + 歳, 一千万 いっせんまん.
- Furigana: a counter before いる is no longer read as 率いる (三匹いる was 三 + ひきいる; now さんびき + いる), nor a
  suffix before として as another word (食事用として, 思い出料としては).
- Furigana: 分間 after a number takes the minute's sound: 十分間 じゅっぷんかん, 三分間 さんぷんかん.
- iPhone: pulling the page down past its top no longer reveals the hidden top bar.
- The chat has its own × to close it: on a phone it covers the text, and the top bar with its Chat button may be
  hidden.
- Clearing the text shows the top bar again, so its Paste button is in reach.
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
- Distraction-free reading: the top bar stays hidden while reading, and scrolling up no longer brings it back. A
  tap at the top edge of the screen (or Escape) shows it; scrolling down or tapping a word hides it again, and it
  hides whenever a text has loaded. On a computer, the pointer at the window's top edge shows it only until the
  pointer moves back down into the text. The editor and the empty page keep it.
- The translated sentences' highlight goes when the translation closes in any way (a tap elsewhere, a scroll), not
  only with × or Escape.
- Reopened after a while (an iPhone Home Screen app back from the background), the first lookup no longer fails
  with "401: Unauthorized": the page waits a few seconds for Home Assistant to renew its ingress session and tries again.

## 1.7.1

- First release from the add-on repository: Home Assistant downloads a ready-built image instead of building one
  on the device, and offers new versions as updates.
