# 🎬 ভিডিও ডাউনলোডার Telegram Bot

YouTube, Instagram, TikTok, Facebook ভিডিও ডাউনলোড করার Telegram Bot।

---

## ✅ কীভাবে Deploy করবে (Step by Step)

### Step 1: এই Project GitHub-এ Upload করো

1. **github.com** এ যাও এবং login করো
2. উপরে **"+"** বাটনে click করো → **"New repository"**
3. Repository name দাও: `video-dl-bot`
4. **Public** রাখো
5. **"Create repository"** click করো
6. এরপর **"uploading an existing file"** click করো
7. `bot.py`, `requirements.txt`, `Procfile`, `README.md` — এই ৪টা file drag করে upload করো
8. **"Commit changes"** click করো

---

### Step 2: Koyeb-এ Deploy করো

1. **koyeb.com** এ যাও
2. **"Sign up"** করো (GitHub দিয়ে login করা সবচেয়ে সহজ)
3. Dashboard থেকে **"Create App"** click করো
4. **"GitHub"** select করো
5. তোমার `video-dl-bot` repository select করো
6. **"Add environment variable"** click করো:
   - Key: `BOT_TOKEN`
   - Value: তোমার BotFather-এর token (এখানে বসাও)
7. **Service type: Worker** select করো
8. **"Deploy"** click করো

---

### Step 3: Bot Test করো

1. Telegram-এ তোমার bot খোলো
2. `/start` লেখো
3. যেকোনো YouTube/Instagram/TikTok/FB লিংক paste করো
4. ভিডিও চলে আসবে! ✅

---

## ⚠️ গুরুত্বপূর্ণ

- Telegram-এ সর্বোচ্চ **50MB** ভিডিও পাঠানো যাবে
- **Private ভিডিও** ডাউনলোড হবে না
- শুধু **ব্যক্তিগত ব্যবহারের** জন্য

---

## 🤖 Bot Commands

| Command | কাজ |
|---------|-----|
| `/start` | Bot শুরু করো |
| `/help` | সাহায্য দেখো |
| (যেকোনো লিংক) | ভিডিও ডাউনলোড করো |
