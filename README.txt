SALES AGENT (Instagram DM + comments) - SETUP GUIDE
====================================================

Ye kya karta hai
1. DM: customer ko jawab deta hai (pehle bolta hai ki wo AI hai), pata karta hai kaunsa agent chahiye.
   Kharidne, bargain ya shikayat par aapko Telegram par bulata hai aur us insaan ko 12 ghante jawab nahi deta.
2. Comments: achhe comment ko dhanyavad. Sawal, bura comment, spam: aapko Telegram par buttons ke saath.
3. Daam, deal aur paisa: kabhi agent nahi karta. Wo sirf aapka.
4. Telegram par /pause (rok do), /resume (chalu), /status.

Test ka nateeja: asli Instagram, Gemini aur Telegram se abhi nahi jancha gaya.
Sirf mock test (test.mjs) mein 18 checks pass hue. Asli par pehle chhote test karo.

Files
- worker.js    : agent ka code (ise mat badalna)
- config.js    : business ka text. Agent kabhi daam nahi batata, daam puchhne par aapko Telegram alert aata hai.
- wrangler.toml: Cloudflare ki setting
- test.mjs     : test (zaroori nahi)

STEP 1: GitHub par daalo
1. GitHub par naya PRIVATE repo banao.
2. Ye 4 files (worker.js, config.js, wrangler.toml, README.txt) upload karo.

STEP 2: Telegram bot (5 minute)
1. Telegram mein @BotFather kholo, /newbot likho, naam do. Wo ek TOKEN dega. Use sambhal ke rakho.
2. @userinfobot kholo, wo aapka numeric ID batayega (ye TG_OWNER_ID hai).
3. Apne bot ko khol ke Start dabao.

STEP 3: Cloudflare (free account)
1. cloudflare.com par account banao.
2. Workers & Pages mein "Create" > "Import a repository" chuno, aur apna GitHub repo jodo.
3. Storage / KV mein ek namespace banao (naam STATE). Worker ki Bindings mein use "STATE" naam se jodo.
   (Cloudflare ke menu ke naam badalte rehte hain. Atak jao to screenshot bhejna.)
4. Worker ki Settings > Variables and Secrets mein ye SECRET (Secret type) daalo:
   IG_VERIFY_TOKEN   = koi bhi lamba random text (aap khud likho)
   IG_APP_SECRET     = Meta app ka App Secret (step 4 ke baad)
   IG_TOKEN          = Instagram ka access token (step 4 ke baad)
   GEMINI_API_KEY    = Google AI Studio se free key
   TG_BOT_TOKEN      = BotFather wala token
   TG_OWNER_ID       = aapka numeric ID
   TG_WEBHOOK_SECRET = koi bhi lamba random text (sirf akshar aur number)
5. Deploy ke baad aapko worker ka link milega, jaise https://ai-sales-agent.NAAM.workers.dev

STEP 4: Telegram ko worker se jodo
Phone ke browser mein ye link kholo (apne asli naam daalkar):
https://api.telegram.org/botTG_BOT_TOKEN/setWebhook?url=https://WORKER_LINK/telegram/TG_WEBHOOK_SECRET
"ok": true aaye to ho gaya.

STEP 5: Meta (Instagram)
1. developers.facebook.com par developer account banao (free).
2. Naya App banao, aur usme "Instagram" (Instagram API with Instagram Login) add karo.
3. Apna Instagram Business account us app se jodo, aur access token banao (IG_TOKEN).
4. Webhooks mein Callback URL = https://WORKER_LINK/webhook, Verify token = IG_VERIFY_TOKEN.
   "messages" aur "comments" ko subscribe karo.
5. Apne hi page ke liye (app mein aapka role ho) badi approval meri jaankari mein zaroori nahi.
   Ye Meta ke official page par ek baar zaroor dekh lena.
6. Token kuch din ya mahine mein khatam hota hai. Khatam hone par jawab band ho jayega.
   Naya token banake Cloudflare mein IG_TOKEN badal do.

Free Gemini ke bare mein
- Free tier mein jo text jata hai, Google use apne products sudharne mein le sakta hai.
- Isliye abhi sirf apne page ki sales baat par chalao. Kisi client ka data ya password kabhi mat bhejna.
- Jab asli customers aane lagein: Google ki paid key GEMINI_API_KEY mein daal do. Code nahi badalna.
- Model ka naam Google AI Studio mein dekho. Alag model chahiye to GEMINI_MODEL naam ka variable daalo.

Suraksha
- Keys sirf Cloudflare Secrets mein. Code, GitHub, ya chat mein kabhi nahi.
- Telegram ke buttons sirf aapka ID dabaye to chalte hain.
- Roz ki limit (config.js) se AI ka kharcha bandh rehta hai.
