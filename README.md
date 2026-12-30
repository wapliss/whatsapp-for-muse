<p align="center">
  <img src="icon.png" alt="Wapliss logo" width="110" />
</p>

<h1 align="center">WhatsApp for Muse: connect Meta Muse to your own chats</h1>

<p align="center">
  <strong>Let Muse, Meta's AI agent, read, summarize and answer your WhatsApp, always with your approval.</strong><br />
  One message in Muse, one sign-in. No server to run, no WhatsApp Business API.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/remote%20MCP-Streamable%20HTTP-25D366" alt="Remote MCP server, Streamable HTTP" />
  <img src="https://img.shields.io/badge/auth-OAuth%202.1-555" alt="OAuth 2.1" />
  <img src="https://img.shields.io/badge/plan-free-brightgreen" alt="Free plan" />
  <img src="https://img.shields.io/badge/license-MIT-128C7E" alt="License: MIT" />
</p>

<p align="center">
  <a href="https://wapliss.com/muse?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse">Muse guide</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#example-prompts">Prompts</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#español">Español</a>
</p>

> **Read the full article:** [How to connect Meta Muse to your WhatsApp chats](https://wapliss.com/en/blog/connect-whatsapp-to-meta-muse?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse)
> **Main repository:** [wapliss/wapliss](https://github.com/wapliss/wapliss), with every assistant and the full tool list.

---

## Can Muse read my WhatsApp?

**Not on its own.** In many countries you can chat *with* Muse on WhatsApp, but that only shows Muse that one conversation. To work with the rest of your chats it needs a connector.

[Wapliss](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse) is that connector: a hosted [MCP](https://modelcontextprotocol.io/) server for your own WhatsApp number. You link your phone once with a QR code, approve Muse, and it can look up what people told you, summarize groups, read transcribed voice notes and send the replies you confirm.

| | |
| --- | --- |
| Server URL | `https://wapliss.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with dynamic client registration and PKCE: no keys to copy |
| Tools | 22: seven read, fifteen send or act on messages |

## Quick start

Do it in this order. If Muse opens the sign-in before you have an account, you will need to ask it to connect again.

1. **Create your account** at [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse). No credit card.
2. **Link your phone:** WhatsApp → **Linked devices** → **Link a device**, then scan the QR code. Stay signed in to Wapliss in the browser you use for Muse.
3. **Ask Muse for the connector.** Open a new chat in Muse and paste this ([`connect-prompt.txt`](connect-prompt.txt)):

   ```text
   Create a custom connector named Wapliss for this remote MCP server:
   https://wapliss.com/mcp (streamable HTTP, OAuth sign-in).
   Open the sign-in so I can approve it, then list its tools.
   ```

4. **Approve access** on the page that opens. Check that the address starts with `wapliss.com`. Never type a password or a key into the chat.
5. **Try it:** *"Use Wapliss to check my latest WhatsApp messages. Who is waiting for a reply? Don't send anything."*

Muse has no form for adding a server address: custom connectors are requested in the chat. See Meta's page, [How Muse works with Connectors](https://www.meta.com/help/superintelligence/1687253048996149/).

### Muse Code (terminal)

Muse Code reads MCP servers from `~/.config/muse/settings.json`. Add the `wapliss` entry from [`muse-code-settings.json`](muse-code-settings.json), keeping any settings you already have:

```json
{
  "schema_version": 1,
  "mcp_servers": {
    "wapliss": {
      "transport": "streamable_http",
      "url": "https://wapliss.com/mcp"
    }
  }
}
```

Then sign in:

```bash
muse mcp login wapliss
```

This part follows the public documentation for Muse Code; we have not tested it on every version. If something differs on yours, please [open an issue](https://github.com/wapliss/whatsapp-for-muse/issues).

## Example prompts

| Goal | Ask Muse |
| --- | --- |
| Catch up | "Show me my latest WhatsApp messages and who is waiting for me" |
| Summarize a group | "Summarize today's messages in the project group: decisions, dates and what I have to do" |
| Chat to calendar | "Find the date I agreed on with Laura and add it to my calendar" |
| Follow up | "Which clients wrote this week and haven't heard back from me?" |
| Voice notes | "What did Diego ask for in his voice notes today?" |
| Another language | "Draft an answer to Marie in French and show it to me first" |
| Send a file | "Send this PDF to Laura: https://example.com/quote.pdf" |

More ideas: [whatsapp-ai-prompts](https://github.com/wapliss/whatsapp-ai-prompts).

## What Muse can do (22 tools)

| Area | Tools |
| --- | --- |
| Chats and groups | `get_chats`, `get_chat_history`, `get_message`, `get_group` |
| Latest activity | `get_last_incoming_messages`, `get_last_outgoing_messages` |
| Send | `send_text_message`, `send_image`, `send_document`, `send_audio`, `send_video`, `send_location`, `send_contact`, `send_poll`, `forward_messages` |
| Reply and manage | `reply_message`, `send_reaction`, `edit_message`, `delete_message`, `mark_read`, `set_typing` |
| Account | `get_account_status` |

Voice notes of up to 10 minutes arrive as text and photos get a short description. The free plan includes 200 reads per day, 10 full files per week and 100 messages per day to up to 3 contacts. See the [plans](https://wapliss.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse).

## Security

- **You approve what is sent.** Tools that send or delete messages are marked as sensitive. Keep approvals on in Muse's settings.
- **OAuth, not passwords.** Muse never sees your Wapliss password, and this repository contains no credentials.
- **Encrypted.** WhatsApp session credentials are stored with AES-256-GCM.
- **Revocable.** Disconnect Muse at any time from your Wapliss dashboard.
- **No bulk or unsolicited messaging.**
- Meta does not review custom connectors, so check who runs any connector before you approve it. Ours: [Security and privacy](https://wapliss.com/security).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The sign-in page opened and then nothing happened | Sign in to Wapliss, go back to Muse and ask it to connect again |
| `account_awaiting_qr` or "no phone linked" | Scan the QR code at [wapliss.com/app/connect](https://wapliss.com/app/connect) |
| `account_disconnected` | WhatsApp closed the session: scan the QR code again |
| `chat_not_found` | Use the exact chat name, or the number with country code |
| `plan_limit` | You reached a free plan limit (3 chats, last 30 days, daily reads) |
| `new_contact_limit` | You messaged too many people who never wrote to your number (30 per hour, 100 per day). Wait the time indicated |
| Empty tool list | Check the address, `https://wapliss.com/mcp`, and ask Muse to reconnect |

## FAQ

**Is it free?** Wapliss has a free plan with no credit card: one number, 3 chats you choose and the last 30 days. Muse has its own terms and plans.

**Do I need the WhatsApp Business API?** No. It works with the WhatsApp or WhatsApp Business number you already use.

**Where is Muse available?** Meta is opening it country by country. If it is not in yours yet, the same Wapliss account works with [Claude](https://github.com/wapliss/whatsapp-for-claude), [ChatGPT](https://github.com/wapliss/whatsapp-for-chatgpt), [Gemini](https://github.com/wapliss/whatsapp-for-gemini) and [others](https://github.com/wapliss/wapliss).

**Is this an official Meta or WhatsApp product?** No. Wapliss is an independent service that connects as a linked device, like WhatsApp Web. WhatsApp can restrict accounts that use unofficial apps, especially for spam. Use it for your own conversations.

---

## Español

**Conecta Muse, la IA de Meta, con tu propio WhatsApp.** Hablar con Muse dentro de WhatsApp no le muestra tus otros chats. Con Wapliss puede leerlos, resumir grupos, entender notas de voz y enviar las respuestas que tú apruebes.

1. Crea tu cuenta en [wapliss.com](https://wapliss.com/?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse) y vincula tu número: WhatsApp → **Dispositivos vinculados** → **Vincular un dispositivo**.
2. Deja abierta la sesión de Wapliss en el navegador donde usas Muse.
3. Abre un chat nuevo en Muse y pega:

   ```text
   Crea un conector personalizado llamado Wapliss para este servidor MCP remoto:
   https://wapliss.com/mcp (streamable HTTP, inicio de sesión con OAuth).
   Abre el ingreso para que lo apruebe y después muéstrame sus herramientas.
   ```

4. Aprueba el acceso en la página de `wapliss.com` y pide: *"Usa Wapliss y dime quién espera una respuesta en mi WhatsApp. No envíes nada."*

Guía completa: [wapliss.com/muse](https://wapliss.com/muse?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse) · Artículo: [Muse, la IA de Meta, ahora puede trabajar con tu WhatsApp](https://wapliss.com/blog/muse-de-meta-y-tu-whatsapp?utm_source=github&utm_medium=readme&utm_campaign=whatsapp-for-muse)

---

## Credits and trademarks

Created and maintained by [NetDigitalTech LLC](https://netdigitaltech.com/), owner of [Wapliss](https://wapliss.com/). Support: [open an issue](https://github.com/wapliss/whatsapp-for-muse/issues) or commerce@netdigitaltech.com.

Muse, Meta and WhatsApp are trademarks of Meta Platforms, Inc. Wapliss is an independent service and is not affiliated with, sponsored or endorsed by Meta or WhatsApp.

Released under the [MIT License](LICENSE).
