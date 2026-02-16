# assets

A CLI tool to search and download free-to-use images and videos from [Pixabay](https://pixabay.com) and [Unsplash](https://unsplash.com), right from your terminal.

## Install

```bash
git clone https://github.com/hexagonstorms/asset-cli.git ~/asset-cli
ln -s ~/asset-cli/assets ~/.local/bin/assets
```

Make sure `~/.local/bin` is in your `PATH`.

### Dependencies

- `curl`
- `jq` — install with `brew install jq` or `sudo apt install jq`
- `fzf` (optional) — for interactive browsing (`brew install fzf`)

### API Keys

Copy the example env file and add your keys:

```bash
cp .env.example .env
```

- **Pixabay**: Get a free API key at [pixabay.com/api/docs](https://pixabay.com/api/docs/)
- **Unsplash**: Register an app at [unsplash.com/developers](https://unsplash.com/developers)

At least one key is required. Both are free.

## Usage

```bash
# Search for images
assets search "mountain landscape"
assets search "kids painting" --source pixabay
assets search "minimalist logo" --landscape --per-page 20

# Search for videos (Pixabay only)
assets search "ocean waves" --video

# Download by result number (from last search)
assets download 3
assets download 3 ./images/
assets download 5 --small

# Download by source and ID directly
assets download px:5942962 ./assets/
assets download un:abc123 ./hero/

# Interactive browsing (requires fzf)
assets browse "watercolor texture"

# Show asset details
assets info 3
assets info px:5942962

# Check which sources are configured
assets sources
```

### Search Options

| Flag | Description |
|------|-------------|
| `--source`, `-s` | `pixabay`, `unsplash`, or `all` (default: `all`) |
| `--type`, `-t` | `photo`, `video`, `illustration`, `vector` |
| `--video` | Shorthand for `--type video` |
| `--orientation` | `horizontal` or `vertical` |
| `--landscape` | Shorthand for horizontal |
| `--portrait` | Shorthand for vertical |
| `--page`, `-p` | Page number (default: 1) |
| `--per-page`, `-n` | Results per page (default: 10) |

### Download Options

| Flag | Description |
|------|-------------|
| `--size` | `small`, `medium`, or `large` (default: `large`) |
| `--small` | Shorthand for `--size small` |
| `--medium` | Shorthand for `--size medium` |

## How It Works

- Searches hit the official Pixabay and Unsplash APIs (no scraping)
- Results are cached locally at `~/.cache/asset-cli/last-search.json`
- `assets download <#>` references the last search results by number
- Unsplash download tracking is handled automatically per their API terms
- All assets from Pixabay and Unsplash are free for commercial use (check each platform's license for details)

## License

MIT
