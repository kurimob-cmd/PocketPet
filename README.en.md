# PocketPet

A virtual pet that lives in your browser. Warm the egg, hatch it, and raise it with meals, snacks, games, baths and sleep.
Connect with other people's pets via QR codes to play together or breed.

▶ Play: https://kurimob-cmd.github.io/PocketPet/

## Features

- No sign-up, free. Data stays on your device (localStorage)
- Soft plush-textured character sprites (bird / bear / cat / rabbit × baby / child / adult, plus the egg — 13 images embedded in the single HTML file). Lineage color (mochi / yume / hoshi / ame), pattern and accessory come from genes. 16 species, recorded in an encyclopedia as you meet them
- Growth stages: Egg → Baby → Child → Adult (real time)
- Care actions: meal, snack, play (star-catch game), bath, sleep, medicine
- Meals and snacks are bought with stars earned in CalcMaster and KanjiMaster. High scores unlock higher-rank food, and evolution conditions are a secret — feed it well and watch
- Raise up to 3 pets at once
- Japanese / English toggle

## Connect (QR codes)

The Connect button shows your pet's QR code.
Scan a friend's QR code with the camera, or paste their code, and their pet comes to visit:

- **Play together**: boosts mood, recorded in your friends list
- **Breed**: two adults produce an egg. The child inherits genes from both parents, with occasional mutations

Codes can also be shared on X and elsewhere.

## Tech

A single `index.html`. QR generation uses
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT License, © Kazuhiko Arase), bundled inline.
QR scanning uses the browser BarcodeDetector API where available (paste fallback otherwise).

[日本語README](README.md)

## More apps by the author

- [CalcMaster](https://kurimob-cmd.github.io/CalcMaster/) — arithmetic game (its stars buy pet food)
- [KanjiMaster](https://kurimob-cmd.github.io/KanjiMaster/) — kanji game with spaced repetition (its stars buy pet food)
- [Koehen Master](https://kurimob-cmd.github.io/VoiceChanger/) — record 3 seconds, change your voice, share it as a voice link
- [Cooking Process Timer](https://kurimob-cmd.github.io/Timer/) — per-step heat notes and timers

note: https://note.com/lucid_heron654 / Zenn: https://zenn.dev/kuri_cmd / X: https://x.com/NipponTimePrtcl
