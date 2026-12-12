---
name: send-to-teleprompter
description: "Use when the person asks to send a script to their teleprompter or iPhone, or has just finished a script they will film; also to change, list or read the scripts on their Teleprompter by Mr. Asad app."
---

# Send a script to the teleprompter

Teleprompter by Mr. Asad is an iPhone teleprompter. Its server keeps a library of the person's scripts and sends a
notification to their own iPhone when one arrives. Use the four tools below; they only ever reach the signed-in
person's own library and own iPhone.

## Sending a finished script

1. If the person has just finished a script they will film but did not ask to send it, offer once, in one line, to
   send it to their teleprompter. Send it only after they say yes.
2. Call send_script with a short title (up to 80 characters) and the text: the words they will say, as written.
   Headings, timestamps, speaker labels and stage directions can stay; the app removes them before showing it. The
   text holds at most 61440 bytes (about an hour of speech); a longer script goes as two parts with "Part 1" and
   "Part 2" in the titles.
3. If a call fails part way and you try again, pass the same idempotency_key both times so the script is saved once.
4. Tell the person in one line what the result says: the title, the word count, the read time, and the phone state.
   - notified: it is saved and a notification is on its way to their iPhone.
   - no_phone: it is saved; they see it once they sign in to the app on their iPhone with the same account.
   - notifications_off: it is saved and waiting in the app's Scripts list; notifications are off on the iPhone.
   - push_failed: it is saved; the notification did not go through, and the app shows it when opened.
   - review_account: it is saved on a review account, which gets no notification.

## Changing a script

1. Find the script's id: it is in the send_script result, or call list_scripts (newest first, 20 a page; pass
   next_cursor as cursor for the next page).
2. To change part of the text, read the whole of it first with get_script. It comes in pages of 15 KB; keep calling
   with next_cursor as cursor until next_cursor is null.
3. Call update_script with the id and the new title, the new full text, or both. The text replaces what is there;
   it is never added on to the end. Set notify to false only if the person asks for no notification.
4. Tell them in one line what changed and the phone state, as above.

## Finding a script

- "What's on my teleprompter?": call list_scripts and give the titles with their read times.
- "Show me the script": call get_script with its id and show the text as saved.

The tools do not send scripts to anyone else, post anywhere or touch videos. Videos stay on the iPhone.
