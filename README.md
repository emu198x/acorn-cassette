# acorn-cassette

The Kansas City tape waveform and demodulator that the Acorn Atom, Electron
and BBC Micro share, as a Rust crate you can use on its own. UEF and CSW
support are included.

| Crate | Registry |
|---|---|
| [`emu198x-common-acorn-cassette`](https://github.com/emu198x/acorn-cassette/tree/main/crates/emu198x-common-acorn-cassette) | [crates.io](https://crates.io/crates/emu198x-common-acorn-cassette) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Acorn Atom, Electron and BBC Micro
repositories use it.

## What it models

This crate is not a chip. It is the tape signal path that several Acorn
machines have in common, and it knows nothing about the rest of the machine.

- **The waveform.** `TapePulse` is a clock-neutral description of the tape,
  in nanoseconds. A tape reader produces it and each machine samples it at its
  own clock.
- **The 1200-baud demodulator.** `CassetteReceiver` turns the waveform back
  into serial bytes and carrier edges, as the BBC Micro and Electron ULAs do
  for `LOAD`. It frames each byte as a start bit, eight data bits least
  significant first, and a stop bit. The machine advances it in machine time
  and wires the bytes and carrier edges to its own register and interrupt.
- **The Atom's `SAVE`.** `demodulate_blocks` recovers data blocks from a
  300-baud waveform, ready to be written as a UEF.
- **UEF** (the `uef` feature). `parse` reads a raw or gzip-compressed UEF
  into the waveform. `encode_blocks` and `encode_cuts_bits` write one. The
  container layout comes from the `format198x-acorn-uef` crate.
- **CSW.** `csw::to_pulses` converts a CSW recording to the waveform.

The crate has no silicon revisions to cover. It does not distinguish between
Acorn machines, and does not say whether their tape circuits differ. I have
not checked.

## Using it

```rust
use emu198x_common_acorn_cassette::uef;
use emu198x_common_acorn_cassette::{CassetteEvent, CassetteReceiver};

// Needs the `uef` feature.
let image = std::fs::read("tape.uef").expect("a UEF file");
let tape = uef::parse(&image).expect("a valid UEF");

let mut receiver = CassetteReceiver::new();
receiver.load(tape.pulses);

let mut bytes = Vec::new();
while !receiver.finished() {
    // Advance by 10 ms of machine time and collect what the tape produced.
    receiver.advance(10_000_000, &mut |event| {
        if let CassetteEvent::ByteReady(byte) = event {
            bytes.push(byte);
        }
    });
}
```

The [API documentation](https://docs.rs/emu198x-common-acorn-cassette) is on
docs.rs.

## How it is checked

Each row is a group of tests in
[`src/`](https://github.com/emu198x/acorn-cassette/tree/main/crates/emu198x-common-acorn-cassette/src)
or
[`tests/`](https://github.com/emu198x/acorn-cassette/tree/main/crates/emu198x-common-acorn-cassette/tests).
The unit tests do not name a source for what they assert.

| Area | Checked against |
|---|---|
| Receiver framing, carrier detection and gaps | The tests' own constructed waveforms. No source is named |
| UEF parsing, baud changes, gaps, gzip, truncation | Constructed UEF images. The module documentation says the parser is ported from MAME's `uef_cas.cpp` |
| UEF writing and the Atom's `SAVE` round trip | The crate's own parser and demodulator. A saved program loads back |
| CSW conversion | Constructed recordings. No source is named |
| A real tape | One test reads `Welcome_B.uef` from the vendored b-em, runs it through the receiver and expects a CFS sync byte, `0x2A`, and a file name. It is `#[ignore]`d and needs the 198x umbrella checkout |

No test here compares the crate with a recording from a real cassette
recorder.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aacorn-cassette),
where this crate's issues carry the `chip:acorn-cassette` label. This list
was last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

These are places where I don't know that the crate is right.

- **Negative stop-bit counts in UEF.** A defined-format data block (chunk
  `&0104`) can carry a negative stop-bit count, which adds an extra short
  high-tone cycle. The parser approximates it by the count's magnitude.
- **Chunks it does not synthesise.** The parser records the IDs of chunks it
  skips in `skipped_chunks` and carries on. The source says they are
  "metadata, or not yet modelled" and does not say which.
- **How a long silence is read from CSW.** A hold at least as long as a full
  1200 Hz cycle falls outside both nominal tones. The source keeps its level
  and duration and breaks the cycle pairing. It records no source for that
  choice.

## Not modelled

- **TIBET tapes.** There is no parser for them. The issue says to treat that
  as distinct from CSW and working UEF.
  ([emu198x#1194](https://github.com/emu198x/emu198x/issues/1194))

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Acorn model, include the tape image or the
program that failed to load, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/acorn-cassette/blob/main/crates/emu198x-common-acorn-cassette/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
