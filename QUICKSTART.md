# Persian speech workspace

The browser supports three tasks. Choose a file operation for a single recording or a live session for a conversation.

| Task | Interface | Result |
| --- | --- | --- |
| Transcribe a recording | `POST /stt` with an `audio` file | Persian text in the `transcription` field |
| Read text aloud | `POST /tts` with a `text` field in JSON | WAV audio |
| Talk in the browser | `/call` | A WebRTC session |

## Check the application locally

Use a clean Python environment with the [application dependencies](requirements.txt) installed. From the project root, run the offline tests.

```bash
python -m unittest discover -s tests -v
```

The [application tests](tests/test_app.py) use a mocked HTTP transport. They check the structure of requests and responses without measuring recognition accuracy. The [conversation tests](tests/test_conversation.py) cover multi-turn interactions.

## Evaluate a sample

Use a short, consented recording and write down the reference transcript before testing a live model. Check numbers, names and Persian spelling separately. For a live call, also check whether speaking during playback interrupts the previous response. Keep live evaluation results separate from the offline checks.

[Live evaluation notes](LIVE_EVALUATION.md) · [Browser recording checks](tests/browser_recording.py)
