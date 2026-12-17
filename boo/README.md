# Boo

Two prank pages for the MacBook, both run in Chrome:

- `index.html`: Boo Cam. Yells BOO when it sees movement. Works offline; just double-click it.
- `talk.html`: Boo Talk. Recognises family members by face, greets them ("Hey Josh... BOO! How are you?") and chats with them using Claude.

## Running Boo Talk

The microphone needs a real web address, so serve the folder locally instead of double-clicking:

```bash
cd boo
python3 -m http.server 8000
```

Then open http://localhost:8000/talk.html in Chrome and:

1. Paste a Claude API key (console.anthropic.com → API keys).
2. Add 3–6 face photos per person, or use "Capture from camera".
3. Click "Test a chat now" to check the voice and mic, then "Arm it" and leave.

Keep the Mac plugged in with the lid open. If it still sleeps, run `caffeinate -d` in another Terminal tab.

## Privacy

Face matching runs entirely in the browser; photos and video never leave the Mac. Face data and the API key are kept in the browser's local storage. Chrome's speech recognition sends the microphone audio to Google to turn it into text, and that text is sent to Claude for the replies.
