# KotoHashi (言橋) Manual

[日本語](manual-ja.md) ｜ [繁體中文](manual-zh-TW.md) ｜ [한국어](manual-ko.md) ｜ [Home](../README.md)

KotoHashi (言橋, "a bridge of words") turns speech into text on the spot, translates it, and reads the translation aloud. It also transcribes by speaker, showing who said what, and summarizes the conversation with AI. It is handy when traveling abroad too, with a face-to-face mode and example conversations for travel and more (20 free, 80 with the paid plan).
It supports **Japanese, English, Traditional Chinese (Taiwan), and Korean**. All audio processing happens on your device; neither audio nor text is sent anywhere.

This manual covers v1.1 for iPhone, iPad, and Mac. The Android version supports the basics of Live, face-to-face mode, the Library, the examples, and Settings, plus merging sessions (it has no audio-file import, playback of recordings, speaker separation, summaries, or Save to file).

## What's new in 1.1

- **Korean.** Korean can now be your language, your partner's language, and the app's display language. Hangul is shown with its approximate pronunciation in katakana.
- **80 conversation examples** (20 free, 80 with the paid plan), including 16 new ones with Korean speakers.
- **Merge sessions**: join sessions that were split into several parts into one, audio included ([Merging sessions](#merging-sessions)).
- **One-time purchase**: besides the ¥400 monthly subscription, the paid plan can now be bought once for ¥12,000 ([12. Plans](#12-plans)).

## Contents

1. [Getting started](#1-getting-started)
2. [Live: speak and get text and translation](#2-live-speak-and-get-text-and-translation)
3. [Face-to-face mode](#3-face-to-face-mode)
4. [Library: find and organize sessions](#4-library-find-and-organize-sessions)
5. [Session detail: edit, listen, save](#5-session-detail-edit-listen-save)
6. [Conversation examples](#6-conversation-examples)
7. [Settings](#7-settings)
8. [Privacy](#8-privacy)
9. [Troubleshooting](#9-troubleshooting)
10. [What this version cannot do](#10-what-this-version-cannot-do)
11. [Recording with Apple Watch](#11-recording-with-apple-watch)
12. [Plans](#12-plans)

## 1. Getting started

### Requirements

- iPhone and iPad: iOS 18 or later
- Mac: macOS 15 or later
- On iOS 26 / macOS 26 or later the app uses the newer on-device recognizer. It downloads recognition data for each language once, the first time you use it. That is the only time a network connection is needed.

### First launch

1. The first time you press a microphone button, you are asked to allow the **microphone** and **speech recognition**. Choose Allow for both.
2. The first time you translate between a pair of languages, the system offers to download the translation data.
3. The app's own text follows the "My language" setting: Japanese, English, Traditional Chinese, or Korean (it starts in your device's language).

Inside the app, its name follows the display language (言橋, KotoHashi, or 코토하시). On the Home Screen the name is always コトハシ, whatever the device language.

### The three tabs

| Tab | What it does |
|---|---|
| Live | Speak and get text, translation, and speech on the spot |
| Library | Saved sessions, search, import, merging, clearing history |
| Settings | Languages, speakers, katakana, speech, save location, data |

## 2. Live: speak and get text and translation

![Live screen](../images/en-live.png)

1. In the language bar at the top, choose **your language** (left) and **your partner's language** (right). If you do not need translation, set the right side to "No translation".
2. Press the **microphone button** at the bottom and speak. Your words appear as text, with the translation underneath.
3. When your partner speaks, press the partner's microphone button (shown only when translation is on). Recording continues; only the language being recognized changes.
4. Press the same microphone button again to stop. The conversation is saved to the Library.

The buttons at the top:

- **ア**: switches the katakana display (off → below the original → katakana only). Japanese shows its reading; Chinese and Korean show an approximate pronunciation.
- **Speaker**: turns reading the translation aloud on or off.
- **Face-to-face mode**: switches to the screen for talking across a table.

Good to know:

- A short pause ends the current utterance.
- While a translation is being read aloud, the microphone is not passed to recognition, so the app does not pick up its own voice (the audio is still recorded). Speak after the reading finishes.

### Chinese readings (pinyin and zhuyin)

Each press of the 拼 button at the top switches pinyin → zhuyin → off. The reading appears below Chinese text and below Chinese translations. It is also shown on the Chinese side of face-to-face mode, in the Library, and in session details. The “Katakana / Pinyin / Zhuyin” buttons at the top of the Library and of a session also switch it.

### Record (by speaker) mode

Choose “Record (by speaker)” with the switch under the language bar to record only, without live text. It suits meetings and group talks where several people speak.

1. Under “Speakers”, choose automatic or a number (2–8; 5 or more need the paid plan). If you know the number, setting it gives better results.
2. Press “Record”, then “Stop”; the recording goes to the Library.
3. Open the recording in the Library and press “Re-analyze transcription” to get the text separated by speaker.

Recordings made on Apple Watch arrive in the Library the same way (speaker count: automatic).

## 3. Face-to-face mode

![Face-to-face mode](../images/en-face.png)

The screen splits in two, and the top half is turned upside down so that the person across from you can read it. Put the device between the two of you.

- Each side has **text in its own language** and a **microphone button**. Whoever speaks presses the button on their side.
- The **language buttons** on each side (日本語, English, 繁體中文, 한국어) change that side's language, even while recording. If the buttons do not fit, scroll them sideways. The language used by the other side cannot be chosen. After a change, the conversation so far is translated into the new language too.
- **Tap a sentence** to hear it again in that side's language.
- Words still being spoken appear on the other side as a faint tentative translation (iOS 26 or later).
- The × at the top left leaves face-to-face mode.

## 4. Library: find and organize sessions

![Library](../images/en-library.png)

- Sessions go into **date folders** automatically. Tap a folder heading to open or close it.
- The **category** menu at the top switches between All, Recordings, Audio files, and Examples.
- The **search field** looks through the original text, translations, and speaker names.
- Tap a card to open the session. Long-press a card to delete it.

### Importing a file

The **import** button (down arrow) at the top right takes two kinds of file:

- **Audio files**: choose the spoken language and the whole file is transcribed from start to end. If any part could not be transcribed, you are told where.
- **Saved transcripts**: a `.txt` or `.json` made with "Save to file" or Export is read back in as a session, including speaker names and translations (no audio is attached).

### Changing dates

- **Long-press** a folder heading → "Change the folder's date" moves every session in it to another day.
- To change a single session, tap the date in its detail screen.

### Clearing history

The **trash** button at the top right clears a range at once.

| Range | What is removed |
|---|---|
| Last hour / Today / Yesterday / Last 7 days | Sessions created in that range |
| Choose dates and times | Sessions between "From" and "To" (a time span, or several days) |
| Everything | All sessions (and the examples, if you turn on "Also remove the examples") |

The number of sessions is shown and you confirm before anything is removed. Removed sessions cannot be restored.

### Merging sessions

A conversation that ended up as several sessions in Live can be joined into one session.

1. Press the **Merge sessions** button (stacked squares) at the top right. Or long-press a date folder heading and choose "**Merge this day's sessions**"; the sheet then opens with that day as the range (only for folders with two or more sessions).
2. Choose the **range to merge**.

   | Range | What is merged |
   |---|---|
   | Last hour / Today / Yesterday / Last 7 days | Sessions created in that range |
   | Choose dates and times | Sessions between "From" and "To". Pick times within one day for a time span, or different days for several days |

3. Check the **title**. It starts as the start and end date and time; you can change it.
4. If you no longer need the originals, turn on "**Delete the original sessions**" (it is off at first).
5. Press "**Merge N sessions into one**". The merged session opens.

- Sessions are joined oldest first, with a one-second pause between them. Their audio is joined into one recording (a session without audio becomes silence). The total length is shown under the button.
- Conversation examples are never merged. The range needs at least two sessions.
- Speaker names are kept (if the same speaker number has different names, the older session's name is used). Summaries and files written with "Save to file" are not carried over; make the summary again on the merged session.
- Turning on "Delete the original sessions" does not delete files the originals wrote with "Save to file". Deleted originals cannot be restored.
- Merging does not count toward the daily limit.
- On Android, use the "**Merge**" button next to the category menu in the Library (Android does not keep recordings, so only the text is joined).

## 5. Session detail: edit, listen, save

![Session detail](../images/en-detail.png)

- **Play**: the play button at the bottom plays the recording. Tap a bubble to play from that utterance.
- **Edit text**: long-press a bubble → "Edit text".
- **Speakers**:
  - "…" at the top right → "Separate speakers (how many)" re-divides the speakers from the voices in the recording (automatic, a set number, or none). On the paid plan a trained speaker model separates up to 8 speakers (similar voices can be mixed up); the model (about 21 MB) is downloaded once, the first time it is used.
  - **Tap the speaker badge** on a bubble to give that speaker a name.
  - Long-press a bubble to change its speaker.
- **Re-analyze transcription**: transcribes the recording again from start to end (the current text is replaced).
- **Trim the recording**: "…" → "Trim the recording" lets you choose the part to keep (start and end). The transcript for the removed parts is removed too, and this cannot be undone.
- **Translate all**: from "…", translates the whole conversation into the language you choose. “Clear translations” at the bottom removes only the translations.
- **Date**: tap the date in the heading to change the date and time.

### Summarize

"**Summarize**" writes the key points of the conversation as a bulleted list under the heading. The summary is written in "My language".

- On iOS 26 / macOS 26 or later, on devices where the on-device AI (Apple Intelligence) is available, the AI writes the summary.
- On other devices or languages, the app picks out the sentences that look most important.
- The note under the summary says which method was used. Both run entirely on the device.
- "…" at the top right of the summary lets you copy it, make it again, or remove it.
- A summary is made from the transcript. If you press Summarize on a recording that has no text yet (for example one from Apple Watch), it is transcribed first and then summarized.
- An AI summary can be wrong. Check important points against the conversation.

### Save to file

"**Save to file**" writes the transcript, with speakers, to a text file.

```
[00:00] Speaker 1: Good morning.
[00:03] Tanaka: Thank you for joining today.
```

- The file goes to `date folder / title.txt` (for example `2026-01-05/Morning meeting.txt`).
- On iPhone it is in the Files app › On My iPhone › コトハシ.
- You can change the folder under "Where 'Save to file' writes" in Settings.
- Saving again replaces the earlier file.

### Export

"…" → "Export" writes txt, md, srt, vtt, or json to any location, with or without katakana and translations.

## 6. Conversation examples

The Library comes with **conversation examples** (20 in the free plan, 80 with the paid plan) for travel and everyday situations (directions, restaurants, hotels, airports, hospitals, night markets, pineapple cakes, the Airport MRT, the Seoul subway, Korean barbecue, a jjimjilbang, the KTX, and more). Sixteen of them are conversations with Korean speakers.
Add them with "Show conversation examples" in an empty Library or "Add conversation examples" in Settings. On the free plan, a button "Get 80 examples with the paid plan (now 20)" appears under the examples folder.

- Each example has audio.
- "**Audio language**" in the detail screen plays the whole conversation in the language you choose. "As spoken" returns to each speaker's own language.

## 7. Settings

![Settings](../images/en-settings.png)

| Item | Meaning |
|---|---|
| My language | The language you speak. **The app's own text follows it** |
| Partner's language | The language to translate into. "No translation" is also available |
| Number of speakers | How many speakers to divide audio files and untranslated recordings into (automatic, none, or 2–8; 5 or more need the paid plan) |
| Katakana display | Off / below the original / katakana only |
| Write particles as pronounced | Writes は as ワ, and so on |
| Speech | Whether to read translations aloud, and how fast |
| Where "Save to file" writes | Choose the folder. Files already saved move with it |
| Data | Add conversation examples / Clear history (choose a range) / Delete all sessions |

Translations are read with the best voice installed on the device. For a more natural voice, download an Enhanced or Premium voice in the iPhone's Settings › Accessibility › Read & Speak › Voices.

## 8. Privacy

- Speech recognition, translation, and speech synthesis all run on the device. No audio or text is sent to any server.
- Recordings, text, and translations are stored only on this device.
- The only network use is the system downloading recognition data, translation data, or voices, and the one-time download of the speaker model (about 21 MB) the first time the paid plan separates speakers.

## 9. Troubleshooting

| Problem | Check |
|---|---|
| Pressing the microphone produces no text | In the iPhone's Settings › コトハシ, the microphone and speech recognition are allowed |
| "Speech recognition failed" appears | On iOS 18–25, Siri & Dictation (keyboard dictation) is turned on in Settings |
| Recognition data cannot be downloaded | Press the microphone again where you have a connection (needed only once) |
| No translation appears | The languages are downloaded in Settings › Apps › Translate |
| Speakers are divided wrongly | Set the number of speakers in the detail screen and divide again, or fix bubbles one by one with a long press |
| Words are not recognized | The selected language matches the language being spoken |

## 10. What this version cannot do

- Detect the spoken language automatically (you choose it with the microphone button)
- Import video files (audio files only)
- Show katakana for English
- Remove noise or proofread with AI
- Speakers are told apart by a simple voice-based method that can be wrong for similar voices or short remarks

## 11. Recording with Apple Watch

The Apple Watch app only records. Transcription happens on the iPhone that receives the recording.

1. Open コトハシ on your Apple Watch and **recording starts without pressing anything** (the first time, you are asked to allow the microphone).
2. Press the red button to stop. The recording is sent to your iPhone; if the iPhone is not nearby, it arrives when they reconnect.
3. A session titled "Apple Watch" with the date and time appears in the **Library** of KotoHashi on the iPhone.
4. Open it, press "**Re-analyze transcription**", and choose the spoken language to turn it into text. If you press Summarize instead, it is transcribed and then summarized.

- Turn off "Record on open" to record only when you press the button.
- On an Apple Watch with an Action button, assign "録音を始める" (Start recording) under Watch app › Action Button › Shortcut on the iPhone; one press then opens KotoHashi and starts recording.
- Recording continues when you lower your wrist.

## 12. Plans

| | Free | Paid (¥400 a month, or ¥12,000 once) |
|---|---|---|
| Transcriptions | Up to 5 a day | Unlimited |
| Save to file and export | Not available | Available |
| Speakers that can be separated | Up to 4 | Up to 8 (similar voices can be mixed up) |
| Conversation examples | 20 | 80 |

- Starting a recording, importing an audio file, and re-analyzing a transcription each count as one. You get five more the next day.
- Summaries, importing saved transcripts, merging sessions, and recording on Apple Watch are not counted.

### Monthly or one-time purchase

The paid plan can be bought in either of two ways. Both unlock the same features.

| | Monthly | One-time purchase |
|---|---|---|
| Price | ¥400 a month | ¥12,000, paid once |
| Payment | Renews automatically every month until you cancel | Once only; nothing more to pay |
| Button | "Subscribe for ¥400 a month" | "Buy once for ¥12,000" |

- The prices are shown in your App Store's currency.
- Subscribe, buy, or restore a purchase under "Plan" in Settings.
- Cancel the monthly subscription in the iPhone's Settings › your name › Subscriptions.
- You can buy the one-time purchase while subscribed. **Cancel the monthly subscription yourself afterwards**; it is not cancelled automatically.
- With the one-time purchase, "Current plan" in Settings shows "Paid (one-time purchase)".
- The Android version has the same plans (5 recordings a day; export is paid). Both the monthly plan and the one-time purchase are bought through Google Play; cancel the monthly plan in Google Play under Payments & subscriptions.

---

KotoHashi v1.1. The source code is not public.
