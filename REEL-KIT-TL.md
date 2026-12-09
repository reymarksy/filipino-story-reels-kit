# 🎬 Filipino Story Reels Kit (Tagalog)
### Gumawa ng 3–4 minutong animated na Tagalog story reel gamit si Claude, sa isang prompt lang

Ikaw ang pipili ng kwento, si Claude ang gagawa ng script, ikaw ang magre-record ng boses, at si Claude ang mag-a-animate ng lahat: 3D characters, captions, sound effects at music.
Hindi mo kailangang marunong mag-edit ng video.

---

## 📦 Ano ang makukuha mo sa bawat reel

- 📝 **Script** na may 3 bahagi: script ng direktor, malinis na voice-over na handang kopyahin, at ang maikling kwento
- 🎥 **Vertical na video** (9:16, 1080×1920) na may 3D cartoon characters, captions na sabay sa bawat salita, sound effects at mahinang background music
- 🖼️ **Thumbnail**
- ✍️ **Caption para sa post mo**: isang makabuluhan at nakaka-inspire na pangungusap, kasama ang hashtags

---

## ✅ Mga kailangan mo (isang beses lang)

| Kailangan | Bakit | Paalala |
|---|---|---|
| Computer (Windows, Mac o Linux) | Sa computer mo mismo ire-render ni Claude ang video | Mas mabilis kung may gaming GPU pero hindi required. Sa karaniwang laptop, ilang oras ang isang reel |
| **Claude Code** (desktop app o terminal) + bayad na Claude plan | Si Claude ang gagawa ng lahat | [claude.com/claude-code](https://claude.com/claude-code) |
| **Boses para sa narration** | Kailangan ng narrator ang kwento | Gamitin ang [ElevenLabs](https://elevenlabs.io) (pumili ng boses na nagta-Tagalog), **o** i-record ang sarili mong boses sa phone sa tahimik na kwarto |
| **Background music** (MP3) | Pampa-mood sa ilalim ng boses | Gumamit lang ng music na may karapatan kang gamitin (YouTube Audio Library, royalty-free sites, o lisensyadong track). Puwedeng ma-mute o ma-block ang reel kapag copyrighted ang kanta |
| Mga 10 GB na bakanteng space | Para sa tools at video frames | |

---

## 🛠️ Step 1: Setup (isang beses lang, mga 15–30 minuto)

1. I-install ang **Claude Code** at buksan ito sa bago at walang lamang folder, halimbawa `my-reels`.
2. I-save ang **file na ito** sa folder na iyon bilang `REEL-KIT.md`. (Sa Notepad: i-paste, Save As, at gawing **All files** ang "Save as type", kung hindi ay magiging `REEL-KIT.md.txt` ito.)
3. Kopyahin ang prompt na ito, i-paste sa Claude Code at i-send:

```
I-set up ang computer na ito para sa paggawa ng animated story reels.

1. I-install ang Node.js 18+, Python 3.9+, ffmpeg, Git at Google Chrome kung wala pa.
2. I-install ang mga Claude skill na ito at ang mga kailangan nila:
   - https://github.com/thuann-vn/claude-3d-animated-shorts
     sa ~/.claude/skills/claude-3d-animated-shorts, tapos patakbuhin ang scripts/fetch-assets.sh
     at npm install sa loob ng engine/
   - https://github.com/artemnovitckii/claude-animation-skills (patakbuhin ang install.sh nito)
   - Ang Remotion skills: npx skills add remotion-dev/skills
3. I-check kung gumagana ang lahat sa pag-render ng maikling test clip.
Ipaliwanag ang bawat step nang simple at sabihan mo ako kapag tapos na.
```

4. I-restart ang Claude Code para ma-load ang mga bagong skill. I-type ang `/` at dapat makita mo ang `/claude-3d-animated-shorts` sa listahan.

> 💡 Kapag humingi si Claude ng permission para mag-install, basahin muna at i-click ang Allow. Ini-install lang niya ang mga tools na nakalista sa itaas.

---

## 🎬 Step 2: Gumawa ng reel (ang ISANG prompt)

Pumili ng kwento sa **Story Bank** sa ibaba, tapos i-send ito (palitan lang ang 3 linya):

```
Basahin ang REEL-KIT.md sa folder na ito at sundin ito nang eksakto.

STORY: #N3              (numero mula sa Story Bank, o i-paste ang sarili mong kwento)
MUSIC: music/bg.mp3     (ang lokasyon ng background music mo)
OUTRO TAGLINE:          (optional; iwanang blangko at si Claude ang gagawa)
```

## 🎙️ Step 3: I-record ang boses

Bibigyan ka ni Claude ng file na `script.md`. Hanapin ang bahaging **Clean VO**.

- **ElevenLabs:** i-paste ang Clean VO, i-generate, at i-download ang MP3.
- **Sariling boses:** basahin ang Clean VO nang dahan-dahan, malinaw at may damdamin. I-save bilang MP3.

I-drag ang file sa chat at sabihing: **"Heto na ang VO."**

## ⏳ Step 4: Maghintay, i-check, i-post

Gagawin ni Claude ang mga eksena, iche-check ang bawat shot, ire-render ang video at ihahalo ang audio. Puwedeng umabot ito ng ilang oras, kaya iwanang bukas at naka-charge ang computer.

Pagkatapos, makukuha mo ang video, thumbnail at caption post. Panoorin mo muna, tapos i-post na! 🎉

**Susunod na reel?** I-send lang: `Kit: story #7`

---

## ❓ Mabilisang ayos

| Problema | I-send ito kay Claude |
|---|---|
| Masyadong malakas ang music | "Masyadong malakas ang music. Hinaan mo sa ilalim ng boses at i-export ulit." |
| Hindi sabay ang captions | "Nauuna/nahuhuli ang captions sa bandang 1:20. I-sync ulit sa VO." |
| May pangit na shot (itim na frame, putol ang character) | "May mali sa shot sa 0:45. I-check sa contact sheet at ayusin." |
| Gusto ko ng ibang itsura | Palitan ang style: `/low-poly` para sa retro o nostalgic, `/roblox-story` para sa blocky at nakakatawa |
| Masyadong mabagal ang pag-render | "Mag-render ka muna ng low-resolution na preview para ma-check ko." |

---
---

# 🤖 PART 2: Instructions para kay Claude
*(Hindi mo na kailangang basahin ito. Si Claude ang susunod dito. Naka-English ito para eksakto ang mga technical na detalye.)*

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
- Talk to the user in Tagalog (this is the Tagalog kit).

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

Legend: 😂 Nakakatawa · 😢 Malungkot · 📚 May aral · 💛 Nakakataba ng puso

## ⭐ Mga tampok na kwento (ayon sa tema)

**N1. Ang Alkansya ni Bunso** (Story sa bunso) 😢💛
Laging humihingi si Bunso ng "pang-meryenda," kaya tinatawag siyang spoiled ng mga kapatid niya.
*Twist:* Sa birthday ni Nanay, binasag niya ang alkansyang kawayan na puno ng barya. Inipon niya ang bawat piso para sa bagong salamin ni Nanay, dahil nakita niyang naniningkit ito sa pagbasa ng presyo sa palengke.
*Aral:* Huwag husgahan ang humihingi; baka may binubuong regalo.

**N2. Parol na Papel** (Pasko noon at ngayon) 😢💛
*Noon:* maliit na bahay, parol na papel na gawa ni Tatay, sabay-sabay na kumakain ng pansit sa Noche Buena.
*Ngayon:* malaking bahay at LED na parol, pero lahat nakatutok sa phone o nasa abroad.
*Twist:* Nakita ng anak na binata ang lumang parol na papel at sinindihan ito. Si Lola, na may dementia, biglang naalala ang pangalan ng lahat at tinawag silang lahat sa hapag.
*Aral:* Hindi ang ilaw ang nagpapaliwanag ng Pasko kundi ang mga taong magkakasama.

**N3. "Ano Ba, Ma!"** (Pagsagot sa magulang) 😢📚
Laging sumasagot ang teenager na si Jomar: "Ano ba, Ma! Alam ko na 'yan!"
*Twist:* Makalipas ang dalawampung taon, ang anak niyang babae ang nagsabi sa kanya ng parehong mga salita. Nang gabing iyon, tinawagan niya ang nanay niya para humingi ng tawad. Sagot nito: "Matagal na kitang pinatawad, anak. Hinihintay lang kitang tumawag."
*Aral:* Ang bawat sagot mo sa magulang, babalik sa'yo balang araw.

**N4. Mother's Day Card para kay Papa** (Single parent) 😢💛
Nag-aral ang single dad na si Ramon na magtirintas ng buhok sa YouTube, mag-empake ng baon at manahi ng costume, pero palpak lahat. Pinagtatawanan ng mga kaklase ang magulong tirintas ng anak niya.
*Twist:* Sa Mother's Day program, nilagpasan ng anak niya ang lahat ng nanay at ibinigay ang card kay Papa: "Para sa tatay kong naging nanay din."
*Aral:* Ang pagiging magulang ay hindi nasusukat sa titulo kundi sa pagmamahal.

**N5. Ang Sobre ng Pulubi** (Story ng pulubi) 😢📚
Tuwing umaga, nagbibigay ang office worker na si Liza ng ₱20 kay Mang Teban sa hagdan ng simbahan, kahit medyo naiinis.
*Twist:* Nang mawalan siya ng trabaho at wala nang natira, inabutan siya ni Mang Teban ng sobreng may pangalan niya. Nasa loob ang bawat ₱20 na ibinigay niya, buo pa: "Itinabi ko, baka ikaw naman ang mangailangan."
*Aral:* Ang kabutihang ibinigay mo, may paraan para bumalik.

**N6. Bayani ng Sanaysay** (Anak na inaasahan ng pamilya) 😢💛
Doble ang shift ng panganay na si Joy habang patuloy na humihingi pa ang pamilya. Tahimik na siyang handang sumuko.
*Twist:* Sa isang video call, binasa ni Bunso ang nanalo niyang sanaysay sa school: "Ang Bayani Ko: Si Ate."
*Aral:* Ang sakripisyo mo, nakikita kahit hindi sinasabi.

**N7. Amoy Isda** (Si Mama, tindera sa palengke) 😢💛
Nahihiya si Nica dahil amoy isda si Mama, kaya pinakiusapan niya itong huwag nang pumunta sa graduation.
*Twist:* Nagtapos si Nica nang cum laude sa scholarship ng "Samahan ng mga Tindera." Pinondohan pala ito ni Mama at ng mga kapwa niya tindera na nag-iipon ng ₱5 araw-araw sa loob ng 4 na taon. Dumating ang buong palengke, suot ang kanilang mga apron.
*Aral:* Huwag ikahiya ang kamay na nagpaaral sa'yo.

**N8. Ang Pasyente sa Room 12** (Amang nang-iwan) 😢📚
Umalis si Tatay noong 9 na taon si Kuya. Si Kuya ang naging ama ng bahay, at kalaunan ay naging nurse.
*Twist:* May matandang maysakit na na-admit sa ward niya: si Tatay. Inalagaan siya ni Kuya nang hindi nagpapakilala, hanggang sa mabasa ni Tatay ang name tag niya. Sabi ni Kuya: "Hindi kita iniwan, 'Tay. Kasi ayokong maging katulad mo."
*Aral:* Ang pagpapatawad ay para sa kapayapaan mo, at doon natatapos ang siklo.

## 🇵🇭 50 Kwentong Pilipino na may Twist

**I. Pamilya**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 1 | Ang Listahan ni Lolo Ising | 😢📚 | Ang "listahan ng utang" ni Lolong kuripot → listahan pala ng mga taong lihim niyang tinulungan; ang huli ay ang graduation ng apo niya |
| 2 | Ang Sikretong Recipe ni Lola | 😂💛 | Pinag-aagawan ang recipe ng adobo → walang lamang sachet ng instant mix: "kayo ang kumakain nang sabay-sabay" |
| 3 | Ang Huling Text ni Tatay | 😢 | Puro ALL CAPS na "OK -TATAY" → puno ang drafts niya ng hindi naipadalang "I'M PROUD OF YOU ANAK" |
| 4 | Ang Remote | 😂😢 | Laging nawawala ang remote → itinago ni Lola (na nakakalimot na) kasama ng family photos, dahil ito ang nagpapasama-sama sa lahat |
| 5 | Si Ate | 😢💛 | Tumigil si Ate sa college para sa mga kapatid → tinawag siya ng valedictorian sa entablado, suot ang uniporme sa trabaho |
| 6 | Busog Pa Ako | 😢📚 | Laging "busog pa" si Nanay → makalipas ang mga taon, narinig ni Bunso ang sarili na sinasabi ito sa mga anak niya |
| 7 | Ang Pinakamahal na Tsinelas | 😢💛 | "Carlo Rainbow" dahil magkaiba ang tsinelas → hati sila ng kapatid niya sa iisang pares; ginaya ng buong klase |
| 8 | Fruit Salad ni Tito Jun | 😂💛 | Ang "Fruit Salad of Sadness" → iyon lang ang kaya ng walang trabahong Tito, pero hindi siya lumiban sa reunion |
| 9 | Ang Bike ni Kuya | 😂💛 | Ayaw ipahiram ni Kuya ang bike → lihim pala niyang inaayos bilang regalo kay Bunso |
| 10 | Tito Joke Time | 😂😢 | Mga corny na joke ni Tito → sa burol niya, ibinunyag ng mga nurse na ikinukwento niya ito sa mga batang may cancer tuwing Sabado |

**II. Paaralan**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 11 | Ang Multo sa Room 4-B | 📚💛 | May "multo" na sumasagot sa pisara → ang 60-anyos na janitor, na kalaunan ay nagtapos sa ALS |
| 12 | Walang Pasok | 😂😢📚 | Nagdarasal si Paolo ng bagyo → sa evacuation center, sinabi ni Ella na sa school lang siya nakakakain nang busog |
| 13 | Baon | 😢💛 | Hinahatian ni Nico ng baon ang mayamang kaklase → kasabay kumain lang pala ang kailangan ni Miguel |
| 14 | Group Project | 😂📚 | "Ghost ng Section C" → night-shift worker na walang load para ipadala ang tapos na niyang parte |
| 15 | Spelling Bee | 😂💛 | Sinadya ng magkaibigan na matalo → nanalo ang batang sumali lang para sa snacks |
| 16 | Si Ma'am Terror | 😢📚 | Pinakamahigpit na teacher → lihim palang nagbabayad ng exam fee ng mga estudyante sa loob ng 25 taon |
| 17 | Kodigo | 😂📚 | Naiwan sa bahay ang pinakamagandang kodigo → kabisado na niya lahat dahil sa paggawa nito |
| 18 | Perfect Attendance | 😢💛 | "Award lang sa pagpasok" → naglalakad si Lito ng 5 km at tumatawid ng ilog araw-araw; umiyak si Tatay |

**III. OFW**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 19 | Lag | 😢 | Laging putol-putol ang tawag ni Mamang OFW → nasa ospital pala siya, itinatago ang dextrose |
| 20 | Balikbayan Box | 😂😢 | Laman ng box ang bawat hiling sa tawag → kasama ang dog food ni Bantay, na patay na pala |
| 21 | Satellite Call | 😂💛 | Laggy na tawag ni Papang seaman → nasa tricycle lang pala siya sa labas |
| 22 | Tinapay sa Riyadh | 😢📚 | Mukhang mayaman sa FB photos → iyon lang ang isang day-off niya; ang iba, tinapay at tubig |
| 23 | Ang Kwarto ni Ate Nurse | 😢 | "Kwarto ni Ate" sa bagong bahay → umuwi siya sa edad na 52, hindi pa nakakatulog doon kahit minsan |
| 24 | Google Translate ni Lola | 😂💛 | Nakakatawang mali-maling translation → lihim palang nag-aral ng Tagalog ang mga apo para sa kanya |

**IV. Barangay**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 25 | Si Kulas, ang Tandang | 😂😢 | Kinaiinisang tandang na tumitilaok nang 2 AM → iniligtas ng tilaok niya ang kalye sa sunog |
| 26 | Bayad Po | 😂📚 | Naging "korte" ang jeep dahil sa ₱5 na sukli → nasa kabilang kamay lang pala ni Jun |
| 27 | Marites Network | 😂📚 | Si Aling Nena raw ay "nanalo sa lotto" → walang-wala pala; ang mga marites ang nag-organisa ng fundraiser |
| 28 | Zumba vs Basketball | 😂💛 | Agawan sa court → dahil sa brownout, nabuo ang "Zumbasketball" |
| 29 | Utang sa Fiesta | 😂📚 | Nangutang para sa engrandeng handaan → nandoon din ang lahat ng kapitbahay sa iisang 5-6 |
| 30 | Ang Sorbetero | 😢📚 | Sorbeterong laging nagtatama ng grammar → dating English teacher na walang pension |
| 31 | Bayanihan, Maling Lote | 😂📚 | Masayang bayanihan → sa lote ni Kapitan napunta ang bahay |
| 32 | Brownout | 💛📚 | Tatlong araw na brownout → nagkakilala ang magkakapitbahay; humiling pa ng isa ang isang bata |

**V. Pag-ibig at Pagkakaibigan**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 33 | Monthsary sa Halagang ₱50 | 😂💛 | ₱50 na date noong estudyante → mayaman na sila pero fishball pa rin ang pinipili |
| 34 | Love Letter sa Jeep | 😂 | "Ikaw na laging naka-pink" → para pala sa anak ng driver |
| 35 | Ang Payong | 💛 | Nagkasukob ang dalawang estranghero → makalipas ang mga taon, pareho nilang dala ang payong sa iisang mesa sa kasal |
| 36 | Libre Mo Naman | 😂😢 | Si "Kiko Libre" → nag-iwan ng mga sobreng pambayad sa bawat piso |
| 37 | Text Clan | 😂😢 | Reunion ng text clan noong 2000s → 4 lang sa 12 ang dumating; "Kita-kits tayo balang araw" |
| 38 | Ex sa Kasal | 😂 | Kinakabahang makita ang ex sa kasal → siya pala ang bride |
| 39 | Ang Huling Laro | 😢 | Naghiwalay ang magkaibigan noong bata → may nakabaong takip: "Ikaw pa rin taya" |
| 40 | Seatmate | 😂💛 | Magkaaway sa linya ng mesa → umiyak sa graduation at naging matalik na magkaibigan habambuhay |

**VI. Kultura**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 41 | Pamahiin sa Board Exam | 😂📚 | Sinunod ang lahat ng pamahiin → bumagsak; pumasa sa iisang ritwal: pag-aaral |
| 42 | Aswang sa Probinsya | 😂 | Puting mukha sa hatinggabi → si Lola na naka-face mask, palihim na kumukuha ng lechon |
| 43 | Tabo | 😂 | Na-flag ang tabo sa airport → bumili ng lima ang mga kapitbahay na Amerikano |
| 44 | Ang Nawawalang Santo Niño | 😂💛 | Nawawala ang Santo Niño → dinala ni Bunso sa show-and-tell, naka-Spider-Man costume |
| 45 | Noche Buena Countdown | 😂😢 | Away tungkol sa menu → pansit sa ospital, pinakapaboritong Noche Buena ni Nanay |
| 46 | Mano Po | 💛📚 | Vlogger na nangungutya sa "mano po" → dahil sa comments ng mga OFW, tumakbo siya kay Lola |

**VII. Buhay at Aral**
| # | Pamagat | Tono | Kwento → Twist |
|---|---|---|---|
| 47 | Ang Taxi Driver na Engineer | 😢📚 | "Mabagal" at madaldal na driver → siya pala ang engineer na gumawa ng Skyway na iyon |
| 48 | Ang Unang Sweldo | 😢💛 | Unang sweldo para sa phone → bagong sapatos para kay Tatay, isinusuot lang tuwing Linggo |
| 49 | Tindera ng Kakanin | 📚💛 | "Makalumang" tindera ng kakanin → napagtapos ang 4 na anak; leksyon sa negosyo |
| 50 | Ang Lumang Radyo | 😢 | Radyong puro static ni Lolo → may cassette sa loob ng pagkanta ni Lola ng "Dahil Sa Iyo" |

## 🏆 Magandang simulan
- **Nakakaiyak:** N3, N5, N7, N8, #1, #3, #19, #23, #39, #48, #50
- **Nakakatawa pero may puso:** #8, #10, #20, #21, #44, #45
- **Maraming aral:** N6, #11, #16, #29, #30, #47, #49

## 💡 Iba pang ideya (mas maikling AI/tech reels)
- **AI tools na nakakatipid ng oras:** "Kayang palitan ng libreng AI na ito ang ilang oras na trabaho," "5 AI tools na dapat alam ng lahat"
- **AI vs Tao:** "Kaya bang talunin ng AI ang isang professional designer?", "Kaya bang sagutin ng AI ang imposibleng puzzle na ito?"
- **Tagong AI features:** "99% ng tao, hindi alam na kaya ito ng ChatGPT"
- **Teknolohiya sa hinaharap:** AI robots, self-driving cars, AI sa healthcare, humanoid robots
- **AI scams at kaligtasan:** paano makilala ang AI voice, deepfake awareness, privacy tips
- **AI para sa dagdag na kita:** tools para sa freelancers (huwag mangako ng "guaranteed income")
- **Bagay na style para dito:** `/stick-figure`, `/zach-d-films`, `/graph`, `/breakdown`

---

## 🙏 Credits at mga lisensya
- **claude-3d-animated-shorts** ni thuann-vn (MIT), batay sa mromidev/claude-animated-shorts (MIT)
- **claude-animation-skills** (`/stick-figure`, `/zach-d-films`, `/low-poly`, `/graph`, `/map-route` at iba pa) ni Artem Novitckii (MIT)
- **Remotion:** libre para sa mga indibidwal at maliliit na team; kailangan ng company license ang malalaking kumpanya (tingnan ang remotion.dev/license)
- Mga ideya ng kwento: libreng gamitin sa sarili mong reels. Pakisulat ang sarili mong script; huwag kopyahin ang video ng iba.
- **Music at boses:** gamitin lang ang mga track at boses na may karapatan kang gamitin.
