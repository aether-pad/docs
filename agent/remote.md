# The agent remote

With the [agent remote](https://aether-app.xyz/agent) you can watch, chat with
and steer the agent on your Mac from your phone. The agent runs on the Mac;
the remote only talks to it. No Aether on your Mac yet?
[Download it](README.md#download-and-install).

## Pairing

1. On the Mac, open **Remote**, set the relay to `https://aether-app.xyz` and
   turn the link on. The Mac dials out; nothing opens on it.
2. Ask for a **pairing code**. The Mac shows the code and a QR code.
3. Scan the QR with your phone's camera: it opens aether-app.xyz/agent with
   the code filled in. Or open that page, sign in and type the code.
4. Check that the six digits on both screens match, then approve on the Mac.

A pairing code is valid for five minutes. You can pair up to five Macs per
account and remove a phone or browser at any time.

## What a phone may do

Everything is off until you switch it on at the Mac, one area at a time: chat,
trading, launches, the vault, approvals. A phone can never change its own
permissions.

## Sealed end to end

Your phone and the Mac talk through the relay, but every message is encrypted
between the two ends. The relay cannot read them and never stores them.

## Codes for big actions

Moving money, launching and other big actions from a phone need a six-digit
code from your authenticator app, which can only be added on the Mac. One code
unlocks big actions for the window you chose on the Mac; reloading the page
asks again. Limits set on the Mac cannot be loosened from the remote.

## Phone first

The remote is made for your phone: add it to your home screen. On a computer,
the agent page opens only after you turn on **Use on a computer** in the phone
app, which asks for an authenticator code.
