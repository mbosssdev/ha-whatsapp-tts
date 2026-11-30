# WhatsApp TTS Calls + Untis for Home Assistant

One download for two things:

- **WhatsApp (TTS Calls)** – Home Assistant app (add-on) based on [moryoav/ha-addons](https://github.com/moryoav/ha-addons) 3.5.0 (MIT).
  It places WhatsApp voice calls that read a message with any Home Assistant TTS engine (Piper, Google,
  Gemini, Microsoft …), without OpenAI. See [`whatsapp_tts/DOCS.md`](whatsapp_tts/DOCS.md).
- **Untis Benachrichtigungen** – bundled Home Assistant integration: WebUntis reminders via Telegram/WhatsApp/notify
  and WhatsApp calls that read homework, exams and the timetable – e.g. on the way home from school.
  The add-on installs and updates it automatically. See [`UNTIS.md`](UNTIS.md) (German).

Add this repository in Home Assistant: Settings → Apps → App store → ⋮ → Repositories →
`https://github.com/mbosssdev/ha-whatsapp-tts`, then install **WhatsApp (TTS Calls + Untis)**.

## Development

```bash
node --test tests/addon/untis.test.js                    # add-on installer
pip install pytest-homeassistant-custom-component && pytest  # integration
```
