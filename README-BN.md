# 7T7 AI — OpenAI API Starter

এটি 7T7 AI ওয়েবসাইটের একটি নিরাপদ server-backed starter project। Browser-এ OpenAI secret key পাঠানো হয় না।

## চালাতে যা লাগবে
- Node.js 22 বা পরের সংস্করণ
- OpenAI API key
- Node.js চালাতে পারে এমন hosting/server

## চালানোর ধাপ
1. ZIP extract করুন।
2. প্রজেক্ট ফোল্ডারে terminal খুলুন।
3. `npm install` চালান।
4. `.env.example` ফাইলের কপি করে `.env` নাম দিন।
5. `.env`-এ `OPENAI_API_KEY`-এর জায়গায় নিজের API key বসান।
6. `npm start` চালান।
7. ব্রাউজারে `http://localhost:3000` খুলুন।

## Hosting-এ
Hosting provider-এর Environment Variables/Secrets সেটিংসে `OPENAI_API_KEY` এবং চাইলে `OPENAI_MODEL` যোগ করুন। `.env` ফাইল বা API key কখনো public repository-তে upload করবেন না।

ডিফল্ট মডেল `gpt-6.3-astra`; আপনার API project-এ এই মডেল না থাকলে অনুমোদিত model ID দিয়ে `OPENAI_MODEL` পরিবর্তন করুন।

## গুরুত্বপূর্ণ
- ChatGPT subscription এবং API billing আলাদা।
- API ব্যবহারে খরচ হতে পারে; API dashboard-এ usage ও budget limit সেট করুন।
- API key এই চ্যাটে, ওয়েবসাইটের HTML/JavaScript-এ বা screenshot-এ শেয়ার করবেন না।
- Voice input browser-এর speech recognition-এর উপর নির্ভরশীল; সব browser/device-এ নাও চলতে পারে।
- এই starter-এ login, database, conversation history, native phone control বা realtime voice নেই।
