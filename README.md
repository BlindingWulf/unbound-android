# Unbound for Android

Unbound is a messenger for people who are near each other. It sends messages, photos, videos, files and games straight from phone to phone over Bluetooth. There is no account, no phone number and no server, and near each other messages need no internet.

**This is an early test version.** Expect faults, and do not rely on it for anything important yet.

## What it does

- **Texts, photos, videos, files and voice memos** to friends near you, one to one or in a group. Take a photo or video right from the chat, pick up to ten things at once, and add a comment
- **Very small voice memos**, if you choose it: with the setting "Smallest" a clear memo of 10 seconds takes about 2 KB. The voice is rebuilt from very little data, so words can be wrong, and the memo says so
- **Drawings** with your finger
- **Send later**: write now, and it goes out at the time you choose if your phone is on
- **Replies, reactions, corrections** of what you sent, **Undo Send**, and three dots while somebody is typing
- **Message effects**: hold the send button for Slam, Loud, Gentle, Invisible Ink, Balloons, Confetti, Fireworks and five more, or let single words move
- **Events**: a calendar you share with a friend or a group, with who is coming, notes and reminders
- **Games**: 20 of them, most with a friend or against the computer, among them Chess, Checkers, Corner Pocket, Hidden Fleet, Drop Four and Last Card, which 2 to 8 people can play in a group
- **Voice calls** over Wi-Fi or Bluetooth
- **Video calls** when both phones are on the same Wi-Fi, where you can also share your screen. Where the Wi-Fi keeps phones apart, as in many hotels, an Android phone can open a direct link that an iPhone joins
- **Your own look**: ten colors for your messages, profile pictures, and names and pictures for other people that only you see
- **Blocking**: somebody you block cannot message you or ask to be added again, and what they write in shared groups is hidden from you. You can take it back in the settings
- **Message notifications** with a Reply button, with or without the message text
- **Sealed messages through another app**: Unbound locks a message so that only your friend can read it, and you send it with any messenger you like
- **Friends who are far away**, if both of you use Tailscale's own app. This is off until you switch it on in the settings
- **Photo as text**: turns a small photo into text that you can send with another messenger, and back

## What it does not do

- By itself it does not reach friends who are far away. Both phones have to be near each other, or on the same Wi-Fi for calls.
- It sends nothing over the internet unless you switch on Tailscale or send a sealed message with another app yourself.
- It cannot call normal phone numbers or emergency services.

## Install it

You need a phone with Android 10 or newer (64-bit).

1. Open this page on your phone and download `Unbound.apk` from [Releases](../../releases/latest).
2. Open the file. Android asks whether you allow installing from this source. Allow it for this one time.
3. Open Unbound, choose a name, and allow what it asks for. It works without the camera and the microphone too, only calls and voice memos need them.

This is not a store version, so Android may warn you about it, and it does not update itself. To check that the file is the one from here, compare its SHA-256 with the one on the release page.

## Add a friend

1. Hold the two phones close together and open **Add someone** on one of them.
2. After a moment the other phone shows "Somebody near you wants to add you." Tap **Add someone** there.
3. Both phones show a number of 12 digits. Compare all of it. Tap **They match** on both only if it is the same. If one of them shows a name instead, tap **Add** next to it.

That number is what keeps strangers from getting in between, so please really compare it.

Or use the code: tap **Scan a code** under **Add someone** on one phone and scan the code that the other one shows. One of you is enough, and there is no number to compare.

## Between two Android phones

At least one of the two needs Android 12 or newer. Older versions ask for your location before an app may look for phones over Bluetooth, and Unbound never uses your location.

## Is it private?

- **On the way:** what goes between two phones is encrypted, with the public library [vodozemac](https://github.com/matrix-org/vodozemac).
- **On your phone:** Unbound does not lock your chats yet. Whoever can unlock your phone and get at the app's files can read them.
- **In groups:** a friend who passes on a message for others can read it, as they are in the group too. Somebody in the group with a changed app could also write in another member's name.
- **Not checked from outside:** no independent expert has looked at it yet.
- It has no ads and no tracking, and it asks for no location.

**Updating to 0.1.10?** Install the new APK over the old one to keep your chats. Both people need 0.1.9 or newer for the small voice memos. Friends with 0.1.7 or 0.1.8 go on getting memos that their app can open. A later storage upgrade may still require a fresh install and adding each other again. So please keep nothing in it that you want to keep.

## Permissions

| It asks for | Because |
|---|---|
| Nearby devices | Finding your friends' phones over Bluetooth |
| Microphone | Calls and voice memos |
| Camera | Video calls, photos and videos you take in a chat, and scanning a friend's code |
| Sharing your screen | Only when you start it in a video call. Android asks each time |
| Notifications | Messages, reminders of events, and ringing when somebody calls |
| Exact alarms (no question) | Send later and reminders, on time |
| Start with the phone (no question) | Setting those alarms again after a restart |

## What was tested

Tried between one Moto G Power 2026 and one iPhone 17 Pro Max over Bluetooth, in one room. With 0.1.7: texts, replies, corrections, photos, drawings, a game, an event, and Send later. With test versions of 0.1.8: adding a friend with the 12 digits, a text, a photo, a drawing, reactions, eight of the twelve effects, sealed messages, and voice calls over Bluetooth. With a test version of 0.1.9: voice memos at three sizes in both directions, made from a recorded voice. **0.1.10 has not run on a real phone yet.** Its screens were tried in a simulated Android 10.

**Only tried on emulators or in simulations:** two Android phones, groups, videos, calls over Wi-Fi, sharing the screen, Undo Send, words that move, and messages that a friend carries to somebody else. Friends far away through Tailscale and scanning a code with a real camera were not tried between real phones. Nobody has spoken a very small voice memo into a real microphone or judged by ear how it sounds yet. Updating from 0.1.8 to 0.1.9 kept the chats on an emulator. For 0.1.10 only the part that stores the chats was tried: it opened chats of 0.1.9 with every message. Other phones may behave differently.

**Known faults**

- A photo usually takes about 4 seconds over Bluetooth. In one evening it took 32 seconds, perhaps because the phone was connected to a second one at the same time. We do not know for sure yet.
- Videos and files can be up to 31 MB, and over Bluetooth a large one takes many minutes.
- In a group game everybody waits for whoever's turn it is. Nobody can be skipped yet.

## iPhone

An iPhone version is being tested. It is not public yet.

## Licences

Unbound uses open-source libraries. Their notices are in the app under **Settings > Licenses**, and in `licences.txt` on the release page.
