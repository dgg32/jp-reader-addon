# Changelog

## 1.9.3

- おでこ, かわいがって, めんどくさがって, いたがる and other がる words in kana are one word each, with their own entry.
- さびしがりだ and 寂しがりな: だ and な are no longer part of the word. 嫌がらせ opens the noun only; 嫌がらせた is the verb.
- 少しの間 reads あいだ, not ま.
- ぴょくぴょく and other repeated kana words the dictionary lacks are one word; the popup shows similar words (ぴょこぴょこ)
  and says that they are only similar.
- Analysis takes about 11 % less processor time when readings are pinned, 3.5 % less without.
- Mac: Books to Reader no longer adds 〓 for a picture or a paragraph of the page before, and sends the two pages of a
  vertical book in reading order. Rebuild the app to get this (see the README).

## 1.9.2

- 説明して was read ときあかして; also 代物 (しろもの), 男手 (おとこで) and 額の汗 (ひたい).
- にとって, ちょっとした, あいかわらず, ふたつ, ありうる and a few more are one word each, with their own entry.
- Adding pages: two pages sent at once to an empty reader both arrive, and no text is lost when the server does not
  answer or its answer breaks off. A paragraph that starts with 抜粋 no longer cuts off the rest of a pasted text.
- The server starts about 0.2 s sooner and no longer pauses for 0.1 s now and then to clean up memory.

## 1.9.1

- あいまって in kana is one word (相まって, "combined with"), not あい + まって.
- Mac: Books to Reader has an icon, and appears in the Dock with a dot while it runs. macOS asks for its permissions
  again after the app is rebuilt.

## 1.9.0

- Mac: a page open in Apple Books can be added below the text with one hotkey (⌃⌥⌘V), without selecting or copying. It
  needs the small menu bar app in `tools/` of the repository (see the README). Pasting with ⌘V still replaces the text.
- Adding a page keeps the text, readings and chat already there. A page sent twice, and a paragraph that runs over a
  page turn, appear once.

## 1.8.6

- After an update the iPhone app could go on using an old script with the new stylesheet; with 1.8.5 that hid the furigana
  of a highlighted sentence. The page now always loads files of one version.

## 1.8.5

- iPhone and iPad: a selection can be dragged back over a word with furigana at the start of a line (毎日, 大型); it used
  to stop after the word unless the finger was exactly on the kanji.

## 1.8.4

- Words such as アレ, ハメる, クズカゴ and 連ちゃん opened an empty popup; they now open their dictionary entry.
- The popup lists each entry once: a kana word such as かける repeated the same senses for every kanji spelling (掛ける,
  懸ける). The spellings are still under "forms".
- おりしも (折しも, "just then") is one word; it was cut as おりし + も and opened "loom".
- A damaged file of pinned readings is kept aside (`pinned_readings.<time>.bad`) instead of being overwritten by the next pin.

## 1.8.3

- Pinning a name in the middle of a long text keeps your place; the page used to jump away from the word.
- Furigana: no kanji is left bare. One that no dictionary reads alone (胆摘) shows its usual reading in compounds, marked
  as a guess, and 目をつむる, 誰もかも and the like show theirs.
- Furigana: a noun right after another is voiced: 銀座通り どおり, 犬小屋作り づくり, ２０％引き びき, 混雑振り ぶり,
  奨励賞止まり どまり (三通り stays とおり).
- Furigana: 道を行った is いった (柔道を行った stays おこなった), 木の下 きのした, 貴女 あなた, 階 かい, 梁 はり, お父上 ちちうえ.
- Names with 髙 and 𠮷 (髙橋, 𠮷野) are read and looked up like 高 and 吉; rare kanji such as 𩸽 can be tapped.
- Words cut in the wrong place: カトリック教徒となった (was 徒となる), ほうれん草の根, 内緒話してる, 奏で続ける.

## 1.8.2

- The AI reading check starts with the words on screen, so the furigana you are reading settles sooner; the paragraphs
  further down follow.
- The AI is no longer asked about people's names, which it could only guess: pin the reading the book gives
  (**Use** in the popup's Names section). Words that can also be a name (円) are still checked.
- The page starts faster, most of all through Home Assistant: its scripts load together, and the text no longer waits
  for the settings.
- Read aloud speaks a name as its furigana shows it.
- Numbers (三十二) are no longer sent to the AI with people's names as choices.

## 1.8.1

- この/その/あの, ご and お no longer swallow the next word as another word that sounds alike: この五月 (not この期),
  その紙 (not その上), その法案, ご心配, お着き.
- Furigana: ひと箱 はこ (not ばこ), 25万分の1 shows いち over the 1, 頃 after a noun is ごろ (先週頃, 夕方頃).
- Furigana: 年下 after a number is ねんした (5年下), no longer としした.
- The AI reading check asks only about words that are likely to be misread, so its requests are shorter.
- Under the hood: one-word fixes are a table with a tested example each, and the page's words are changed in one place.

## 1.8.0

- Dictionary popup: a taru-adjective before a noun is one word. 泰然たる opens 泰然 ("calm, composed") marked
  "attributive (-taru)", no longer the たる of 教師たる者 ("one who is a teacher"). The same goes for 堂々たる,
  確固たる, 断固たる and the like.
- 様子を見に行く / 様子を見に来る ("go and see how someone is") no longer open the idiom 様子を見る ("wait and see").
- Furigana and lookups: そうはいっても and 〜にはいってある are は + 言って, no longer はいる; はいってください is
  入って, not はい ("yes") + って.
- お-words in kana open their own entries: おつり お釣り, おかえりなさい(ませ) お帰りなさい, おいでです お出で.
- ずらかろう opens ずらかる, no longer the suffix づらい.
- The popup's reading follows the furigana: 描けます shows か in both, no longer えが in the popup.
- Furigana: 頃 after a number or a time is ごろ (１１時頃, １８３０年頃), and 年頃 (としごろ, "age") no longer
  swallows it. 沿い after a noun is ぞい (メインストリート沿い).
- Furigana: 七五三 is しちごさん and 三三五五 さんさんごご, no longer read as numbers. 夜間狩り is 夜間 + 狩り, no
  longer the compound やかんがり.
- Kana words join into their dictionary entries: いじわる 意地悪, ねじまわし, まゆつばもの, とてつもない,
  あてもなく, ですらない (ですら, not 擦る), かもしれない after いい (not the interjection いいか).
- 嫌気がさして, 魔がさして, 日がさしてきた open their さす expressions, no longer the adverb さして;
  うつらうつらとしている is と + している, not として.
- 削らされた and other short causative-passives open their verb (削る).
- Keyboard: B translates the sentence in the open popup (was T).
- Under the hood: the analysis is split into smaller modules, and each rule can be counted and switched off to
  measure what it changes.

## 1.7.2

- The add-on's Log shows the commit it was built from, and its image is tagged with it (sha-…).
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
