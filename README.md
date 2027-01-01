# LumierTV Player for Samsung TV

![LumierTV Player](images/preview.png)

A fast, dark IPTV player for Samsung Smart TVs, made for the remote control. You add **your own**
playlists; the app plays them.

> **LumierTV Player comes with no channels, playlists or content of any kind.** You need a playlist
> from a provider whose content you are allowed to watch.

**[Download the newest version](https://github.com/lumiertv-dev/lumiertv-tizen/releases/latest)** ·
[What's new](CHANGELOG.md) · [Licence](LICENSE)

## What it does

* **Playlists** by M3U / M3U8 link or Xtream Codes login, several at once. Type them on the TV, on your
  phone (scan a QR code), or manage them all on our website with your phone or computer.
* **Live TV** with a TV guide or a channel list, small picture, quick channel changes, favourites and search.
* **TV guide** from your provider (XMLTV), with programme details, now and next.
* **Catch-up** for channels that offer it.
* **Movies and series** with posters, descriptions, cast and trailers, continue watching, next episode, sorting and
  search by title, actor or director.
* **Sound and subtitles**: choose tracks, find subtitles online (OpenSubtitles.com), shift their timing and
  change their look.
* **Parental control** with a PIN, five colour themes, very large playlists.

| Live TV | Movies | Themes |
| --- | --- | --- |
| ![Live TV with the guide](images/live-tv.png) | ![Movies](images/movies.png) | ![Colour themes](images/themes.png) |

*The pictures show made-up test channels and movies.*

## Which TVs

Samsung Smart TVs **from 2017 on** (Tizen 3.0 and newer). TVs from 2016 and older can't run it.

The app is tested on Samsung's TV emulators for the 2024, 2025 and 2026 models and used on a real 2020 TV. If something
doesn't work on your TV, please [open an issue](https://github.com/lumiertv-dev/lumiertv-tizen/issues) and name
the TV's model and year.

## Install it

The app is not in Samsung's app store. It is in the catalogue of
[Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung), a free program for Windows, macOS, Linux,
Android and iPhone. You need a Samsung account; the TV and the computer or phone must be in the same home
network.

### Step 1: switch on Developer Mode on the TV (once)

1. On the TV, press **Home** and open **Apps**. On 2026 models (Tizen 10), scroll down to **App Settings**.
2. Type **12345** with the number keys, or with the on-screen number pad (the "123" button). A small window
   opens.
3. Switch **Developer mode** on.
4. At **Host PC IP**, type the address of the computer or phone you install from. Apps2Samsung shows this
   address in its own guide.
5. Press **OK** and restart the TV: hold the power button until the logo shows, or unplug the TV for
   30 seconds. Standby is not enough.

If something is different on your TV, see
[Apps2Samsung's questions and answers](https://github.com/Apps2Samsung/Apps2Samsung/wiki/FAQ).

### Step 2: install LumierTV Player

1. Install and open [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung#get-it) on your computer or
   phone and pick your TV on the **Install** tab.
2. Find **LumierTV Player** in the list of apps and install it.
3. The first time, sign in to your Samsung account when it asks. It makes a certificate that allows the app
   on your TV.
4. Open LumierTV Player on the TV and add your playlist.

**Or with the file:** download **LumierTVPlayer-….wgt** from the
[newest release](https://github.com/lumiertv-dev/lumiertv-tizen/releases/latest), press **Install a file…** in
Apps2Samsung and choose it. A new version is here first; the catalogue follows some hours later.

### Step 3, if you like: install and update on the TV itself

[TV-Store](https://github.com/Apps2Samsung/TV-Store) is Apps2Samsung's store on the TV. After setting it up
once, you install and update apps with the remote control, without a computer or phone.

1. In Apps2Samsung (3.0 or newer), on the **same computer or phone** as in step 2, install **TV-Store** on
   your TV.
2. Still there, pick the TV, open **TV-Store** and press **Arm TV-Store**. This copies your signing
   certificates to the TV, so that it can install apps by itself.
3. On the TV, open the Developer Mode window again (step 1) and change **Host PC IP** to the TV's own
   address. TV-Store shows it. Restart the TV as in step 1.
4. Open **TV-Store** on the TV. Pick an app and press **OK** to install it.

From then on the TV takes apps from TV-Store. To use Apps2Samsung on your computer or phone again, switch on
**Connect from Apps2Samsung** in TV-Store's settings, or change **Host PC IP** back and restart the TV.

## Updates

The app tells you when there is a newer version. Install it over the old one; your playlists, favourites and
settings stay.

* **On the TV:** open **TV-Store**, pick LumierTV Player and update it. This way is new: if it doesn't work on
  your TV, use the next one.
* **With a computer or phone:** open Apps2Samsung, pick your TV and install LumierTV Player again, from the list
  or with the newest file.

If the new version isn't in the list yet, try again some hours later or use the file.

**So that you don't lose your playlists:**

* **Never remove the old version first.** Removing the app also deletes its playlists and settings. If
  TV-Store or Apps2Samsung offers to remove it, choose **no**.
* **Use the same computer or phone as the first time** (or move its certificate to the new one with
  Apps2Samsung's backup). With another certificate the TV refuses the update. For TV-Store this means: press
  **Arm TV-Store** on the computer or phone that installed LumierTV Player.

## Remote control

| Where | Keys |
| --- | --- |
| Everywhere | Arrows and OK · Return goes back · Return on the menu closes the app |
| Live TV | OK: small picture, OK again: full screen · hold OK: channel menu |
| Watching a channel | Up / Down or CH: change channel · Left: channel list · Right: TV guide · OK: information · hold OK: picture size, favourite |
| Watching a movie | OK: pause · Left / Right: jump · Down: sound, subtitles, picture size |

## Privacy

* Your passwords and links are stored encrypted on your TV.
* The app has no ads of its own, no accounts and no usage statistics.
* It connects to your provider; to TMDB for movie information; to OpenSubtitles.com when you look for
  subtitles; to GitHub at every start to look for a newer version; and to its phone setup service only while you
  use "Use my phone" or "Send to support" (both end-to-end encrypted).
* Playlists on our website: once you have opened **Add playlist**, the app keeps an encrypted list of your playlists'
  names and types online and looks there for your changes. Logins never appear in that list. A login or link you type on the website is
  encrypted in your browser, only your TV can read it, and it is deleted online when the TV has picked it up. Keep the
  device key to yourself: whoever has it can change your playlists. **New key** locks everyone else out.
* Trailers are played by YouTube's own player (it may show adverts), and YouTube is contacted only when you press
  **Trailer**. By watching one you agree to [YouTube's Terms of Service](https://www.youtube.com/t/terms); see also
  [Google's privacy policy](https://policies.google.com/privacy).

## Good to know

* If a channel looks squeezed or stretched, hold **OK** while watching it and choose another picture size. The app
  remembers it for that channel.

* Samsung TVs can't play some sound formats (for example DTS on many models). If a movie has no sound, try
  another sound track with the Down key.
* Trailers may not play on every TV, especially older ones. The movies and series themselves are not affected.
* The TV stops apps in the background, so playlists and the TV guide are updated while the app is open.

## Credits and licence

This product uses the TMDB API but is not endorsed or certified by TMDB. Subtitles are provided by
OpenSubtitles.com.

LumierTV Player is free and closed source. You may use it and pass on the unmodified `.wgt` file, also in app
catalogues; see [LICENSE](LICENSE). Samsung and Tizen are trademarks of their owners; this app is not made
or endorsed by Samsung.
