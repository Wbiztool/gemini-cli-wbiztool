# WbizTool for Gemini CLI and Antigravity CLI

Lets Gemini CLI or Antigravity CLI send WhatsApp and Telegram messages from your own number, read and answer your WbizTool inbox (Unibox) chats and manage reminders, through the WbizTool MCP server at `https://mcp.wbiztool.com/mcp`. Every send and inbox reply is previewed first and goes out only after your yes.

## Install

Gemini CLI:

```
gemini extensions install https://github.com/wbiztool/gemini-cli-wbiztool
```

Then run `/mcp auth wbiztool` and sign in to WbizTool in your browser.

Antigravity CLI:

```
agy plugin install https://github.com/wbiztool/gemini-cli-wbiztool
```

Then run `/mcp`, choose **wbiztool** and **Authenticate**, and sign in to WbizTool in your browser.

You choose on the sign-in page what the assistant may do (read only, send messages, inbox, which numbers). Disconnect at any time on https://wbiztool.com/ai-assistants/.

You need a WbizTool account with a connected number. AI assistants need a paid plan; inbox tools need the Unibox add-on.

## Only message people who expect it

WhatsApp bans numbers that send unsolicited or bulk messages. Read each preview before you confirm.

WbizTool also limits each number: 100 messages an hour and 1,000 a day. For 24 hours after a number is linked it sends one message every 3 minutes, and a number linked by QR code or pairing code sends at most 40 messages in that time, inbox replies aside. New numbers keep the 3-minute pace until they have sent 100 messages.

Docs: https://wbiztool.com/docs/mcp/
