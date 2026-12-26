# Unbound for Android

Unbound is a messenger for people who are near each other. It sends messages, photos, voice memos and games straight from phone to phone over Bluetooth. There is no account, no phone number and no server, and messages need no internet.

**This is an early test version.** Expect faults, and do not rely on it for anything important yet.

## What it does

- **Texts, photos and voice memos** to friends near you, one to one or in a group
- **Profile pictures** you choose in Profile. Friends you chat with save a copy on their devices. Both devices need a compatible version.
- **Local names** you can set or reset on another person's profile. These names stay on this phone.
- **Local pictures** for other people. Open their profile and choose **Set local picture**. Only you see it on this phone. **Reset picture** restores their current picture or initials.
- **Message notifications** with a Reply button. Tap a notification to open that chat, or reply right there.
- **Voice calls** over Wi-Fi or Bluetooth
- **Video calls** when both phones are on the same Wi-Fi. Where the Wi-Fi keeps phones apart, as in many hotels, an Android phone can open a direct link that an iPhone joins
- **Four in a Row** with a friend
- **Photo as text**: turns a small photo into text that you can send with another messenger, and back

## What it does not do

- It does not reach friends who are far away. Both phones have to be near each other, or on the same Wi-Fi for calls.
- It does not send anything over the internet, and it cannot call normal phone numbers or emergency services.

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

## Between two Android phones

At least one of the two needs Android 12 or newer. Older versions ask for your location before an app may look for phones over Bluetooth, and Unbound never uses your location.

## Is it private?

- **On the way:** what goes between two phones is encrypted, with the public library [vodozemac](https://github.com/matrix-org/vodozemac).
- **On your phone:** Unbound does not lock your chats yet. Whoever can unlock your phone and get at the app's files can read them.
- **In groups:** a friend who passes on a message for others can read it, as they are in the group too. Somebody in the group with a changed app could also write in another member's name.
- **Not checked from outside:** no independent expert has looked at it yet.
- It has no ads and no tracking, and it asks for no location.

**Updating to 0.1.4?** Install the new APK over the old one to keep your chats. A later storage upgrade will require a fresh install and adding each other again. So please keep nothing in it that you want to keep.

## Permissions

| It asks for | Because |
|---|---|
| Nearby devices | Finding your friends' phones over Bluetooth |
| Microphone | Calls and voice memos |
| Camera | Video calls |
| Notifications | Messages, and ringing when somebody calls |

## What was tested

The original 0.1 version was tried on one Moto G Power 2026 together with one iPhone 17 Pro Max: adding each other, texts, a photo, a voice call, a video call and Four in a Row. Two Android phones were tried only on emulators so far: adding each other, texts, a photo and a voice call. Other phones may behave differently.

## iPhone

An iPhone version is being tested. It is not public yet.

## Licences

Unbound uses open-source libraries. Their notices are in the app under **Settings > Licenses**, and in `licences.txt` on the release page.
