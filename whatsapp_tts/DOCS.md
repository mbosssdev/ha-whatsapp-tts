# WhatsApp (TTS Calls)

Fork overlay of [moryoav/ha-addons](https://github.com/moryoav/ha-addons) (MIT) 3.5.0.
Adds outgoing WhatsApp calls that speak the opening message with **any Home Assistant
TTS engine** (Piper, Google Translate, Google Gemini/Cloud, Microsoft, ...) and then hang up.
No OpenAI account is needed.

## Setup
1. Pair a dedicated WhatsApp account in the Web UI (QR code or link code).
2. In the options set `voice_calls.calling_account` to that account (e.g. `default`)
   and `voice_calls.tts_engine` to a TTS entity, e.g. `tts.piper`.
3. Optional: `tts_language` (e.g. `de`) and `tts_repeat` (1-5, default 2).
4. Install the **WhatsApp** integration from the Marketplace.

## Use
```yaml
action: whatsapp.make_call
data:
  clientId: default
  to: "<lid of the callee>"
  message: "Dein Paket ist in Zustellung."
```
`agent_id` stays empty. Incoming calls are not answered in TTS mode.

## Allowed numbers (Web UI)
Open the Web UI → **Calls** → **Erlaubte Rufnummern**. Two lists, one number per line with country code:
- **Outgoing**: only these numbers can be called, also from automations. An empty list blocks all outgoing calls.
- **Incoming**: answered in addition to the `allowed_callers` option (only with a conversation agent).

The lists are stored in the add-on's `/data` and can only be changed from the Home Assistant Web UI,
not through the integration API.
