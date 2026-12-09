# insomnia-plugin-jsonc

Write comments and trailing commas in your JSON request bodies. They are stripped before the request is sent.

- **The original**: published on npm in January 2022, before the other JSON comments plugins for Insomnia.
- **The fastest**: 3 to 10 times faster than [`strip-json-comments`](https://github.com/sindresorhus/strip-json-comments), and up to 20 times faster on large bodies than the regular expression other plugins use. See [`bench/`](bench/README.md).
- **Unbreakable**: handles the cases other implementations get wrong, such as a string ending with an escaped backslash (`"C:\\dir\\"`) or a line comment ended by a lone `\r`. Strings are never altered, empty and malformed bodies never make it throw, and the body is scanned in linear time, even on malformed input. No runtime dependencies, no network access.

## Example

What you write in Insomnia:

<!-- prettier-ignore -->
```jsonc
{
  "page": 1, // current page
  /* "debug": true, */
  "url": "https://example.com", // `//` inside strings is kept
  "tags": ["a", "b",],
}
```

What the server receives:

```json
{
  "page": 1,

  "url": "https://example.com",
  "tags": ["a", "b"]
}
```

## Installation

### Plugin Hub

Install from the [Insomnia Plugin Hub](https://insomnia.rest/plugins/insomnia-plugin-jsonc).

### From Insomnia

1. Open Preferences (Ctrl + , | Cmd + ,)
2. Go to the Plugins tab
3. Enter `insomnia-plugin-jsonc` and click Install Plugin

### Manually

Copy this folder into the Insomnia plugins directory:

- Windows: `%APPDATA%\Insomnia\plugins\`
- macOS: `~/Library/Application Support/Insomnia/plugins/`
- Linux: `~/.config/Insomnia/plugins/`

## What is stripped

- Line comments: `// ...` up to the end of the line
- Block comments: `/* ... */`, which can span several lines
- Trailing commas before `]` or `}`, even with a comment in between

Content inside strings is never touched, so `"https://example.com"` or `"a /* b */"` stay as they are.

The plugin only applies to JSON bodies: `application/json`, with or without parameters (`application/json; charset=utf-8`), and `+json` types (`application/vnd.api+json`). Other bodies are sent unchanged.

## Limitations

- Whitespace around a removed comment is kept, so the sent body may contain extra spaces or blank lines.
- The result is not validated: invalid JSON is sent as is, and the server reports the error.

## How it works

A request hook scans the body once, character by character, jumping over strings and comments. It removes comments and trailing commas, and copies the rest as is: the body is not parsed and serialized again, so its formatting is preserved. A body with nothing to strip is returned untouched.

See [`bench/`](bench/README.md) for a comparison with a regular expression, another scanner and [`strip-json-comments`](https://github.com/sindresorhus/strip-json-comments).

## Development

```sh
npm ci
npm test
npm run lint          # check JavaScript with Oxlint
npm run format        # format files in place with Oxfmt
npm run format:check  # check formatting without writing
```

Oxlint and Oxfmt require Node 20.19+ on the Node 20 line, or Node 22.12 and later. Both are development dependencies.
Oxlint is pinned to 1.94.0 for compatibility with Linux x64 CPUs that lack AVX.

## License

MIT
