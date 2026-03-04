# Robo Dialer (public)

An open-source robo dialer. Enter a list of phone numbers and a message; the system calls each number and reads the message to the recipient.

## Web app (frontend)

A static, frontend-only web UI is included. No build step or backend required to try it.

### Run it

Open `index.html` in a browser (e.g. double-click, or `open index.html` on macOS).

### What it does

- **Phone numbers** — One number per line in the text area. Empty lines and lines starting with `#` are ignored.
- **Message** — The script that will be read to each recipient.
- **Prepare campaign** — Parses the form and shows a JSON payload preview. A future backend can accept this payload to run the campaign.

### Payload format (for backend)

The frontend produces (and a backend should accept) JSON like:

```json
{
  "phone_numbers": ["+1 555 123 4567", "+1 555 987 6543"],
  "message": "Hello, this is an automated message."
}
```

- `phone_numbers`: array of strings (E.164 or any format your dialer expects).
- `message`: string to be read or played to each recipient.

## License

OSS; see repository for details.
