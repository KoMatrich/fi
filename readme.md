# Notes from FI

Notes (mostly in Czech) from the [Faculty of Informatics of Masaryk University](https://www.fi.muni.cz/) in Brno. These notes are best available in their rendered form at [https://fi.cafour.cz/](https://fi.cafour.cz/).

## Contributing

Contributions are welcome! Please read the [Guidelines](contributing.md) first.

## Running locally

You need [Deno](https://deno.com/) 2. With Nix, `nix develop` (or `direnv allow`) provides it.

```sh
deno task serve  # http://localhost:3000, rebuilds on change
deno task build  # static site in public/
```

The build needs internet access (KaTeX fonts, dependencies on the first run).
