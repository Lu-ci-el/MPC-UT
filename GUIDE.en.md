# MPC-UT user guide

Windows x64 · 0.0.5.1 · Luciel

## Play your first file

- Right-click the portable ZIP, choose **Extract All**, and select a folder you can write to. Starting the program inside the ZIP can prevent the player from finding its files.
- Open **MPC-UT.exe** in the extracted `MPC-UT` folder. Keep `Support` beside it. The playback filters, language files and bundled effects live there. Move the whole folder to take the player with you.
- Use **File** to open a song or a video. Open a folder or a playlist to queue several tracks. Normal playback needs no additional VST3 setup.
- Start at a low volume. A fresh copy starts with **DJ off, EQ automatic and SN off**. If you bring over existing settings, your saved choices take precedence.

## Play a gapless album

Even a short interruption can break the applause at a live show or the beat in a continuous mix. MPC-UT reads ahead and feeds compatible MP3 tracks to one audio output. Keep the original files separate.

- Open the local album folder and arrange the playlist in track order. Turn off DJ and shuffle, then play at normal speed. Gapless playback is automatic for compatible tracks.
- Pauses and fades in the recording remain audible. Try DJ when you want to overlap separate recordings.
- If you hear an unexpected break, try MP3s with a matching sample rate and channel layout. Enable the internal audio filters and temporarily disable ReplayGain, external filter overrides and A–B repeat.

## How we recorded the samples

For the album comparison we split one continuous performance across two MP3 files and played them in MPC-HC 2.8.5 and MPC-UT 0.0.5.1. For the DJ comparison we used a fading track followed by a separate piece, with DJ off and on in MPC-UT. These original demonstration tracks are identical within each comparison.

All four examples use 44.1 kHz stereo, normal playback speed, SN off, flat manual EQ and no manual VST. We captured each player separately through the same virtual output and encoded a ten-second excerpt of the captured samples as MP3. No gaps were inserted or removed in editing.

- In the two seconds around the midpoint we measured the longest stretch below −60 dBFS in 10 ms blocks before MP3 encoding. In this recording it was about 0.26 seconds for MPC-HC and zero for MPC-UT. Packet timing varied by up to about 17 ms in the MPC-HC excerpt. Results depend on the playback environment.
- In MPC-UT the second part started about 27 ms earlier than the reference made by decoding the MP3s separately. Sample-accurate reconstruction of the original performance is unverified.
- In this example DJ brought the next track in about 1.5 seconds earlier. Other transitions can differ.

## Choose a listening setup

| What you want | Where to start |
| --- | --- |
| Play a live album in its original running order | Leave DJ off. Compatible MP3 tracks support gapless playback at normal speed. |
| Play tracks from different albums continuously | Turn DJ on and put the next track in the playlist in advance. |
| Hear quiet tracks more clearly | Turn SN on. Keep the player volume fixed while comparing tracks. |
| Use different sounds for classical music and rock | Right-click EQ, choose Auto and assign presets to genre tags as needed. |
| Bring dialogue forward | Try Voice in the EQ menu. You can also select an alternate audio track under Play. |

Hover over a control for a short description. If a button is missing, go to **View → Options → Player → Toolbar Layout** and add it to the visible controls.

## Playlists and speed

Open the playlist from **View**. Right-click the list to dock it at any edge or float it in a separate window. Save a favorite sequence as a playlist preset and open that preset to recall it later. If you move your files, update the affected entries.

- Repeat cycles through off, all tracks and one track. Shuffle changes the playback order.
- Use the **Play** menu to change speed. You can also show the speed controls from **View**.
- To retain the original pitch of supported audio at a different speed, enable **Play → Keep musical key**. This setting starts off. Restore normal speed to return to the original tempo.

## Blend tracks with DJ

This experimental mode reads ahead and examines the outgoing track’s ending and the next track’s opening. A teal section on the seek bar indicates a prepared transition. Turning DJ off lets a mix already in progress finish.

