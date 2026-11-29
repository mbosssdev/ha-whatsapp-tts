# Overlay on the published WhatsApp add-on image: adds TTS-only calls (no OpenAI).
FROM ghcr.io/moryoav/whatsapp-addon:3.5.0
RUN apk add --no-cache ffmpeg
COPY voice/calls.js voice/options.js voice/app.js /app/voice/
COPY voice/bridge/bridge.py /app/voice/bridge/bridge.py
