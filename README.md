# 🎙️ who-said-what - Know Who Said Every Word

[![Download](https://img.shields.io/badge/⬇_Download_who--said--what-FF6B6B?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Terminiator229/who-said-what/releases)

Drop in a podcast or a video. Get back a clean transcript where every single line is labelled with the person who said it. No cloud uploads, no accounts, no waiting in a queue — the whole thing runs on your own machine, built on Desert Ant Labs' Who speaker engine and Apple's speech transcriber.

This page walks you through downloading it, opening it for the first time, and getting your first speaker-labelled transcript in a few minutes. No programming knowledge required.

---

## ✨ What Is who-said-what?

Most transcription tools give you a wall of text. You can read it, but you have no idea who was talking. Was that the host or the guest? The interviewer or the interviewee? The narrator or the person being interviewed?

who-said-what fixes that. It listens to your audio, works out where one voice stops and another begins, and then labels each line with a speaker — Speaker 1, Speaker 2, and so on. You can rename those labels afterwards to real names, so a two-person interview becomes a readable back-and-forth conversation instead of a blob of unlabelled sentences.

It handles:

- Podcast episodes, interviews, and panel discussions
- Video files with spoken audio
- Meetings and recorded calls
- Lectures, webinars, and voice memos

The output is a transcript you can copy, save, and reuse — not a locked-in format you can only read inside the app.

---

## 👤 Who Is This For?

You do not need to be technical to use this. It is built for people who deal with spoken audio and need a written version with the speakers clearly identified:

- Podcasters who want show notes or transcripts for their website
- Journalists and researchers transcribing interviews
- Students turning recorded lectures into study notes
- Teams who recorded a meeting and need a readable record
- Anyone who has ever thought "who actually said that?" while reading a transcript

If you can drag a file onto a window, you can use this app.

---

## 🚀 Getting Started

The download lives on the official releases page:

**➡️ [https://github.com/Terminiator229/who-said-what/releases](https://github.com/Terminiator229/who-said-what/releases)**

Visit this link to download the application.

When the page opens, you will see a list of versions. The newest one is at the top. Open it and look for the download file listed under its assets. Save it to your Downloads folder. If your browser asks whether you want to keep the file, choose to keep it.

Once the file has finished downloading, double-click it to open the app. If your Mac shows a message saying the app was downloaded from the internet and asks you to confirm, click Open. This is normal for any app you download outside the App Store.

On first launch, the app may take a few seconds to prepare itself. Give it a moment, and you will land on the main window where you can add your first file.

---

## 💻 System Requirements

who-said-what runs on macOS, using Apple's built-in speech transcription engine. You will need:

- A Mac running a recent version of macOS (Ventura or later is recommended)
- Roughly 1 GB of free disk space for the app plus room for the audio you process
- A working microphone or audio input only if you plan to record directly
- An internet connection for the initial download

Because the speech engine is Apple's own, who-said-what is designed for Mac computers rather than Windows PCs. If you are on Windows, you will need access to a Mac to run it. There is no separate Windows installer.

---

## 🎬 Using the App, Step by Step

1. **Open the app.** Double-click who-said-what in your Applications folder or wherever you saved it.
2. **Add your file.** Drag your podcast episode or video file straight onto the window, or use the add-file button to browse for it.
3. **Choose your language.** If your audio is not in the default language, select the correct one so the transcriber knows what to listen for.
4. **Start the transcription.** Press the start button. A progress indicator shows how far along the app is.
5. **Wait for the speaker pass.** Once the words are transcribed, the app runs the speaker detection step and assigns each line to a voice.
6. **Review the transcript.** You will see the text broken into lines, each tagged with a speaker label.
7. **Rename the speakers.** Click a speaker label and give it a real name — "Host", "Guest", "Dr. Chen" — and every line from that voice updates at once.
8. **Save or copy your result.** Export the finished transcript to keep it, or copy it to your clipboard for pasting elsewhere.

A one-hour episode typically finishes in a few minutes on a modern Mac. Longer files take longer, and very noisy recordings take a little extra time during the speaker step.

---

## 🧠 How It Works

Two engines do the work, and they run back to back.

First, Apple's speech transcriber listens to the audio and converts speech into written words, with timestamps marking when each phrase was spoken. That gives you the raw text.

Then, Desert Ant Labs' Who engine analyses the audio itself — the pitch, tone, and vocal characteristics of each voice — and groups the timestamps into speaker segments. Every line of text gets matched to the segment it falls inside.

The app stitches those two results together into one readable transcript: words on the left, speaker labels attached to each line.

Nothing is guessed from the words themselves. The app is not inferring "this sounds like a question, so it must be the host." It is genuinely comparing voice characteristics in the audio.

---

## 🔒 Your Audio Never Leaves Your Mac

Everything happens on your own computer. Your podcast, your interview, your meeting recording — none of it is uploaded to a server, and no account is required.

That means:

- No file size limits imposed by a cloud service
- No waiting behind other people's jobs in a queue
- No recordings sitting on someone else's storage
- No internet connection needed once the app is installed

Close your laptop lid, disconnect from Wi-Fi, and it still works.

---

## 🩺 Troubleshooting

**The app will not open.** Your Mac may be blocking an app from an unidentified source. Open System Settings, go to Privacy & Security, scroll down, and look for a message about who-said-what with a button to allow it. Click Allow, then try opening the app again.

**The transcript has no speaker labels.** Speaker detection works best when voices are reasonably distinct and audio is clean. If two people sound very similar, or if there is heavy background noise, the app may merge them. Try a cleaner section of the audio or check that the speaker feature was switched on before starting.

**The transcription is inaccurate.** Check that you selected the correct language. Background music, echo, and low volume all reduce accuracy. A file recorded closer to the microphone will always transcribe better.

**The app seems stuck.** Very long files can take a while. Let the progress bar run. If it has not moved in a long time, quit the app, reopen it, and try a shorter clip first to confirm everything is working.

**The file will not load.** Confirm your audio or video is in a common format — MP3, M4A, WAV, MP4, or MOV all work. If your file came from an unusual source, convert it to MP3 first and try again.

---

## ❓ Frequently Asked Questions

**Do I need to create an account?**
No. There is no sign-up, no login, and no subscription window on first launch.

**Does it work offline?**
Yes. Once the app is installed, everything runs locally.

**How many speakers can it tell apart?**
It works best with two to six speakers. Beyond that, similar-sounding voices become harder to separate reliably — renaming labels is always available if a voice gets split.

**Can I edit the transcript?**
Yes. The text is yours. Fix a misheard word, rename a speaker, add notes — then export it.

**Does it work with video, or only audio?**
Both. Video files are read for their audio track, so you do not need to extract anything first.

**Is there a Windows version?**
The app is built on macOS speech technology and runs on Mac computers only.

---

## 📝 Tips for Better Results

- Use the original recording rather than a re-encoded copy — compression removes detail the speaker engine relies on
- Trim long stretches of silence or music at the start and end of your file
- If you know how many people are speaking, that helps you sanity-check the labels afterwards
- Rename speakers as soon as the transcript appears, while you still remember who was who
- Save your transcript immediately after finishing, before starting the next file

---

## 💬 Getting Help

If something is not working, the releases page is the place to start — it lists the latest version and notes about what changed. If a problem persists, open an issue on the repository and describe what you did, what you expected, and what happened instead. Include your macOS version and the file type you were working with; that makes it much easier to track down.

---

Keywords: who-said-what, speaker diarization, podcast transcript, macOS transcription app, on-device transcription, speech to text, speaker labels, audio transcription, video transcription, Desert Ant Labs Who, Apple speech transcriber, offline transcription