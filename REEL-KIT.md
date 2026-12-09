# 🎬 Filipino Story Reels Kit
### Make a 3–4 minute animated Tagalog story reel with Claude, from one prompt

You pick a story, Claude writes the script, you record the voice, and Claude animates everything: 3D characters, captions, sound effects and music.
No video editing skills needed.

---

## 📦 What you get for every reel

- 📝 **A script** in 3 parts: the director's script, a clean voice-over ready to copy, and the short story
- 🎥 **A vertical video** (9:16, 1080×1920) with 3D cartoon characters, word-by-word captions, sound effects and soft background music
- 🖼️ **A thumbnail**
- ✍️ **A caption for your post**: one meaningful, inspiring sentence plus hashtags

---

## ✅ What you need (one time)

| You need | Why | Notes |
|---|---|---|
| A computer (Windows, Mac or Linux) | Claude renders the video on your machine | A gaming GPU helps but is not required. An average laptop takes a few hours per reel |
| **Claude Code** (desktop app or terminal) + a paid Claude plan | Claude does all the work | [claude.com/claude-code](https://claude.com/claude-code) |
| **A voice for the narration** | The story needs a narrator | Use [ElevenLabs](https://elevenlabs.io) (pick a voice that speaks Tagalog), **or** record yourself on your phone in a quiet room |
| **Background music** (an MP3) | Mood under the voice | Use music you have the rights to (YouTube Audio Library, royalty-free sites, or a licensed track). Copyrighted songs can get your reel muted or blocked |
| ~10 GB free disk space | Tools + video frames | |

---

## 🛠️ Step 1: Setup (only once, about 15–30 minutes)

1. Install **Claude Code** and open it in a new, empty folder, for example `my-reels`.
2. Save **this file** inside that folder as `REEL-KIT.md`. (In Notepad: paste, Save As, set "Save as type" to **All files**, or it becomes `REEL-KIT.md.txt`.)
3. Copy this prompt into Claude Code and send it:

```
Set up this computer for making animated story reels.

1. Install Node.js 18+, Python 3.9+, ffmpeg, Git and Google Chrome if they are missing.
2. Install these Claude skills and their dependencies:
   - https://github.com/thuann-vn/claude-3d-animated-shorts
     into ~/.claude/skills/claude-3d-animated-shorts, then run scripts/fetch-assets.sh
     and npm install inside engine/
   - https://github.com/artemnovitckii/claude-animation-skills (run its install.sh)
   - The Remotion skills: npx skills add remotion-dev/skills
3. Check that everything works by rendering a short test clip.
Explain each step simply and tell me when it's done.
```

4. Restart Claude Code so it loads the new skills. Type `/` and you should see `/claude-3d-animated-shorts` in the list.

> 💡 If Claude asks for permission to install something, read it and click Allow. It is installing the tools listed above.

---

## 🎬 Step 2: Make a reel (the ONE prompt)

Pick a story from the **Story Bank** below, then send this (change only the 3 lines):

```
Read REEL-KIT.md in this folder and follow it exactly.

STORY: #N3              (a number from the Story Bank, or paste your own story)
MUSIC: music/bg.mp3     (the path to your background music)
OUTRO TAGLINE:          (optional; leave blank and Claude writes one)
```

## 🎙️ Step 3: Record the voice

Claude gives you a file called `script.md`. Find the part called **Clean VO**.

- **ElevenLabs:** paste the Clean VO, generate, download the MP3.
- **Your own voice:** read the Clean VO slowly and clearly, with feeling. Save it as an MP3.

Drag the file into the chat and say: **"Here's the VO."**

## ⏳ Step 4: Wait, check, post

Claude builds the scenes, checks them, renders the video and mixes the audio. This can take a few hours, so leave the computer on and plugged in.

When it's done you get the video, the thumbnail and the caption post. Watch it once, then post it! 🎉

**Next reel?** Just send: `Kit: story #7`

---

## ❓ Quick fixes

| Problem | Send this to Claude |
|---|---|
| Music is too loud | "The music is too loud. Lower it under the voice and re-export." |
| Captions are off-time | "The captions are early/late around 1:20. Re-sync them to the VO." |
| A shot looks weird (black frame, character cut off) | "The shot at 0:45 looks wrong. Check it on a contact sheet and fix it." |
| I want a different look | Change the style: `/low-poly` for retro/nostalgic, `/roblox-story` for blocky and funny |
| Rendering is too slow | "Render a lower-resolution preview first so I can check it." |

---
---

# 🤖 PART 2: Instructions for Claude
*(You don't need to read this part. Claude follows it.)*

## Rules for every reel

### Script
- **Language:** Tagalog (natural and conversational, not deep or formal).
- **Length:** the VO runs **3:00 to 4:00 min** (about 420–560 words).
- End with a **twist + lesson**, then the **outro tagline**.
- Act as the **director** of the story.
- Write `reels/<slug>/script.md` with **3 parts**:
  1. **Script with VO**: scenes, shots, mood and SFX cues next to the VO lines
  2. **Clean VO**: plain narrator text only. No times, names or cues; ready to paste into ElevenLabs
  3. **Short Story Script**: the story as prose
- One narrator voice; fold dialogue in with short attributions ("sabi ni Nanay...").
- **Then STOP and wait for the user's VO file.** Never build scenes before the real voice exists.

### Video
- Vertical **9:16, 1080×1920, 30 fps, MP4**.
- **Style:** `/claude-3d-animated-shorts` unless the user names another. Add insert shots from other installed skills only where they fit (`/graph` for money or savings, `/map-route` for journeys, `/dan-koe` or `/minimalistic-graphics` for a reflective ending).
- Build the scenes in **three.js** and assemble in **Remotion** (captions, audio, export).
- **No shaking, no lag, no glitching:** smooth eased camera moves only, no random shake, no frame drops, no objects popping in or out.
- **Captions:** burned in, **Poppins or Arial**, **sentence case (never ALL CAPS)**, 1–3 words at a time, timed word by word to the real VO, in the lower third and clear of faces.

### Audio
- **The voice-over is always the loudest thing.**
- **Background music:** the file the user gave, kept soft.
- **SFX** that fit the scene (door, rain, footsteps, phone buzz, jeepney, rooster, crowd), also under the voice.
- **Targets:** VO about **-16 LUFS**; music + SFX about **-30 to -34 LUFS** after sidechain ducking (around 15 dB under the voice).

### Strictly NO
- No disclaimers, title cards or intro text, such as "A fictional family. Real events." or "Based on true events."
- No subtitles besides the VO captions, no watermarks, no text overlays.
- No narration saying the story is fictional or true.
- **The story starts at frame 0.** Text inside the world (phone screens, signs, letters) is fine.

### Deliverables (in `reels/<slug>/`)
1. `script.md` (3 parts)
2. `out/<slug>.mp4`
3. `out/thumbnail.png`: 1080×1920, the most emotional frame + a short Tagalog hook, no ALL CAPS
4. **Caption post:** 1 meaningful, inspiring sentence + 3–5 hashtags

## Build steps
1. **Word timings:** transcribe the VO with Tagalog speech recognition (e.g. faster-whisper, `language tl`) and align it to the script. This is slow on CPU, so start it first and build sets meanwhile.
2. **Scenes:** sets and a shot list in three.js, following the `/claude-3d-animated-shorts` skill.
3. **Check before the full render:** make a contact sheet with one frame per shot, then fix:
   - the camera inside a head, wall or prop (black frames, a huge hair blob)
   - props blocking a face (a phone over the mouth)
   - objects popping during moving shots, and swimming shadows
   - in 9:16 the frame is narrow, so keep characters near the center and pull the camera back for medium shots
4. **Render** the frames in the background.
5. **Audio:** build the SFX/ambience from the shot list, loudnorm the VO, and sidechain-duck the music and SFX under it.
6. **Remotion:** frames + VO + bed + captions → final MP4, plus a thumbnail still.
7. **Final check:** scan for glitches/pops at cuts, measure loudness, and confirm there is no intro or disclaimer text.

---
---

# 📚 PART 3: Story Bank

Legend: 😂 Funny · 😢 Sad · 📚 Educational · 💛 Wholesome

## ⭐ Featured stories (by theme)

**N1. Ang Alkansya ni Bunso** (Story sa bunso) 😢💛
Bunso always asks for "pang-meryenda," and his siblings call him spoiled.
*Twist:* On Nanay's birthday he breaks a bamboo alkansya full of coins. He saved every peso for her new eyeglasses, because he saw her squinting at the price tags in the palengke.
*Aral:* Huwag husgahan ang humihingi; baka may binubuong regalo.

**N2. Parol na Papel** (Pasko noon at ngayon) 😢💛
*Noon:* a small house, a paper parol made by Tatay, everyone together for noodles at Noche Buena.
*Ngayon:* a big house and LED parols, but everyone is on their phones or abroad.
*Twist:* The grown son finds the old paper parol and lights it. Lola, who has dementia, suddenly remembers everyone's names and calls them to the table.
*Aral:* Hindi ang ilaw ang nagpapaliwanag ng Pasko kundi ang mga taong magkakasama.

**N3. "Ano Ba, Ma!"** (Pagsagot sa magulang) 😢📚
Teen Jomar always talks back: "Ano ba, Ma! Alam ko na 'yan!"
*Twist:* Twenty years later, his daughter says the exact same words to him. That night he calls his mother to say sorry. She answers: "Matagal na kitang pinatawad, anak. Hinihintay lang kitang tumawag."
*Aral:* Ang bawat sagot mo sa magulang, babalik sa'yo balang araw.

**N4. Mother's Day Card para kay Papa** (Single parent) 😢💛
Single dad Ramon learns to braid hair from YouTube, packs baon and sews costumes, all badly. Classmates laugh at his daughter's messy braids.
*Twist:* At the Mother's Day program, she walks past every mother and gives her card to Papa: "Para sa tatay kong naging nanay din."
*Aral:* Ang pagiging magulang ay hindi nasusukat sa titulo kundi sa pagmamahal.

**N5. Ang Sobre ng Pulubi** (Story ng pulubi) 😢📚
Office worker Liza gives ₱20 to Mang Teban at the church steps every morning, half annoyed.
*Twist:* When she loses her job and has nothing left, he hands her an envelope with her name on it. Inside is every ₱20 she gave him, untouched: "Itinabi ko, baka ikaw naman ang mangailangan."
*Aral:* Ang kabutihang ibinigay mo, may paraan para bumalik.

**N6. Bayani ng Sanaysay** (Anak na inaasahan ng pamilya) 😢💛
Panganay Joy works double shifts while the family keeps asking for more. She is quietly ready to give up.
*Twist:* On a video call, Bunso reads his winning school essay: "Ang Bayani Ko: Si Ate."
*Aral:* Ang sakripisyo mo, nakikita kahit hindi sinasabi.

**N7. Amoy Isda** (Si Mama, tindera sa palengke) 😢💛
Nica is ashamed that Mama smells of fish and asks her not to come to graduation.
*Twist:* Nica graduates cum laude on a "Samahan ng mga Tindera" scholarship. It was funded by Mama and her co-vendors saving ₱5 a day for 4 years. The whole palengke shows up in their aprons.
*Aral:* Huwag ikahiya ang kamay na nagpaaral sa'yo.

**N8. Ang Pasyente sa Room 12** (Amang nang-iwan) 😢📚
Tatay left when Kuya was 9. Kuya became the father of the house and later a nurse.
*Twist:* An old, sick man is admitted to his ward: Tatay. Kuya cares for him without saying who he is, until Tatay reads his name tag. Kuya says: "Hindi kita iniwan, 'Tay. Kasi ayokong maging katulad mo."
*Aral:* Ang pagpapatawad ay para sa kapayapaan mo, at doon natatapos ang siklo.

## 🇵🇭 50 Filipino Stories with a Twist

**I. Pamilya**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 1 | Ang Listahan ni Lolo Ising | 😢📚 | Kuripot Lolo's "utang" notebook → a list of people he secretly paid for; the last entry is his grandson's graduation |
| 2 | Ang Sikretong Recipe ni Lola | 😂💛 | Relatives fight over the adobo recipe → an empty instant mix sachet: "kayo ang kumakain nang sabay-sabay" |
| 3 | Ang Huling Text ni Tatay | 😢 | ALL-CAPS "OK -TATAY" texts → his drafts folder is full of unsent "I'M PROUD OF YOU ANAK" |
| 4 | Ang Remote | 😂😢 | The remote keeps disappearing → Lola (forgetting things) kept it with family photos because it gathered everyone |
| 5 | Si Ate | 😢💛 | Ate quit college for her siblings → the valedictorian calls Ate on stage in her work uniform |
| 6 | Busog Pa Ako | 😢📚 | Nanay always "busog pa" → years later Bunso hears himself say it to his own kids |
| 7 | Ang Pinakamahal na Tsinelas | 😢💛 | "Carlo Rainbow" mismatched slippers → he shares one pair with his sister; the class copies it |
| 8 | Fruit Salad ni Tito Jun | 😂💛 | The "Fruit Salad of Sadness" → all jobless Tito could afford, but he never missed a reunion |
| 9 | Ang Bike ni Kuya | 😂💛 | Kuya never lends his bike → he was secretly restoring it as Bunso's birthday gift |
| 10 | Tito Joke Time | 😂😢 | Corny Tito jokes → at his wake, cancer-ward nurses reveal he told them to sick kids every Saturday |

**II. Paaralan**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 11 | Ang Multo sa Room 4-B | 📚💛 | A "ghost" solves blackboard problems → the 60-year-old janitor, who later graduates from ALS |
| 12 | Walang Pasok | 😂😢📚 | Paolo prays for typhoons → at the evac center, Ella says school was her only full meal |
| 13 | Baon | 😢💛 | Poor Nico shares baon with the rich kid → Miguel just needed someone to eat with |
| 14 | Group Project | 😂📚 | "Ghost ng Section C" → night-shift worker with no load to send his finished part |
| 15 | Spelling Bee | 😂💛 | Both best friends lose on purpose → a kid who came for snacks wins |
| 16 | Si Ma'am Terror | 😢📚 | The strictest teacher → secretly paid students' exam fees for 25 years |
| 17 | Kodigo | 😂📚 | The ultimate cheat sheet left at home → making it made him memorize everything |
| 18 | Perfect Attendance | 😢💛 | "Just for showing up" → Lito walks 5 km and crosses a river daily; Tatay cries |

**III. OFW**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 19 | Lag | 😢 | Choppy calls from OFW Mama → she was in the hospital, hiding the IV |
| 20 | Balikbayan Box | 😂😢 | The box holds every wish from calls → including dog food for Bantay, who already died |
| 21 | Satellite Call | 😂💛 | Laggy seaman Papa's call → he was calling from the tricycle outside |
| 22 | Tinapay sa Riyadh | 😢📚 | Rich-looking FB photos → his one rest day; the rest is bread and water |
| 23 | Ang Kwarto ni Ate Nurse | 😢 | "Kwarto ni Ate" in the new house → she comes home at 52, never having slept in it |
| 24 | Google Translate ni Lola | 😂💛 | Funny mistranslations → the grandkids secretly learned Tagalog for her |

**IV. Barangay**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 25 | Si Kulas, ang Tandang | 😂😢 | The hated 2 AM rooster → his crowing saves the street from a fire |
| 26 | Bayad Po | 😂📚 | The jeep "courtroom" over ₱5 change → it was in Jun's other hand |
| 27 | Marites Network | 😂📚 | "Lotto winner" Aling Nena → actually broke; the gossips organize a fundraiser |
| 28 | Zumba vs Basketball | 😂💛 | A turf war over the court → a brownout births "Zumbasketball" |
| 29 | Utang sa Fiesta | 😂📚 | Borrowing for a grand handaan → every neighbor is at the same 5-6 lender |
| 30 | Ang Sorbetero | 😢📚 | The grammar-correcting sorbetero → a former English teacher with no pension |
| 31 | Bayanihan, Maling Lote | 😂📚 | A proud bayanihan → the house lands on the kapitan's lot |
| 32 | Brownout | 💛📚 | A 3-day brownout → neighbors finally connect; a kid asks for another |

**V. Pag-ibig at Pagkakaibigan**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 33 | Monthsary sa Halagang ₱50 | 😂💛 | ₱50 student dates → rich years later, they still choose fishball |
| 34 | Love Letter sa Jeep | 😂 | "Ikaw na laging naka-pink" → for the driver's daughter |
| 35 | Ang Payong | 💛 | Strangers share an umbrella → years later both bring it to the same wedding table |
| 36 | Libre Mo Naman | 😂😢 | "Kiko Libre" → leaves envelopes paying back every peso |
| 37 | Text Clan | 😂😢 | A 2000s text clan reunion → only 4 of 12 come; "Kita-kits tayo balang araw" |
| 38 | Ex sa Kasal | 😂 | Dreading his ex at the wedding → she's the bride |
| 39 | Ang Huling Laro | 😢 | Childhood best friends part → a buried lid: "Ikaw pa rin taya" |
| 40 | Seatmate | 😂💛 | Desk-line rivals → they cry at graduation and become lifelong friends |

**VI. Kultura**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 41 | Pamahiin sa Board Exam | 😂📚 | Every pamahiin → she fails; she passes with one ritual: studying |
| 42 | Aswang sa Probinsya | 😂 | A white-faced figure at midnight → Lola in a face mask, sneaking lechon |
| 43 | Tabo | 😂 | The tabo flagged at the airport → American neighbors buy five |
| 44 | Ang Nawawalang Santo Niño | 😂💛 | The missing Santo Niño → Bunso's show-and-tell in a Spider-Man suit |
| 45 | Noche Buena Countdown | 😂😢 | Menu fights → noodles in the hospital, Nanay's favorite Noche Buena |
| 46 | Mano Po | 💛📚 | A vlogger mocks "mano po" → OFWs' comments make him run to Lola |

**VII. Buhay at Aral**
| # | Title | Tone | Story → Twist |
|---|---|---|---|
| 47 | Ang Taxi Driver na Engineer | 😢📚 | A "slow" chatty driver → the engineer who built that Skyway |
| 48 | Ang Unang Sweldo | 😢💛 | The first salary for a phone → new shoes for Tatay, worn only on Sundays |
| 49 | Tindera ng Kakanin | 📚💛 | An "outdated" kakanin vendor → put 4 kids through college; a business lesson |
| 50 | Ang Lumang Radyo | 😢 | Lolo's static radio → a cassette of Lola singing "Dahil Sa Iyo" |

## 🏆 Best picks to start with
- **Tearjerkers:** N3, N5, N7, N8, #1, #3, #19, #23, #39, #48, #50
- **Funny with heart:** #8, #10, #20, #21, #44, #45
- **Lesson-heavy:** N6, #11, #16, #29, #30, #47, #49

## 💡 More niche ideas (shorter AI/tech reels)
- **AI tools that save time:** "This free AI can replace hours of work," "5 AI tools everyone should know"
- **AI vs Human:** "Can AI beat a professional designer?", "Can AI solve this impossible puzzle?"
- **Hidden AI features:** "99% of people don't know ChatGPT can do this"
- **Future tech:** AI robots, self-driving cars, AI healthcare, humanoid robots
- **AI scams and safety:** spotting AI voices, deepfake awareness, privacy tips
- **AI for side income:** freelancer tools (never promise "guaranteed income")
- **Good styles for these:** `/stick-figure`, `/zach-d-films`, `/graph`, `/breakdown`

---

## 🙏 Credits and licenses
- **claude-3d-animated-shorts** by thuann-vn (MIT), based on mromidev/claude-animated-shorts (MIT)
- **claude-animation-skills** (`/stick-figure`, `/zach-d-films`, `/low-poly`, `/graph`, `/map-route` and more) by Artem Novitckii (MIT)
- **Remotion** is free for individuals and small teams; bigger companies need a company license (see remotion.dev/license)
- Story ideas: free to use for your own reels. Please write your own script; don't copy someone else's video.
- **Music and voices:** use only tracks and voices you have the right to use.
