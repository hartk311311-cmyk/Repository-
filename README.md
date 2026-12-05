[server (1).js](https://github.com/user-attachments/files/35923555/server.1.js)
# Repository-// IVR server (Yemot HaMashiach "API" module format)
// Run: npm i express node-fetch fast-xml-parser form-data && node server.js
// Needs on the server: yt-dlp, ffmpeg
const express = require("express");
const { execFile } = require("child_process");
const { promisify } = require("util");
const fs = require("fs");
const path = require("path");
const crypto = require("crypto");
const { XMLParser } = require("fast-xml-parser");
const FormData = require("form-data");
const run = promisify(execFile);

const {
  YM_TOKEN,            // "0771234567:password" token of the phone system
  YM_FOLDER = "/ivr_tmp", // folder in the phone system for temp audio
  GOOGLE_KEY, GOOGLE_CX,  // Google Programmable Search
  YT_KEY,              // YouTube Data API v3
  SUNO_API_BASE,       // third-party Suno wrapper, e.g. https://your-suno-api (Suno has no official public API)
  PORT = 3000,
} = process.env;

const app = express();
const TMP = path.join(__dirname, "tmp");
fs.mkdirSync(TMP, { recursive: true });

// ---------- helpers: Yemot response format ----------
const clean = (s) => String(s).replace(/[=.,\-&\n\r]/g, " ").slice(0, 400);
const say = (t) => `t-${clean(t)}`;
const send = (res, body) => res.type("text/plain").send(body);
const readDigits = (res, prompt, name, max = 1) =>
  send(res, `read=${say(prompt)}=${name},,${max},1,10,Number,no,yes,no`);
const readSpeech = (res, prompt, name) =>
  send(res, `read=${say(prompt)}=${name},,,,7,Number,no,no,no,,,,,stt`); // speech-to-text input
const playText = (res, text, next = "go_to_folder=/") =>
  send(res, `id_list_message=${say(text)}&${next}`);
const playFile = (res, ymPath, next = "go_to_folder=/") =>
  send(res, `id_list_message=f-${ymPath}&${next}`);

// ---------- helpers: audio -> phone system ----------
async function toWavAndUpload(inputFile, name) {
  const wav = path.join(TMP, `${name}.wav`);
  // phone systems want 8kHz mono 16-bit wav
  await run("ffmpeg", ["-y", "-i", inputFile, "-t", "900", "-ar", "8000", "-ac", "1", "-acodec", "pcm_s16le", wav]);
  const form = new FormData();
  form.append("token", YM_TOKEN);
  form.append("path", `ivr${YM_FOLDER}/${name}.wav`);
  form.append("file", fs.createReadStream(wav));
  const r = await fetch("https://www.call2all.co.il/ym/api/UploadFile", { method: "POST", body: form, headers: form.getHeaders() });
  const j = await r.json();
  if (j.responseStatus !== "OK") throw new Error("upload failed: " + JSON.stringify(j));
  return `${YM_FOLDER}/${name}`; // path without extension, as Yemot expects
}
const idFor = (s) => crypto.createHash("md5").update(s).digest("hex").slice(0, 12);

// ---------- features ----------
async function googleSearch(q) {
  const u = `https://www.googleapis.com/customsearch/v1?key=${GOOGLE_KEY}&cx=${GOOGLE_CX}&num=3&lr=lang_iw&q=${encodeURIComponent(q)}`;
  const j = await (await fetch(u)).json();
  return (j.items || []).map((i, n) => `תוצאה ${n + 1}. ${i.title}. ${i.snippet}`).join(". ") || "לא נמצאו תוצאות";
}

async function youtubeAudio(q) {
  const u = `https://www.googleapis.com/youtube/v3/search?part=snippet&type=video&maxResults=1&key=${YT_KEY}&q=${encodeURIComponent(q)}`;
  const j = await (await fetch(u)).json();
  const id = j.items?.[0]?.id?.videoId;
  if (!id) return null;
  const name = "yt_" + id;
  if (fs.existsSync(path.join(TMP, name + ".wav"))) return `${YM_FOLDER}/${name}`;
  const out = path.join(TMP, name + ".m4a");
  await run("yt-dlp", ["-f", "bestaudio", "-o", out, `https://www.youtube.com/watch?v=${id}`]);
  return toWavAndUpload(out, name);
}

async function podcastAudio(q) {
  const s = await (await fetch(`https://itunes.apple.com/search?media=podcast&limit=1&term=${encodeURIComponent(q)}`)).json();
  const feed = s.results?.[0]?.feedUrl;
  if (!feed) return null;
  const xml = new XMLParser({ ignoreAttributes: false }).parse(await (await fetch(feed)).text());
  let item = xml.rss.channel.item;
  item = Array.isArray(item) ? item[0] : item;
  const url = item?.enclosure?.["@_url"];
  if (!url) return null;
  const name = "pc_" + idFor(url);
  const src = path.join(TMP, name + ".mp3");
  fs.writeFileSync(src, Buffer.from(await (await fetch(url)).arrayBuffer()));
  return toWavAndUpload(src, name);
}

async function sunoSong(prompt) {
  // Adapt to whichever Suno wrapper you use; this assumes POST /generate -> {id}, GET /status/:id -> {status, audio_url}
  const g = await (await fetch(`${SUNO_API_BASE}/generate`, {
    method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ prompt }),
  })).json();
  for (let i = 0; i < 40; i++) {
    await new Promise((r) => setTimeout(r, 5000));
    const s = await (await fetch(`${SUNO_API_BASE}/status/${g.id}`)).json();
    if (s.status === "complete") {
      const name = "suno_" + g.id;
      const src = path.join(TMP, name + ".mp3");
      fs.writeFileSync(src, Buffer.from(await (await fetch(s.audio_url)).arrayBuffer()));
      return toWavAndUpload(src, name);
    }
  }
  return null;
}

// ---------- the IVR flow ----------
// Yemot calls this URL on every step, adding the answers as query params.
app.get("/ivr", async (req, res) => {
  const { menu, gq, yq, sq, pq } = req.query;
  try {
    if (!menu)
      return readDigits(res, "לחיפוש בגוגל הקש 1. לחיפוש מוזיקה הקש 2. ליצירת שיר הקש 3. לפודקאסטים הקש 4", "menu");

    if (menu === "1") {
      if (!gq) return readSpeech(res, "אמור את נושא החיפוש", "gq");
      return playText(res, await googleSearch(gq));
    }
    if (menu === "2") {
      if (!yq) return readSpeech(res, "אמור את שם השיר או האמן", "yq");
      const f = await youtubeAudio(yq);
      return f ? playFile(res, f) : playText(res, "לא נמצא");
    }
    if (menu === "3") {
      if (!sq) return readSpeech(res, "תאר את השיר שברצונך ליצור", "sq");
      send(res, `id_list_message=${say("השיר בהכנה, ההמתנה עשויה להימשך כמה דקות")}`); // optional hold message
      const f = await sunoSong(sq);
      return f ? playFile(res, f) : playText(res, "יצירת השיר נכשלה");
    }
    if (menu === "4") {
      if (!pq) return readSpeech(res, "אמור את שם הפודקאסט", "pq");
      const f = await podcastAudio(pq);
      return f ? playFile(res, f) : playText(res, "לא נמצא");
    }
    return playText(res, "בחירה לא תקינה");
  } catch (e) {
    console.error(e);
    return playText(res, "אירעה תקלה, נסה שוב מאוחר יותר");
  }
});

app.listen(PORT, () => console.log("IVR server on :" + PORT));
