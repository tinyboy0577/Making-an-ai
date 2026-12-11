# AI Phone Assistant

A personal AI chatbot for your phone. It can:

- **Chat** with you like a normal AI assistant
- **Search the web** for current info (news, prices, anything recent)
- **Control your phone** — call a number, text someone, send an email, open maps/navigation, open a website, open the share sheet (to send to WhatsApp etc.), copy to clipboard, vibrate, get your location, or search the Play Store — just by asking in chat

It's a real Android app (built with Capacitor), using **your own Anthropic API key** — no middle-man, no subscription from this app itself. You only pay Anthropic for what you actually use.

## 1. Get an Anthropic API key

1. Go to **console.anthropic.com** and sign up / log in.
2. Create an API key (Settings → API Keys).
3. Add a little credit to the account — API usage is billed separately from any claude.ai subscription.

Keep this key private. Anyone who has it can spend your account's credit.

## 2. Build the APK on GitHub

1. Create a new repository on GitHub (private is fine).
2. Upload every file and folder from this zip into the repo, **keeping the folder structure** — including the hidden `.github` folder. On github.com: "Add file → Upload files" lets you drag the whole extracted folder in at once. If `.github` doesn't show up after dragging, create it manually: "Add file → Create new file", name it `.github/workflows/build.yml`, and paste in the contents of that file from the zip.
3. Open the **Actions** tab of the repo. The **Build Android APK** workflow should start automatically after your upload. If it doesn't, click it and press **Run workflow**.
4. Wait 5–10 minutes. A green check means it worked.
5. Open the finished run, scroll down to **Artifacts**, and download **app-debug-apk**. Unzip it to get `app-debug.apk`.

If a run fails (red ❌), open it, copy the error text from the failed step, and send it to me — I'll fix it.

## 3. Install it on your phone

1. Get `app-debug.apk` onto your phone (download it there directly, or transfer it).
2. Tap the file. Android will ask permission to install from this source the first time — allow it.
3. Open the app.

## 4. Set it up

1. Tap the ⚙️ icon.
2. Paste your Anthropic API key.
3. Optionally change the model (default is `claude-sonnet-5-5`) or give your assistant a name.
4. Tap **Save**, then start chatting — try "what's the weather like today" or "text [number] saying I'm on my way".

## Notes

- This is a **debug** build, meant for your own use — totally normal, it just isn't signed for the Play Store.
- Your API key stays on your phone and is sent only to Anthropic — nowhere else.
- Web search needs to be available/enabled on your Anthropic account. If a search fails, the assistant still chats normally.
- This is a fast, first version by design. Things like a custom icon, flashlight control, setting alarms, or opening specific apps by name would need more work — just ask if you want any of those added next.
