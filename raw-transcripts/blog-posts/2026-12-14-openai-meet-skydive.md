# Meet Skydive
# URL: https://openai.com/index/meet-skydive/
# Date: 2026-12-14
# Source: OpenAI Blog

OpenAI launched Skydive, a new interface in the ChatGPT desktop app for macOS that allows users to control their computer by speaking or typing. Unlike previous screenshot-action loops, Skydive streams a live video feed of the desktop and streams voice audio directly to the model.

## Key Announcements

- Skydive is available to all Pro users outside the EEA, UK, and Switzerland, and to all Business Premium users globally.
- OpenAI reports 17× faster response on Default tier and 26× faster on the Fastest tier vs existing ChatGPT computer use.
- On OSWorld 2.1 benchmark, tasks dropped from ~11 minutes to ~2 minutes at similar accuracy.
- Powered by the GPT-6 model family (GPT-6.1 Terra for comparison baseline).

## Technical Details

- Streams live desktop video feed + voice audio directly to model (vs screenshot loop).
- OpenAI rebuilt its inference stack and software connecting model to computer.
- Real-time safeguards check outputs and actions, can block unsafe responses.
- Skydive pauses for review before high-risk actions (sending messages, deleting files).

## Privacy

- Screen images, video, and microphone audio are NOT saved during use.
- Transcripts/text summaries may be retained if safety checks flag a concern.

## Usage Limits (estimated weekly)

- Pro 100: ~5 hrs/week
- Pro 200: ~10 hrs/week
- Pro 500 (Default): ~25 hrs/week
- Pro 500 (Fastest): ~2.7 hrs/week
- Business Premium: ~5 hrs/week

## Availability

- macOS only at launch.
- EEA, UK, Switzerland, and Windows excluded at launch (promised "soon").
