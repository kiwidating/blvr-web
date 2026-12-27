<!-- Generated from private documentation source. Do not edit directly. Source SHA256: b6bcee52bd59cf4fc8f2cc2b68a1e1c2a26d923983d85e0f1c3dd39dc18d6cea -->

# Blvr website

Static Astro splash page for [Blvr](https://info.blvr.app). Open the dating app at [blvr.app](https://blvr.app), or [join its waitlist](https://blvr.app/signin/waitlist).

## Assets

The decorative portrait is a generated image of a fictional person. It does not show a Blvr member. Fredoka and Nunito are self-hosted under their SIL Open Font Licenses, included in `public/fonts/`.

## Development

Development setup requires Mise and host Python 3.11 or newer on Unix, or Python 3.13 or newer on Windows, before `mise run setup`. These prerequisites apply to local development.

Run `mise run setup` once to prepare the pinned tools and frozen dependencies. `mise run check` type-checks, builds and verifies the static output; `mise run test` verifies an existing build. `mise run dev` starts the foreground development server; stop it with Ctrl-C. Build and test tasks require prepared tools and do not install dependencies.
