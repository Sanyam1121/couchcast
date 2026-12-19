# Couchcast

Watch movies together with friends. One person hosts and plays a movie file from their computer; friends join with a room code or invite link and watch in sync. Video and voice go peer-to-peer (WebRTC via PeerJS), so there is no server to run and nothing to pay for.

**Live:** https://sanyam1121.github.io/couchcast/

## Features
- **Two ways to watch**: *Stream to friends* (the host's browser sends the movie) or *Everyone has the file* (each friend opens their own copy; only play/pause/seek is shared, full quality, almost no bandwidth).
- **Voice chat** with hold-to-talk (button, or hold **T**) or open mic. The movie dips automatically while anyone talks, and the speaker's name shows on screen.
- **Movie sound done right**: 5.1 surround is folded into stereo with the dialogue (centre) channel kept, plus a *Clearer dialogue* option. Friends get stereo high-bitrate sound.
- **Per-friend sound**: each friend can turn on clearer dialogue and add a sound delay if voices arrive before the picture.
- **TV mode**: full-screen layout with big controls for TV browsers and remotes (OK = play/pause, arrows = skip and volume, Back = exit). Smart-TV browsers switch to it automatically. The cast button explains casting a tab or opening Couchcast on the TV.
- **Room controls**: password for new people, lock the room, remove someone, hand host to a friend. If the host leaves or closes the tab, the longest-present friend takes over and the night carries on.
- **Queue and resume**: pick several files to make a queue; the next one starts with a countdown. Couchcast remembers where each movie was stopped and offers to resume. In *Everyone has the file* mode friends can pick a whole folder of episodes and their copy switches automatically.
- **Watch anything**: share a browser tab or your screen, or paste a YouTube or direct video link and everyone plays it in step on their own device.
- **Camera bubbles**: optional small webcams on the screen; each person can hide them.
- **Ready check**: the host asks "ready?", then everyone gets a 3-2-1 countdown.
- **Vote on what's next**: friends suggest titles and vote; the next movie in the queue is the most-voted one.
- **Bigger groups**: the host sends the stream straight to a few friends (you choose how many) and friends with good internet pass it on to the rest. Quality drops on its own for a friend whose connection struggles, instead of stuttering.
- **Same-file check**: in *Everyone has the file* mode, Couchcast checks each friend picked the same file as the host and flags a different version.
- **Subtitle finder**: search by movie name (one-click with a free OpenSubtitles key saved on your device, otherwise links to subtitle sites); .zip subtitle files work too.
- **Movie nights**: plan a time, share an invite with a live countdown and calendar buttons; friends' pages join on their own when the host opens the room.
- **Connection check**: "Test my connection" on the start page tells a friend before movie night whether direct connections work, whether the relay works, and roughly how fast their internet is.
- **Permanent room link**: tick "Use my permanent room link" and your room has the same code every time, so friends can bookmark it.
- **Phone remote**: "Phone remote" shows a QR code; scan it and your phone controls that screen (play, pause, skip, volume, subtitles, reactions).
- **Fullscreen chat & picture-in-picture**: messages float over the movie in fullscreen and you can type there (Enter or the chat button); the PiP button pops the movie out into a small window.
- **Best moments**: the scenes that got the most reactions are listed with a Jump button.
- **Skip intro & credits**: mark them once per series; everyone with control gets Skip intro / Next episode on every episode.
- **Watchlist**: titles friends add are kept on the host's device between movie nights and feed the vote.
- **Hindi and Punjabi**: switch the language from the header.
- **Chat, reactions, subtitles** (.srt/.vtt shown to everyone), invite links, connection stats.
- **Install as an app** on phones and computers (Install button in the header; on iPhone: Share → Add to Home Screen).
- **Host from an Android phone** — open the site on the phone and host. Quality drops to 8 Mbps / 30 fps and two direct friends, so the phone stays cool. Keep Couchcast on screen while hosting. iPhones can't stream a file, so they switch to "everyone plays their own copy" mode.
- **Wait for everyone** — if a friend's video freezes or they drop out, the movie pauses for everybody and starts again once they're back. The host can press **Keep going**. Leaving on purpose doesn't pause. Turn it off in the host box.
- **Laser pointer** — press 🔦 (or **L**) and tap the movie to show everyone a dot in your colour.
- **Avatars and colours** — pick an emoji and a name colour on the start page; they show in chat, the people list and talk labels.
- **Soundboard** — press 🔊 under the player for six short sounds everyone hears (drumroll, ba-dum-tss, applause, air horn, sad trombone, boing). Anyone can turn the sounds off or lower them just for themselves. The sounds are made in the browser, never go into the movie stream, and can be played once every 1.5 seconds.
- **Movie roulette** — press **🎡 Spin the wheel** under *Up next & watchlist*. A wheel of everything on the list spins on everyone's screen, with ticking sounds, and lands on tonight's movie. The host can play it right away if it's in the queue.
- **Spoiler shield** — press 🙈 before sending, wrap words in `||double bars||`, or start a message with "spoiler", and it stays blurred until each person taps it. On the TV and fullscreen chat it only shows "🙈 spoiler".
- **Couch seats** — a sofa under the player shows everyone's avatar. Everyone gets a seat when they join; tap a free seat to move. Reactions and soundboard sounds pop up above the seat of whoever sent them, and the seat glows when they talk.
- **New look** — an indigo "living room after dark" design with warm lamp-amber buttons. The glow around the player takes the colours of the movie that's playing. The invite code is shown as a ticket, and the side panel is split into Chat, People, Movie and Settings tabs, with an unread count on Chat.
- **Sharper, smoother picture** — the stream starts sharp instead of blurry, favours smooth motion over sharpness when the host's computer is busy, and uses H.264's better High profile. A new **Auto** codec picks what the host's graphics chip can encode (H.264, VP9 or AV1). Each friend reports how smoothly the picture plays on their device, so a slow phone gets a lighter stream while everyone else keeps full quality. The codec setting now really applies (it used to be overridden by the friend's side), and screen sharing follows the FPS setting up to 60.
- **Movie file check** — the moment the host picks a movie, Couchcast reads its track list and plays a few silent seconds in the background to see what really decodes. It says plainly if the picture (HEVC, AVI) or the sound (Dolby AC3/E-AC3, DTS, TrueHD, MP2) won't play, and how to fix it.
- **Fix the sound in the browser** — for movies whose sound browsers can't play, **Fix the sound here** converts just the sound to AAC with ffmpeg.wasm (the converter, about 31 MB, downloads once from unpkg and stays on the device). The picture isn't touched. The fixed sound plays in step with the picture (within a few milliseconds), goes to every friend, and is saved on the device for next time. A full movie takes about 5 to 10 minutes.
- **Data saver and data meter** — a friend on mobile data can switch to a light 480p stream (about half a gigabyte an hour) just for themselves. Settings shows how much data you've used and the hourly rate.
- **Upload check** — the connection check now measures upload speed and says how many friends you can host in 4K, 1080p or 720p.
- **Picture just for you** — brightness, contrast and colour sliders, and **Fill the screen** (button, Settings, or **Z**) to crop black bars. Turning a phone sideways makes the movie fill the screen.
- **Resume links** — YouTube and video links now offer "Continue from…" like movie files.
- **Alerts** — optional desktop alerts when friends join or message while you're in another tab.
- **Sleep timer** — in Settings, pause the movie for everyone after 15 minutes up to 1.5 hours, with a 1-minute warning.
- **Shortcut list** — press **?** in the room (or Settings → Show shortcuts) to see every keyboard shortcut.
- **Low battery warning** — if the host (or a friend passing the movie on) drops to 15% or 7% and isn't charging, the room is told.

