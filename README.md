# Why Scratched QR Codes Still Work

An explorable explanation for the Hack Club Explorables Challenge: scratch a real QR code, watch a real scanner keep reading it, and play with the backup maths hiding inside.

Open `index.html` in a browser, or visit the deployed link from the Hack Club submission.

## The idea

A QR code is not a picture of your message. It is your message plus backup maths.
Part of the pattern is Reed-Solomon error correction: extra blocks computed from
the data, so a scanner can rebuild missing pieces the way you can rebuild a
missing number in `3 + 5 + 4 + ? = 20`. That is why a scratched, torn, or
logo-covered QR code often still scans, until the damage passes what the backup
can rebuild.

## How to play

1. Type your own message and generate a QR code.
2. Scratch it with the brush, or punch a hole in it. A real scanner (jsQR)
   tries to decode it live after every scratch, so you see the exact moment
   it breaks.
3. Switch the backup level: L, M, Q, H rebuild roughly 7%, 15%, 25%, and 30%
   damage. Higher backup means a denser code for the same message.
4. Try the challenges: destroy 10%, then 15%, and still scan.
5. Play with the parity tiles to feel how Reed-Solomon rebuilds a missing
   block, then explore the anatomy: finder patterns, timing patterns, and
   format information.

## Tech

- Single self-contained `index.html`, no build step.
- QR generation and jsQR scanning libraries are bundled into the page, so
  generation and decoding work offline. Typography loads from Google Fonts
  with a system-font fallback.
- Plain HTML, CSS, and JavaScript. Canvas for the QR and the scratch brush.

## Disclosure

Built with AI assistance. I understand the concept it teaches (Reed-Solomon
error correction, QR backup levels, finder/timing/format patterns) and how
the page works: generate, scratch on canvas, decode live, compare damage
against the backup level. No AI-generated images or audio are used anywhere
in the explorable.

## Credits

- QR generation: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)
  by Kazuhiko Arase, MIT license. Bundled into `index.html`.
- QR scanning: [jsQR](https://github.com/cozmo/jsQR), Apache License 2.0.
  Bundled into `index.html`.
- Fonts: Bricolage Grotesque and IBM Plex Mono via Google Fonts, with
  system-font fallback.

## License

MIT, see `LICENSE`. The bundled libraries keep their own licenses above.
