# plsync
Synchronize your YouTube & YouTube Music playlists with local folders without redownloading existing tracks using yt-dlp
* Detects existing tracks using the 'purl' metadata tag, which is populated with the URL by yt-dlp by default.
* Only the video ID is used to make YouTube and YouTube music links work together

## Install
This program requires Python 3 and pip. All required dependencies are managed by pip
```bash
pip3 install -U tinytag yt-dlp yt-dlp-ejs deno
```

Optionally, install rsgain for volume normalization across tracks.

* Ubuntu: 
```bash
apt install rsgain
```
* Windows:
* * rsgain can be installed using Scoop or by downloading the executable from rsgain's [GitHub](https://github.com/complexlogic/rsgain) and adding it to your Path as described in the [Installation](https://github.com/complexlogic/rsgain#installation) section

## Usage
### If things break:
#### Keep yt-dlp updated
If errors occur while downloading, first make sure all dependencies are updated by runnning the pip install command above, yt-dlp updates often fix some issues with downloading.

#### Use cookies
YouTube trusts requests with valid cookies more, but if done incorrectly this could put your account at risk of being banned. Best practice seems to be using the private browsing method at [Exporting YouTube Cookies (yt-dlp wiki)](https://github.com/yt-dlp/yt-dlp/wiki/Extractors#exporting-youtube-cookies), and exporting the cookies using extensions reccomended by [How do I pass cookies to yt-dlp (yt-dlp FAQ)](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#how-do-i-pass-cookies-to-yt-dlp).

Save the cookies file to `~/.config/plsync/cookies.txt` (default) or to the cookies path specified in your config.

### Examples
Download all playlists defined in the config file
```bash
python3 plsync
```

Download a playlist or track into the working directory
```bash
python3 plsync [URL]
```

Create the default config file at `~/.config/plsync/config.json`, or use a custom path for use with `--config` or `-c`
```bash
python3 plsync --wconf
```

### Command Line Options
* `-h, --help`: Show a help message
* `-c, --config CONFIG`: Specify a config file (default: `"~/.config/plsync/config.json"`)
* `-w, --wconf [WCONF]`: Create a default config file at the given path (default: `"~/.config/plsync/config.json"`).
* `-y, --yes`: Skip the "Continue with download?" prompt.
* `-a, --ask`: Force the "Continue with download?" prompt.

## Config
plsync looks for a config file at `~/.config/plsync/config.json` (within your home directory) unless passed `-c` or `--config` arguments.

See [config.json](config.json) for the default configuration, including

* Ask before downloading (default: `true`): set to `false` to skip the prompt before downloading tracks.
* Cookies path (default: `"~/.config/plsync/cookies.txt"`): Path to your cookies.txt file for youtube cookies.
* Filename format (default: `"%(artist,channel|Unknown)s - %(track,title|Unknown)s.%(ext)s"`): Format for downloaded tracks. See [OUTPUT TEMPLATE (yt-dlp README)](https://github.com/yt-dlp/yt-dlp#output-template).
* Normalize volume (default: `true`): Use rsgain to normalize the volume of all tracks downloaded in this run by setting the ReplayGain MP3 tag.
* yt-dlp quiet (default: `true`): Reduce output of yt-dlp (and rsgain) to one line of output per track.
* Playlists: A list of playlist objects each containing a path and list of urls.
* * Path (example: `~/Music/Tracks`): The folder all tracks in the playlist will be downloaded to.
* * Urls (example: `["https://music.youtube.com/watch?v=dQw4w9WgXcQ"]`): A list of quoted, comma-separated urls to download into the given path. Individual videos/tracks and playlists are supported.


## Dependencies:
* `tinytag` - Read metadata on existing tracks
* `yt-dlp` - Get playlist information and download tracks
* `yt-dlp-ejs, deno` - Solve JS challenges required by YouTube
* `rsgain` (optional) - Automatically adjust ReplayGain metadata for a more consistent volume across tracks
