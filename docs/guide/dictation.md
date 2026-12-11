# Dictation

> English · [中文](./dictation.zh.md)

**Goalyx Dictation** is an add-on: you talk into a text field and what goes in is clear writing, without the ums, the repeats and the slips you corrected, laid out for that field. A licence carries it or not: **Settings → Licence** lists it under **Add-ons**, and without it no microphone shows anywhere. It works in Goalyx's pages, on this computer and on your other devices that open Goalyx over the tailnet, and in [Goalyx Office](./office.md). It does not work on the cloud's pages, in the `goalyx` command, or outside Goalyx.

## Setting it up

Open **Settings → Dictation** and choose the **speech engine** that turns your voice into words.

- **Local** (the default) runs on this computer, is free, and your audio never leaves it. Tick the **Languages you speak**: Goalyx recommends the model that covers them all. **Parakeet v3** covers 25 European languages, English among them. **SenseVoice** covers Mandarin, Cantonese, English, Japanese and Korean, mixed in one sentence too. **Whisper turbo** covers the rest (Malay, Thai, Vietnamese, Hindi and more), but it is slow on a computer without a graphics card: a minute of speech can take a minute to become words. Press **Install**: Goalyx downloads the speech runtime and the model (163 to 564 MB) from sherpa-onnx's own releases into the data folder, under `dictation/`, and checks every file before using it. Nothing downloads until you press Install. Until you choose a model, Goalyx uses the recommended one, or, while that one is not installed, an installed one that covers your languages. A language the model in use cannot hear is greyed. **Use this one** makes another model the one in use; **Remove** deletes an installed one.
- **OpenAI** (or Groq, or another OpenAI-compatible endpoint), **ElevenLabs**, **Gemini** and **Deepgram** run in the cloud with your own key, the one kept under **Settings → Tools & keys** (**Add a key** opens it). OpenAI can also use the key of a Codex account connected by API key. Each card shows the price per minute and what the service does with the audio; Goalyx always asks for the most private handling the service offers, and the card says what it cannot switch off.

**Test** on each card sends a second of silence through the engine and says whether it answered, and how fast.

![Settings, Dictation: the speech engines with their prices and what they do with audio, Local's languages and models, the keys to hold, Tidy with AI, Your words and the recent texts](images/settings-dictation.png)

## Talking

Click into a field you write prose in: a goal's description, a Conversation reply, an answer in the Inbox or the interview, a title. A microphone and a wand appear in its bottom-right corner. Fields for keys, passwords, links, numbers, searches and code never get them.

![A new goal's description field with the wand and the microphone in its corner](images/dictation.png)

- **Click the microphone**, talk, and click it again. Or **hold right ⌥** (right Alt) while you talk and let go when you are done. Recording starts once the key has been held 0.3 seconds on its own, so ⌥ shortcuts still type, and a key typed in the first second drops the recording; it never starts while an input method is composing. Where right Alt is AltGr and types characters (German or French keyboards on Windows and Linux), choose another key under **Hold to dictate** in Settings → Dictation.
- While you talk, the field shows a sound wave and the time. The words appear when you stop.
- One dictation lasts up to 10 minutes; a countdown shows in the last 30 seconds.
- **Esc** stops and puts nothing in.

The first time, the browser asks to use the microphone. A browser records only on a secure address: Goalyx at `localhost` on this computer, or its HTTPS address on the tailnet ([remote access](../operate/remote-access.md)). On any other address the microphone shows greyed, with the reason.

## What goes in

1. The words as you said them go in at the cursor, greyed, with **Tidying…**.
2. Goalyx's own rules take out fillers (um, uh, 嗯, 那个…), a word said twice, and a slip you corrected ("no wait", "I mean", "不对", "我是说"), keeping what you said after it.
3. With **Tidy with AI** on (the default), the writer model then writes your words for the field: paragraphs and lists for a goal's description, a short message for a reply, one phrase for a title. It writes in the language you spoke, never translates, and keeps your meaning. It usually takes a second or two.
4. The clean text takes the place of the greyed words. **Show original** beside the microphone puts back the words as you said them, for a minute or until you edit the field.

Esc while it tidies keeps the words as you said them. If the tidy fails, or adds a number, a link or a name you did not say, the rules' text goes in instead, with a short note. With Tidy with AI off, the rules alone run: instant and free.

## Voice commands

Click the **wand**, or hold right ⌥ and ⇧ together, and say what to do: "make this shorter", "turn it into a list", "write a reply that says Friday works". A command acts on the selected text; with nothing selected, on the whole field; in an empty field it writes new text from what the page is about (the goal's title and description, the Conversation's last messages, the Inbox item's question). Its text replaces what it acted on, and **Show original** brings that back. A command always uses the writer model, even with Tidy with AI off.

## Your words

Names and terms you want spelled right. Goalyx adds the open goal's title, its folder's name, the files it touched and the skills it uses by itself; add your own under **Your words** in Settings → Dictation. The tidy gets them all, and so does a cloud engine that takes hints. Soon after a dictation, if you change a word in it to one that looks like a name or a term, a small chip offers to add it: nothing is added unless you click **Add**.

## What it costs and what is kept

- Local costs nothing. A cloud engine charges its price per minute to your key; Goalyx records it under **Usage** as `dictation`.
- The tidy and commands run on the agent under **Who tidies** (the default agent's Write with AI model, unless you choose another). **Model** lists that agent's models as Models & limits does; **Another model id…** takes one typed. They show in Usage and **Reports** as dictation, count towards a subscription's limits like any other run, and are billed on an account connected by API key.
- Audio is never kept. The last 20 texts (the words as said and what went in) are kept on this computer, in `dictation/recent.json` in the data folder; Settings → Dictation lists them with **Copy** and **Clear all**.

## When the licence no longer carries it

The microphone leaves every field, in Goalyx and in Goalyx Office, and Settings → Dictation says why. Installed models, Your words and the recent texts stay, and **Remove** still works.
