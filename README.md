# config

Dotenv-based configuration helper for HTPL programs.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install config
htpl pm install config@0.1.1
```

## Usage

```html
<import src="gadgets/config/gadget.htpl" />
```

## API

- `load(path) -> number`
- `get(key, default)`
- `get_int(key, default) -> number`
- `get_bool(key, default) -> bool`
- `require(key) -> string`
- `has(key) -> bool`

## Notes from the source

config - dotenv-based configuration helper (HTPL v1.0 Phase 12).
      Self-contained: builtins only, no <import>.

      NATIVE RUNS ONLY: load() is load_dotenv(), which reads a file
      from the filesystem - and load_dotenv() refuses in the
      WASM/browser runtime ("load_dotenv() is not supported in the
      WASM runtime"). So this gadget works in `htpl run` and in tests,
      not in the browser Playground. Values come from env() after
      load(): load_dotenv() sets each key in the process environment
      (relative to the MAIN program's directory, like read_file), and
      get()/get_int()/get_bool()/require()/has() just read env().
      Keys loaded by one load() stay set for the rest of the process,
      so load each file once.

      Public API:
      - load(path) -> number
          Loads a dotenv file, returns the number of DISTINCT keys
          loaded (a duplicate key counts once; last value wins).
          Missing file is a runtime error ("file not found: <path>").
      - get(key, default) -> string (or the default, any type)
          The value of key, or default when the key is not set. An
          empty value counts as set.
      - get_int(key, default) -> number
          int() of the value, or default when the key is not set. A
          non-numeric value is a runtime error from int().
      - get_bool(key, default) -> bool
          true for "true"/"1"/"yes"/"on" (case-insensitive), false for
          "false"/"0"/"no"/"off", default when the key is not set, and
          a catchable error naming the key and value otherwise.
      - require(key) -> string
          The value of key, or a catchable error
          ("missing required config key: <key>") when it is not set.
      - has(key) -> bool
          True when the key is set (even to an empty value).

## License

MITNC-1.0. See [LICENSE](LICENSE).