## If a friend can't connect (stuck at "Connecting…")
Some networks (Jio, Airtel, mobile hotspots, office Wi-Fi) block direct connections between two devices. Couchcast says so after 15 seconds instead of waiting forever. The fix is a relay server (a free ExpressTURN account gives 1 TB a month):
1. On the computer you host from, enter the relay under **Connection settings** on the start page (address, username, password), or open your private setup link `…/couchcast/#relay~…` once.
2. From then on, every invite link you copy carries the relay after a `~` in the link, so friends get it automatically. Browsers never send that part of a link to any server, and the login is never stored in this public code.
## No sound, or bad sound?
- **Silent for everyone (host too):** many 4K movie files use AC3 / E-AC3 / DTS 5.1 audio, which browsers can't play. Convert just the audio to AAC (the video is copied, so it's quick and keeps 4K):
  ```
  ffmpeg -i movie.mkv -map 0:v:0 -map 0:a:0 -c:v copy -c:a aac -b:a 320k -ac 2 movie-fixed.mp4
  ```
- **Choppy sound for friends:** keep the host's Couchcast tab in front while streaming, and lower "Max quality per friend" if the host's upload is weak. Friends can click "Show connection stats" to see sound bitrate and gaps.
- **Voice chat echo:** use hold-to-talk, or wear headphones with open mic.

Code layout: `index.html` (page), `style.css` (look), `app.js` (everything else), `sw.js` (install/offline), `manifest.webmanifest` + icons (app install).

Use Chrome or Edge on a computer to host. Only stream movies you have the rights to share.
