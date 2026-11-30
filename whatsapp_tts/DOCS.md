# WhatsApp (TTS Calls + Untis)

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
The add-on speaks up to 1000 characters. The `whatsapp.make_call` action of the WhatsApp integration still
limits `message` to 300 characters; longer texts need a caller that talks to the add-on directly
(e.g. [Untis Benachrichtigungen](https://github.com/mbosssdev/ha-untis-notify)).

## Call ended event
When a call ends the add-on fires the Home Assistant event `whatsapp_tts_call_ended`:

| Field | Meaning |
|---|---|
| `call_id` | Call ID |
| `direction` | `outgoing` or `incoming` |
| `to` | Target as passed to `make_call` (outgoing only) |
| `answered` | `true` if the callee picked up |
| `reason` | Why the call ended, e.g. `tts_finished`, `time_limit`, `remote_hangup` |
| `duration_seconds` | Seconds since the call was answered |

Example – call again in 5 minutes when nobody answered:
```yaml
triggers:
  - trigger: event
    event_type: whatsapp_tts_call_ended
    event_data: {direction: outgoing, answered: false}
actions:
  - delay: "00:05:00"
  - action: whatsapp.make_call
    data: {clientId: default, to: "{{ trigger.event.data.to }}", message: "Bitte zurückrufen."}
```
`agent_id` stays empty. Incoming calls are not answered in TTS mode.

## Allowed numbers (Web UI)
Open the Web UI → **Calls** → **Erlaubte Rufnummern**. Two lists, one number per line with country code:
- **Outgoing**: only these numbers can be called, also from automations. An empty list blocks all outgoing calls.
- **Incoming**: answered in addition to the `allowed_callers` option (only with a conversation agent).

The lists are stored in the add-on's `/data` and can only be changed from the Home Assistant Web UI,
not through the integration API.

## Untis Benachrichtigungen (bundled integration)
This add-on also installs the Home Assistant integration **Untis Benachrichtigungen**
(`/config/custom_components/untis_notify`): WebUntis reminders before/during/after lessons, timetable-change
alerts, and any number of scheduled WhatsApp calls or messages that read homework, exams and the timetable –
for example 10 minutes after school ends, on the way home.

1. Start the add-on. It copies the integration and shows a notification: **restart Home Assistant once**.
2. Settings → Devices & services → **Discovered** → *Untis Benachrichtigungen* → *Add*.
3. Add the numbers to call under **Calls → Allowed numbers → Outgoing**.

The integration talks to this add-on directly (calls up to 1000 characters, retries when nobody answers).
Turn the option `untis_integration` off to stop installing/updating it. Full guide (German):
<https://github.com/mbosssdev/ha-whatsapp-tts/blob/main/UNTIS.md>
