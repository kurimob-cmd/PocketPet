# PocketPet

A virtual pet that lives in your browser. Warm the egg, hatch it, and raise it with meals, snacks, games, baths and sleep.
Connect with other people's pets via QR codes to play together or breed.

▶ Play: https://kurimob-cmd.github.io/PocketPet/

## Features

- No sign-up, free. Data stays on your device (localStorage)
- Appearance determined by genes (body, color, pattern, ears, eyes, mouth, cheeks, tail)
- Growth stages: Egg → Baby → Child → Adult (real time)
- Care actions: meal, snack, play (left/right guessing game), bath, sleep, medicine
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