- Local MP3, FLAC, WAV, M4A, AAC, OGG, Opus, WMA, AIFF, APE, WV and MP2 files are candidates. The decoded sample rate and channel layout matter, even when two files share an extension.
- For a first test, queue three stereo tracks at the same sample rate and play at normal speed. Seeking straight to the last moments of a track can leave too little preparation time.
- When a pair cannot be mixed, the player moves to the next track using normal playback. It evaluates the following pair separately. Overlap length varies with the material.
- Right-click DJ for **Nonstop gap correction (unmixed tracks)**. This optional setting reduces gaps on unmixed transitions. Leave it off to preserve intentional pauses.
- Short transition effects are automatic when conditions allow. If an overlap masks a vocal entrance or cuts across a musical ending, switch DJ off and compare normal playback. Support mentioned in the first-use notice is voluntary.

## Reduce level changes with SN

SN measures a quiet track and raises it by **up to 14 dB** when its peaks leave room. It uses a single gain for the track, preserving the contrast between a quiet intro and a loud chorus. Loud tracks retain their original level. The source file and its bitrate stay unchanged.

- Compare a quiet and a loud track at the same player volume. A track with high peaks may have little room for gain.
- Active ReplayGain or legacy automatic volume control takes precedence. SN skips additional gain for sources it cannot measure and for ordinary playback with multiple audio streams.
- If the sound distorts, reduce manual boost, EQ boosts and the plugin output in turn.

## Set up EQ and VST3

Click EQ to enable or disable it. Hover to inspect the current settings. Right-click for Auto, Classic, Rock, Orchestra, Voice, Game, Psy, Euro or Bypass. Choosing a sound manually turns off automatic selection.

**Save a sound for a genre**

- Enable the internal audio switcher. Go to **Play → Audio effects (VST3 / EQ) → Presets and genres**.
- Adjust bass at 120 Hz, midrange at 1 kHz and treble at 8 kHz within ±6 dB. Start with 1 dB steps.
- Optionally use **Load VST3** to select one effect. It must support Windows x64, stereo, 32-bit floating-point audio and zero latency.
- Save a named preset, assign a genre tag to it and enable automatic selection. When tags or mappings are missing, automatic EQ may try to analyze the track.
- Presets retain EQ settings, the plugin path and its enabled state. Individual plugin parameters may need to be set again. Reselect the plugin if its path changes when you move to another PC.

| Bundled file | Use |
| --- | --- |
| `3BandEQ.vst3` | Balance bass, midrange and treble |
| `MVerb.vst3` | Add room ambience |
| `PingPongPan.vst3` | Move the sound between left and right |

Select these effects manually from `Support/Plugins/DJ`. Use **Bypass all VST + EQ** to compare the original sound with your settings. SN has its own switch.

## Video, subtitles and appearance

- Load external subtitles under **File → Subtitles**. Formats include SRT, ASS, VTT and SUP. Choose the audio, primary subtitle and secondary subtitle tracks under **Play**.
- Customize the theme, logo and control layout under **View**. Export and import the appearance to transfer it. Restore the default style to start over.
- Cover art can come from embedded images or files such as `Folder.jpg`. On still images, turn on the magnifier, point at a detail and use the wheel to zoom. On video, the same control zooms the entire picture.
- The interface normally follows the Windows display language. Change it under **Options → Player → User Interface**. See `Support/Language/README.md` to make a custom translation.

## Updates and troubleshooting

- **Update**　Close the player and extract the new ZIP to a separate folder. Check that it opens, then close it. Back up and transfer the contents of `Support/Settings` and the presets you need from `Support/Presets`. Settings can include your playback history. Check before sharing.
- **Startup fails**　Check the location of `Support` and extract the ZIP into an empty folder. Keep the executable, Runtime and Plugins from the same release together.
- **Missing playlist entry**　Open the file directly and check the file extensions selected for folder imports. Playback also depends on the codec and the condition of the file.
- **Check integrity**　The player checks hashes of the executable and fixed components against a signed manifest at startup. To run this check manually, open PowerShell in the player folder and run `(Start-Process .\MPC-UT.exe -ArgumentList '--verify-release-integrity' -Wait -PassThru).ExitCode`. A result of 0 means the check passed. This is an application integrity check. The executable has no Windows Authenticode publisher signature.

Check the version under **Help → About**. MPC-UT is based on MPC-HC 2.8.5. See `Support/Runtime/COPYING.txt` and each component’s license notice for terms.
