# Silent Read

Your AI agent reads lips through the noise.

**Site** https://hoodiefade.github.io/silent-read/

![Silent Read](docs/cover.png)

The mic drowned in the crowd. The mouth kept talking. One prompt and 24 free open-source tools turn GPT-6.3 Astra, or any AI agent with a terminal, into a lip reader for any video, and every word says if it came from the lips, the sound or both.

## Inside

- **Mouth map.** The 12 mouth shapes a camera can see, which sounds share each one, and how the agent picks between look-alike words.
- **Type a line.** Write any sentence and see what the camera sees and what stays hidden inside the mouth.
- **How it reads.** Why Astra alone read 15 words of 184 in a blind test and 132 with four lip readers, then six moves from a noisy clip to a tagged transcript.
- **The stack.** 24 free tools in five jobs, each with what Astra does with it and on which step. yt-dlp, FFmpeg, MediaPipe, face-alignment, InsightFace, SyncNet, TalkNet-ASD, LR-ASD, Light-ASD, pyannote-audio, ClearerVoice-Studio, Falcon, DeepFilterNet, Demucs, Silero VAD, Whisper, WhisperX, Auto-AVSR, BRAVEn, AV-HuBERT, Visual Speech Recognition for Multiple Languages, Whisper-Flamingo, AVSRCocktail and Chaplin.
- **How to use.** Six steps from a link to a transcript in Codex, Claude Code, Cursor or any agent with a terminal.
- **The prompt.** Thirteen steps, seven ground rules, four word tags. Astra runs four lip readers in parallel, votes on every word, asks before it installs anything, runs every tool on your computer and never invents a word.

Public footage, your own recordings, or people who agreed to be filmed.

Made by [@HoodieFade_](https://x.com/HoodieFade_)
