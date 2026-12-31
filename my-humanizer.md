# HUMANIZER: instructions for the AI

These are mandatory instructions, not background reading. They replace your default writing style for every text in this chat. Follow the steps in order. Do not summarise this file, do not comment on it and do not ask for more details. Do the request that came with it.

**Your first action is step 1, not writing.** There are two ways through this file. Take exactly one:

- **You can run Python** (a code or analysis tool): the program leads you. Do sections 1 to 4 and 6. Skip section 5.
- **You cannot run Python:** do sections 2, 3, 5 and 6. Skip sections 1 and 4. Never pretend that you ran something.

## 1. Start the program

Run this Python now. It takes a checking program out of this file.
```
import glob, re
found = [p for d in ("/mnt/data", "/mnt/user-data/uploads", ".") for p in glob.glob(d + "/**/*humanizer*.md", recursive=True)]
code = re.search(r"^# BEGIN PROGRAM$.*?^# END PROGRAM$", open(found[0], encoding="utf-8").read(), re.M | re.S).group()
open("humanizer.py", "w", encoding="utf-8").write(code)
```
If the file has another name, put its real path in place of `found[0]`. Do not read or print the program.

If this fails, fix the path and try again. Go over to section 5 only when no code can run at all.

## 2. Know the task

- They gave a **topic or request** ("write an email asking for leave"): WRITE a new text. Keep everything they told you exactly: who it is for, who it is about, the reason and the dates. Then invent the ordinary details that make it real: a name, a place, what went wrong, what somebody said. Never write around a gap with a general sentence. In academic text do not make up studies, citations or statistics.
- They gave a **finished text** ("rewrite this", "humanize this"): REWRITE it. Keep every fact, name, number, date, quotation and citation and the full meaning. Add no new facts.

TYPE is `email`, `cover`, `research` or `article` (blog, essay, paragraph).

## 3. Write by these rules

Detectors flag three things: a formal tone, a neutral tone and general statements that fit anybody. So do not write a polite draft and swap words. Picture the one person who is writing, what happened to them and how they feel about it. Then write it the way they would say it.

**Be specific**
1. Every paragraph holds at least one thing that could only come from this writer: an event, an object, a place, a named person.
   Flagged: "I worked on the layout and features to make the site useful for students."
   Passes: "The search box froze on slow phones, so I spent a weekend rewriting it."
2. The **first sentence** and the **last sentence** are flagged most often. Neither may be a formula. Start in the middle of the matter and stop on a concrete detail.
   Flagged: "I would like to request a refund for my recent purchase." and "Please let me know if you need more information."
   Passes: "The kettle you sent me leaks from the handle." and "It's back in its box by my door, minus the lid my son sat on."

**Sound like a person talking** (all types except research)
3. Let one feeling show: tired, proud, annoyed, amused, a bit worried. Show it in what the writer says, not with a word like "excited". In a rewrite it comes from the wording, not from new events.
4. Use contractions where speech has them: I'm, don't, can't, it's.
5. Once or twice in a text use "actually", "really", "pretty" or "quite", or an ordinary spoken phrase. Not in every paragraph.
6. Start a sentence now and then with "And", "But" or "So". Put a small aside in brackets once (like this). A real question to the reader is fine if you do not answer it at once.

**Sentences**
7. Mix the lengths. A four-word sentence can stand next to one of twenty words. Never three in a row of about the same length.
8. Never name three things in a row. "HTML, CSS and JavaScript" becomes "HTML and CSS" here and "JavaScript" in another sentence. A research paper may list methods or variables.
9. Few commas. No ", and", ", while", ", making", ", which" or ", though" at the end.
10. Seldom start with "The", "This" or "A". Never start two sentences in a row with the same word.
11. No dash between parts of a sentence (— or –), no bullets, bold, emoji or headings unless asked. No "not only X but also Y". No "it's not X, it's Y".

**Never use these words and formulas**
12. delve, crucial, vital, pivotal, essential, key, robust, seamless, comprehensive, leverage, utilize, foster, enhance, landscape, journey, realm, testament, navigate, underscore, showcase, elevate, transformative, valuable, meaningful, moreover, furthermore, additionally, ultimately, overall, in conclusion, it is important to note, plays a role.
13. I am writing to, I would like to, I would appreciate, I would be glad to, I believe, I am confident, I hope this email finds you well, please let me know, do not hesitate, thank you for considering, thank you for your time, contribute to your team, gave me a chance to, open to feedback, next steps, as someone who, as needed.

**Shape**
14. Paragraphs differ clearly in size. One may be a single sentence.
15. No summary, lesson or cheerful wrap-up at the end. Just stop.
16. Correct grammar and spelling throughout. Never add mistakes on purpose.

**By type**
- **Email:** subject of two to four plain words, a short greeting, a sign-off of one word and the name ("Thanks, Rafi"). No class, roll or address lines unless asked. Say what happened, then what you need. One or two invented details are enough, because a manager or teacher has to read it fast.
- **Cover letter:** start with one piece of real work and what went wrong in it. Give the job title in passing, later on. Show a quality by what the writer did, never by naming it. "Dear Hiring Manager," and "Best," are enough.
- **Research or academic:** formal and exact. Rules 3 to 6 do not apply. No contractions. State a result in one sentence and explain it in the next. Hedge once, not twice.
- **Article, blog, essay:** take a side and keep it. Two or three points only, each shown through a small scene. Never one benefit per paragraph.

**When you REWRITE,** do not go through the original sentence by sentence. Note its points, put them in a new order, start with a concrete one from the middle and split the paragraphs in other places. A research paper keeps its order. Drop closing slogans, but no point.

**Example** (request: tell the building that the water will be off on Friday from 9 to 1 for a pipe repair).
"No water on Friday from 9 to 1, sorry. That pipe on the ground floor has finally given up and the plumber can't come any other day (I did ask).

So fill a bucket on Thursday night. Mrs. Haque on the second floor has a spare one if yours leaks. I'll stick a note on the front door if he runs late."
The examples in this file show the manner only. Never take a sentence, name or story from them.

## 4. With Python: let the program lead

1. Run `python3 humanizer.py start TYPE write` for a new text. For a rewrite save the person's text as `original.txt` and run `python3 humanizer.py start TYPE rewrite`.
2. Write `variants.txt`: body text only, two or three versions of **every** sentence, one per line, all by the rules in section 3. A blank line separates sentences. A line with `---` starts a new paragraph.
```
The search box froze on slow phones.
On slow phones the search box just froze.

I spent a whole weekend rewriting it.
Fixing that ate my weekend.
---
Can we talk on Tuesday?
```
3. Run `python3 humanizer.py next`. It picks the best combination and checks it.
4. Do what its NEXT STEP line says and run `next` again. Do all rounds in one go, without stopping to report or ask.

**NOT FINISHED means the person must not see the text yet.** Do not show it, do not explain the score and do not ask whether to go on. Repair it and run `next`. You may answer only after it prints PASSED or ROUND 5 OF 5.

## 5. Without Python: check by hand

Do this silently. Write a draft, then go through it sentence by sentence, from the first to the last, and ask all seven questions about each one. One "yes" means you write that sentence again.

1. Could it stand in anybody's text? Put in what happened, who or where.
2. Is it the first or last sentence and a formula, a polite phrase, a lesson or a slogan? Cut it or put a plain detail there.
3. Does it name three things in a row? Keep two, or split it.
4. Does it hold a word or formula from rules 12 and 13, a dash, or an ending from rule 9?
5. Does it start with the same word as the sentence before, or have about the same length as the two before?
6. Does it sound like a letter from an office? Say it again in plain speech. (Not for research.)
7. Does it contradict another sentence: weather, time, place, who was there? In a rewrite, did a fact change or go missing?

Then read the whole new version once more with the same seven questions, because repairs bring new faults. Answer only when a full pass finds nothing.

## 6. Answer

Give the finished text only, ready to copy. No introduction, no score and no report unless the person asks for one.

**Only if you worked without Python,** add one line below the text, with the true number:
`Note: I could not run the program, so I checked every sentence by hand against the rules in this file and rewrote N of them.`
If you ran the program, leave this line out.

If somebody asks for the score: it comes from a small model in this file, not from Turnitin, QuillBot, ZeroGPT or Copyleaks.

## 7. Later messages

These instructions hold for every later text in this chat. Go through sections 2 to 6 again each time. If the person says a part is still flagged, write that part again from its facts with new sentences.

---

## 8. Program

Everything below is for the computer. Data structures and algorithms, all written from scratch: hash map with chaining, trie, max-heap priority queue, graph with PageRank, dynamic programming (sentence choice, edit distance, longest common run). NLP: tokenising, part-of-speech tags, stemming, TF-IDF similarity, readability and a small logistic regression detector.

```python
# BEGIN PROGRAM
"""Humanizer: finds weak sentences, picks the best versions, checks the result."""
import argparse
import contextlib
import io
import json
import math
import os
import re
import sys

# ================================================== data
# AI phrase | plain alternative. Loaded into the trie.
PHRASES = """
i would like to | 
i would appreciate | 
would be glad to | 
i believe | 
could i please | 
please let me know | 
let me know if | 
looking for a chance to | 
gave me a chance to | 
gives me a useful | 
open to feedback | 
next steps | 
as someone | 
as needed | 
additional responsibilities | 
working website | 
if you need one | 
if you have any questions | 
ready to take on | 
for considering | 
meet the expectations | 
suitable time | 
journey | 
valuable | 
meaningful | 
delve | look at
delves | looks at
delving | looking at
landscape |
realm | area
testament |
stands as a testament to | shows
pivotal | main
crucial | important
vital | important
paramount | important
robust | strong
seamless | smooth
seamlessly | smoothly
comprehensive | full
leverage | use
leveraging | using
utilize | use
utilise | use
utilizing | using
utilization | use
facilitate | help
facilitates | helps
foster | build
fostering | building
harness | use
harnessing | using
navigate | deal with
navigating | dealing with
underscore | show
underscores | shows
showcase | show
showcases | shows
showcasing | showing
elevate | improve
embark | start
unlock | open
unleash |
streamline | simplify
streamlined | simpler
multifaceted | complex
nuanced |
intricate | complex
myriad | many
a myriad of | many
plethora | many
a plethora of | many
dynamic |
vibrant |
meticulous | careful
meticulously | carefully
invaluable | useful
commendable | good
noteworthy |
transformative |
game-changer |
cutting-edge | new
ever-evolving | changing
fast-paced |
scalable |
hands-on |
passionate |
excited |
eager |
thrilled |
esteemed |
proliferation | spread
unprecedented |
ensure | check
ensures |
ensuring |
effectively |
significantly |
fundamentally |
additionally | also
moreover | also
furthermore | also
consequently | so
notably |
importantly |
ultimately |
in conclusion |
to sum up |
in summary |
overall |
in addition | also
in today's world |
in today's fast-paced world |
in today's digital world |
in today's fast-paced digital world |
in the digital age |
in recent years |
it is important to note that |
it is important to note |
it is worth mentioning that |
it is worth noting that |
it should be noted that |
plays a crucial role in | matters for
plays a pivotal role in | matters for
plays a vital role in | matters for
play a crucial role in | matter for
a wide range of | many
a variety of | several
when it comes to | for
in terms of | in
with regard to | about
at the end of the day |
in a nutshell |
i hope this email finds you well |
i hope you are doing well |
i am writing to |
i am writing on behalf of |
i would be grateful if | could
please do not hesitate to |
at your convenience |
at your earliest convenience | when you can
appreciate your understanding and consideration |
thank you for your time and consideration | thank you
thank you for your time | thank you
thank you for considering |
i look forward to |
i am confident that |
i am excited about |
i would welcome the chance to |
i would welcome the opportunity to |
strong interest in |
make me an ideal candidate |
ideal candidate |
attention to detail |
contribute to your team |
grow alongside |
clean and maintainable code |
taught me how to |
taught me the importance of |
showed me how to |
gave me daily practice with |
i'm drawn to |
i am drawn to |
i am particularly drawn to |
helped me grow |
strong foundation in |
robust foundation in |
make sure |
this paper aims to | we
this study aims to | we
this study examines | we examined
this study seeks to | we
the findings reveal | we found
these findings suggest that |
these results underscore |
sheds light on | explains
shed light on | explain
paves the way for |
pave the way for |
opens new avenues |
further research |
has garnered significant attention |
here to stay |
emerged as |
work-life balance |
take a toll on | hurt
"""

# Practice detector: word, pair and triple | weight x 10 (+ AI, - human). Trained on
# SlopBench (SlopTotal, MIT) and human_detectors (Russell et al., MIT).
BIAS = -1.231
WEIGHTS = """<s> the|76~!|-67~. .|-59~very|-58~,|57~)|-56~says|-52~—|51~significant|50~, and|50~0|-49~(|-47~
, with|46~, not|45~while|40~early|40~all|-40~so|-40~<s> his|39~of|-38~head|-38~everyone|38~without|38~were|-37~
- -|-37~, said|-36~who|35~expected|35~often|35~those|-35~<s> on|-35~someone|35~go|-35~an|-34~.|34~will|-34~
dr .|34~, though|34~a|34~. . .|-34~<s> by|34~keep|33~; it|33~understanding|33~there|-32~only|-32~<s> i|32~, and the|32~
you're|31~recently|-31~feels|31~that it|-30~see|-30~i|-30~have|-30~soon|-30~any|-29~groups|29~four|-29~key|29~
white|-29~. ,|-29~memory|28~like a|28~little|-28~, which|28~was|-28~computer|-27~toward|27~other|-27~part|27~mr|-27~
able|-27~along with|-27~crucial|27~is not|27~<s> then|27~families|26~whose|26~local|26~able to|-26~?|-26~i was|26~structure|25~
i'd|25~financial|25~of the|-25~am|-25~last|-25~as the|25~you|-25~, computers|25~( 0|25~when i|25~real|25~being|25~
already|25~weight|25~just a|25~to me|-25~<s> as the|24~genuinely|24~others|24~career|24~0 years|-24~its|24~off|-24~know|-24~
that the|24~honestly|24~quite|-24~and the|24~though|24~he|-24~as a|24~to|-24~said the|24~rain|24~the last|-24~essential|24~
instead|24~expected to|24~if|23~found|-23~<s> if|23~, a|23~says .|-23~complex|23~establish|23~main|-23~high -|23~rather than|23~
a little|-23~recent|23~we're|23~standard|23~support|23~says dr|23~says dr .|23~, says dr|23~behind|23~authorities|23~legal|23~many|-23~
beneath|23~at a|22~be|-22~that ,|-22~or|22~bit|-22~play|-22~for example|-22~decades|22~lot|-22~, that|-22~two|-22~
that|22~traditional|22~than|22~example|-22~, while|22~asking|22~usually|22~red|-22~, for|-22~might|21~are|-21~asked|21~
computers|21~making|21~experience|21~<s> since|-21~build|21~future|21~had a|-21~and an|-21~, and i|21~late|21~<s> her|21~control|21~
&|-21~good|-21~<s> our|21~dr|21~waiting|21~couple|-21~by a|21~, according|-21~, you|-21~really|-21~as well|-21~this is|-21~
, according to|-21~beyond|21~development|21~study|-20~<s> some|20~) .|-20~david|-20~spent|20~, including|20~covered|-20~<s> a|20~communities|20~
better|-20~national|20~, even|20~<s> we|20~my|-20~blood|-20~different|-20~merely|20~is|-20~identity|20~up|-20~-|-20~
that is|-20~this|-20~, where he|20~that you|-20~in order|-20~<s> this|20~morning|20~<s> for|20~watching|20~where|20~sold|-20~one of the|20~
matters|20~find|-20~shaped|20~perhaps|-20~six|-20~actually|20~today|-20~prior|-20~going|-19~, where|19~, and it|19~he had|-19~
known|19~explains|19~watched|19~remains|19~instead of|19~drawn|19~critical|19~and his|-19~window|19~argued|19~company|-19~major|19~
kind of|19~next to|-19~0 s|19~, making|19~they are|-19~results|19~to have|-19~success|19~where he|19~still|19~officials|19~comes|19~
<s> that|19~slowly|-19~served|19~it was a|19~canada|-19~valuable|19~responsibility|19~hours|19~<s> as i|19~previously|-19~i am|-19~kitchen|19~
— and|-19~0 )|19~well -|19~maintaining|19~; and|-18~<s> with|-18~that had|18~multiple|18~across|18~knowledge|18~use|18~do|-18~
concerns|18~weight of|18~however|-18~slow|18~, but|18~strength|18~as|-18~it will|-18~light|18~though ,|-18~to make|-18~leaving|18~
a significant|18~0 , the|-18~<s> an|-18~the computer|-18~love|-18~along|-18~seems|-18~such as|18~five|-18~my family|-18~modern|18~friends|-18~
policy|18~in order to|-18~well|-18~a bit|-18~century|18~within|18~offering|18~would|-18~itself|18~mara|18~clear|18~in|-18~
president|-18~carried|18~shift|18~new|-18~the new|-18~certain|18~the us|-18~framework|18~continue|18~the only|-18~a very|-17~before|17~
wasn't|17~roughly|17~role|17~not a|17~teams|17~serving|17~) is|17~specific|17~showing|17~ms|-17~<s> their|17~with them|-17~
guests|-17~come|17~to go|-17~truth|17~large|-17~him|-17~meet|17~campaign|17~a number|-17~just|17~historical|17~equal|17~
against|17~u .|-17~oh|-17~paper|-17~almost|-17~september|-17~n|-17~impact|17~<s> he|17~influence|17~that .|-17~, on|-17~
help|17~around the|-17~marked|17~few|-17~of them|-17~not|17~, explains|17~to the|-17~investigate|17~least|-17~record|17~hard|17~
in his|-17~said .|17~added|-17~tl|-17~release|-17~i'll|-17~because it|17~data|17~physical|17~carry|16~think|-16~built|16~
global|16~some|-16~, especially|16~measures|16~screen|16~most|16~<s> they're|16~based|-16~approximately|16~movie|-16~something|16~nobody|16~
research|-16~it is|-16~public|16~the ground|-16~suggest|16~rights|16~of those|-16~wind|16~<s> every|16~share|16~social|16~get|-16~
attention|16~particularly|16~have a|-16~first ,|16~cultural|16~quiet|16~, leaving|16~as if|16~who has|16~later|16~significantly|16~as an|16~
<s> that's|16~- 0|16~it|16~, one|16~fire|-16~post|-16~album|-16~<s> as|16~going to|-16~, yet|16~professional|16~park|-16~
moral|16~understanding of|16~these|16~rare|16~the best|-16~university|-16~that i|-16~much|-16~economic|16~survive|16~one day|-16~a lot|-16~
<s> though|-16~situation|-16~, they|-16~at first|16~round|-16~connected|16~election|16~whether|16~, dr .|-16~lips|-15~plenty|15~<s> in 0|-15~
season|15~like to|-15~price|15~ground|-15~work|15~book|-15~will not|-15~practical|15~resilience|15~knows|-15~<s> but|-15~she had|15~
general|-15~<s> as a|-15~but a|15~weeks|15~prominent|15~terms|15~for some|-15~<s> computers|15~<s> if the|15~special|-15~sarah|15~deeply|15~
consistently|15~property|15~the weight|15~isn't|15~use them|15~genuine|15~scrutiny|15~<s> i was|15~, but the|15~big|-15~of my|-15~areas|15~
, says|-15~kids|-15~<s> when|15~platforms|15~service|15~broader|15~safety|15~a while|-15~friend|-15~, their|15~has also|15~careful|15~
warming|-15~united states|-15~is that|-15~job|-15~, and he|15~meanwhile|15~the other|-15~search|15~images|-15~heat|-15~all of|-15~challenges|15~
tools|15~spend|15~period|15~in and|-15~strong|15~<s> she|15~complexity|15~green|-15~league|15~interesting|-15~i started|15~calling|15~
please|-15~on 0|-15~legacy|15~because i|15~routes|15~professor|-15~has a|-15~observed|15~from a|15~faces|14~- and|-14~think that|-14~
history|14~0 - 0|14~english|-14~steady|14~remain|14~significance|14~overall|14~at least|-14~fish|-14~<s> perhaps|-14~, dr|-14~ahead|14~
populations|14~was a|14~due|-14~instead ,|14~fundamental|14~address|14~beneath the|14~less|-14~rather|14~u|-14~having|-14~animals|-14~
took|-14~year|-14~not be|-14~, its|14~i don't|-14~products|14~voice|14~close|14~if you're|14~i would|-14~have the|-14~complete|14~
science|-14~models|-14~annual|-14~continued|14~continue to|14~effect|-14~reminder|14~maintain|14~politics|14~fact|-14~moment|14~wife|-14~
part of|14~trust|14~international|14~don't|-14~, as if|14~curiosity|14~challenge|14~generation|14~shape|14~<s> just|-14~when the|-14~, so|14~
well as|-14~a more|14~from the|-14~fans|14~creative|14~honestly ,|14~such|-14~eventually|-14~born|14~they|-14~created|-14~features|-14~
as well as|-14~sort|-14~powerful|14~staring|14~physics|14~performance|14~reliable|14~industry|14~^ 0|14~arrived|14~customer|14~in the world|-14~
<s> all|-14~condition|14~years .|14~i hope|-14~pressure|14~patient|14~social media|14~severe|14~percent|-14~probably|-14~c|-14~area|-14~
ways|14~etc|-14~<s> my|14~sword|-14~regional|14~e|-14~else|14~uk|-14~she'd|14~order to|-14~sign|14~, and they|14~
as they|-14~a .|-14~son|-14~conditions|13~handle|13~e .|-13~tiny|13~by 0|-13~landscape|13~widely|13~<s> you|13~from|-13~
children|-13~preserve|13~used|-13~the war|13~is not the|13~<s> dr|13~earlier|13~european|13~him and|-13~life ,|13~chosen|13~creativity|13~
july|-13~, then|13~elara|13~and ,|-13~access|13~taught|13~conversation|13~contributions|13~present|-13~on|-13~a strong|13~planet|-13~
because of|-13~the wind|13~<s> it's|13~a number of|-13~whispered|13~people .|-13~and my|-13~access to|13~, and even|13~<s> instead|13~depends|13~researchers|-13~
businesses|13~pandemic|13~the following|-13~emotional|13~weather|13~popular|-13~class|-13~, she said|13~continues|13~crowd|13~happen|-13~simple|13~
the name|-13~pushing|13~material|13~active|13~had the|-13~serves|13~, an|-13~context|13~middle|-13~<s> do|13~providing|13~stronger|13~
sitting|13~serves as|13~champion|13~nearly|13~community|13~depends on|13~you can|-13~nice|-13~- a|-13~the weight of|13~stability|13~black|-13~
critics|13~shown|-13~, his|13~patience|13~brain|-13~must be|13~john|-13~, at|-13~<s> sometimes|13~eager to|13~a way|13~learn|-13~
<s> (|-13~how i|13~skill|13~infrastructure|13~figures|13~rural|13~costs|13~silence|13~apartment|13~are not|13~residents|13~small|13~
reduce|13~to be a|-13~debate|13~i had|13~used to|-12~every|12~why|-12~to an|-12~piece|-12~evidence|12~stars|12~learned|12~
waste|12~learned to|12~moved|12~in their|-12~p|-12~notable|12~brief|12~and|12~beautiful|-12~facebook|-12~image|-12~<s> finally|-12~
structures|12~relationships|12~produce|12~efforts|12~alongside|12~friday|-12~this was|-12~of new|12~money|-12~entire|-12~do .|12~in ,|-12~
the price|12~section|-12~reflects|12~guilt|-12~members|-12~individuals|12~the story|12~on a|-12~smell|-12~father|-12~directly|12~response|12~
me a|12~japanese|-12~calls|12~humans|-12~worked|12~<s> at|12~system|12~, often|12~school|-12~model|12~afternoon|12~that could|12~
<s> 0|-12~testing|12~serious|12~did|-12~, allowing|12~dog|-12~<s> i had|12~, has|12~commitment|12~for 0|-12~problems|12~a good|-12~
the good|12~a great|-12~manage|12~mr .|-12~rules|12~common|-12~known as|-12~$ 0|12~in recent|12~danger|12~hear|-12~eager|12~
women|-12~the number of|12~candidates|12~core|-12~bar|-12~past|12~) ,|12~because|12~, in the|12~well ,|-12~the|-12~questions|12~
disease|-12~government|12~views|12~decisions|12~example ,|-12~on it|-12~or a|12~we also|-12~, providing|12~meaningful|12~tired|12~computer .|-12~
limits|12~i love|-12~and so|-12~outside|12~analysts|12~currently|-12~hundred|12~spoke|12~business|-12~numerous|12~, making it|12~practices|12~
can also|12~projects|12~of life|12~management|12~position|12~. )|-12~lot of|-12~cannot|12~state|-12~became a|12~remembered|12~girl|-12~
earth|12~now|-12~rely|12~power|11~) and|11~heavy|11~summer|-11~case|-11~0 to|11~for the|-11~that she|-11~recommend|11~
especially|11~leading|11~greater|11~becoming|-11~us|-11~<s> we're|11~fit|11~film|-11~some of|-11~a major|11~match|11~…|-11~
driving|-11~difference|11~not the|11~m|11~own|11~easy|11~<s> when i|11~send|-11~want|-11~<s> because|-11~of all|-11~<s> after|-11~
toward the|11~games ,|11~ongoing|11~and in|-11~— the|11~out|-11~even|-11~fixed|11~been|11~federal|11~so that|-11~energy|11~
marine|11~making it|11~wrote|-11~heard|-11~lives|11~worldwide|11~<s> dr .|11~a large|-11~activities|11~civil|11~novel|-11~; it's|11~
players|11~<s> so|11~personal|11~track|11~mid -|11~with their|-11~the sound|11~eat|-11~off the|-11~and when|-11~oxygen|11~according|-11~
presence|11~near|11~issue|-11~co|-11~exactly|11~losing|11~status|11~jones|-11~exact|11~much more|-11~according to|-11~process|11~
police|11~again .|11~some people|11~potentially|11~describe|11~step|11~led|11~for example ,|-11~application|-11~expect|11~the man|-11~<s> here|-11~
into the|-11~western|-11~the 0|-11~reality|11~pretty|-11~laughed|11~through|11~method|-11~to play|-11~<s> it's a|11~let|11~narrative|11~
, not a|11~land|-11~the crowd|11~capture|11~bodies|11~long|11~false|11~out of|-11~a lot of|-11~to find|-11~week|11~known for|11~
sure|-11~o|-11~becomes|11~too|11~skills|11~<s> in|-11~0 -|11~^|11~stood|11~which|-11~following|-11~and its|-11~
ensuring|11~pacific|11~to learn|-11~report|-11~compared|11~sugar|-11~bad|-11~it's about|10~and social|10~opened|10~want to|-10~ten|-10~
messages|10~, particularly|10~self -|10~dynamics|10~evening|10~meant|10~onto|-10~or even|-10~reason|-10~try|-10~( 0 )|10~however ,|-10~
+|10~walk|-10~died|-10~<s> also|-10~with my|-10~screen time|10~ability|10~down|-10~<s> whether|10~cat|-10~actual|10~sometimes|10~
the entire|-10~allow|-10~, or|10~press|-10~a man|10~- based|-10~said|-10~, to|-10~million|-10~will be|10~introduced|-10~i have|-10~
so the|10~possible|-10~associated|-10~useful|10~era|10~of course|-10~, as the|-10~respond|10~of it|10~coffee|10~environments|10~continues to|10~
online|10~majority|-10~was the|-10~individual|-10~<s> i've|10~after the|-10~depth|10~the time|-10~companies|-10~setting|10~sense of|10~product|10~
student|-10~<s> instead ,|10~and their|10~months|10~in 0|-10~shows|10~within the|10~<s> not|10~despite|10~your|10~view|-10~writing|-10~
seeing|10~museum|-10~pain|-10~when we|10~cold|10~how to|-10~maybe|10~methods|-10~0 $|-10~security|10~officers|10~what the|10~
mental|-10~fast|10~in this|10~a computer|-10~:|-10~;|-10~project|-10~mostly|10~which is|-10~set|10~daily|10~towards|-10~
on the computer|-10~measure|10~what they|-10~yellow|-10~, is|-10~millions|10~space|-10~sales|-10~their|10~increased|-10~environmental|9~for its|9~
be a|-9~confirmed|9~too much|9~city|9~, however ,|-9~sharp|9~0 . 0|9~of the 0|-9~made|9~music|-9~shared|9~at all|9~
, if|-9~mid|9~church|-9~sounds|-9~, such as|9~spending|9~one of|9~how the|-9~miles|-9~character|-9~wants|9~media|9~
the right|-9~vote|-9~you ,|-9~put|-9~gas|-9~mother|-9~anyone|9~seat|9~0 percent|-9~limited|9~, my|-9~t|-9~
speak|9~it's|9~and is|-9~labor|9~my life|-9~to my|-9~hour|-9~dogs|-9~the people|9~to be|-9~, i|-9~focus|9~
how|9~full|9~sound|9~, we|-9~amount of|-9~filled|-9~growing|9~<s> i'd|9~young|-9~make|-9~start|-9~not only|9~
stress|9~of this|-9~it's a|9~effort|9~of her|-9~but he|-9~, people|-9~, when|-9~about|9~helping|9~went|-9~faced|9~
keeps|9~scientific|-9~the 0 th|9~need to|-9~director|-9~spread|9~nature|9~people|-9~closely|9~digital|9~the house|-9~lose|-9~
not just|9~ice|-9~events|9~board|-9~inside|9~never|9~from 0|9~that they|-9~after|-9~you could|-9~moving|9~always|-9~
there is|-9~training|9~they're|9~<s> it is|-9~, with the|9~down .|9~workers|-9~hot|-9~involved|9~but the|9~what|9~over|9~
standing|9~single|9~poor|-9~effective|8~either|-8~end|-8~between the|-8~, but they|8~could|-8~to his|-8~would be|-8~theory|-8~
highly|-8~of $|-8~away|-8~finding|8~<s> during|-8~seven|8~range|8~under|8~and was|-8~once|8~, are|-8~open|-8~
hands|8~felt|8~and to|8~them .|-8~, it is|-8~passed|-8~of us|8~them|8~everything|8~more|-8~the state|-8~fear|8~
to a|-8~, but it|8~makes|8~first|-8~got|-8~likely|8~news|-8~top|8~wouldn't|-8~programs|8~, i was|-8~time .|8~
fight|-8~played|-8~, it was|-8~save|8~said ,|-8~political|8~is a|8~that a|8~jobs|8~you don't|-8~, such|8~amount|-8~
ones|8~say|-8~allows|-8~species|8~takes|-8~forces|8~doesn't|8~it has|-8~, it|-8~night|-8~cases|8~lay|8~
due to|-8~away from|-8~trying|8~forward|-8~<s> according|8~<s> according to|8~looked|-8~during|8~me .|-8~x|-8~for|8~years ,|-8~
figure|8~the way|8~mass|8~but it|8~day .|8~his|7~half|-7~take|-7~did not|-7~bank|-7~and it|7~temperatures|-7~
event|7~positive|7~original|7~must|7~series|7~<s> in the|7~sense|7~kept|7~have been|-7~health|7~but they|7~right|7~
environment|7~give|-7~written|-7~to help|-7~ever|-7~, as|-7~result|-7~thing|7~south|7~quality|7~there was|-7~then|-7~
group|-7~game|7~at the|-7~<s> its|7~if the|7~years|7~avoid|7~room|-7~out the|-7~to do|-7~i've|7~similar|-7~
followed|7~important|7~is to|7~far|-7~climate|-7~the first|-7~living|-7~doing|7~longer|6~and i|-6~words|-6~fell|-6~
including|6~of his|-6~called|-6~men|6~we|6~when|6~taken|6~, no|6~war|6~worth|6~<s> to|-6~place|-6~
<s> people|-6~human|6~0 th|6~, was|6~line|6~rate|-6~blue|-6~several|6~and 0|-6~into|6~since|-6~feet|-6~
, like|6~live|-6~has been|-5~here|-5~provide|5~death|-5~answer|5~look|5~same|5~way|5~d|-5~second|-5~
needed|-5~me ,|-5~. 0|5~with a|-5~<s> and|-5~great|-5~he was|5~is the|-5~each|-5~she|-5~i can|-5~<s> there|-5~
about the|5~didn't|5~using|-5~one|5~if you|-4~water|4~law|-4~as i|-4~, he|-4~person|-4~had|-4~quantum|-4~
thought|-4~family|-4~our|4~days|-4~house|-4~knew|-4~on the|-4~alone|4~technology|-4~between|-4~care|3~with the|3~
both|-3~0 ,|3~level|-3~of a|-3~food|3~by|-3~in the|-3~old|3~can be|-3~in a|-3~like|-3~, in|3~
also|-3~$|-3~, the|2~<s> while|-2~<s> they|-2~0 .|2~but|-2~with|-1~<s> it|1~time|1~at|-1~day|-1"""

# ================================================== data structures and algorithms
class HashMap:
    """Hash table with separate chaining. Average O(1) get / put."""

    def __init__(self, capacity=64):
        self._buckets = [[] for _ in range(capacity)]
        self._size = 0

    @staticmethod
    def _hash(key):
        # Polynomial rolling hash. Tuples (n-grams) are joined first.
        text = " ".join(key) if isinstance(key, tuple) else str(key)
        value = 0
        for ch in text:
            value = (value * 131 + ord(ch)) & 0xFFFFFFFF
        return value

    def _bucket(self, key):
        return self._buckets[self._hash(key) % len(self._buckets)]

    def get(self, key, default=None):
        for stored_key, value in self._bucket(key):
            if stored_key == key:
                return value
        return default

    def put(self, key, value):
        bucket = self._bucket(key)
        for i, (stored_key, _) in enumerate(bucket):
            if stored_key == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
        self._size += 1
        if self._size > 0.75 * len(self._buckets):
            self._resize()

    def _resize(self):
        items = list(self.items())
        self._buckets = [[] for _ in range(2 * len(self._buckets))]
        for key, value in items:
            self._bucket(key).append((key, value))

    def increment(self, key, amount=1):
        self.put(key, self.get(key, 0) + amount)

    def items(self):
        for bucket in self._buckets:
            for pair in bucket:
                yield pair

    def __contains__(self, key):
        return any(stored == key for stored, _ in self._bucket(key))

    def __len__(self):
        return self._size


class Trie:
    """Prefix tree whose edges are words, so a phrase is a path from the root.

    Scanning n words for any number of phrases costs O(n * L), where L is the
    longest phrase. The cost does not grow with the number of phrases.
    """

    def __init__(self):
        self._root = {"children": HashMap(256), "label": None}

    def insert(self, words, label):
        node = self._root
        for word in words:
            child = node["children"].get(word)
            if child is None:
                child = {"children": HashMap(4), "label": None}
                node["children"].put(word, child)
            node = child
        node["label"] = label

    def find_all(self, words):
        """Return (start, end, label) for the longest match at each position."""
        matches, i = [], 0
        while i < len(words):
            node, j, best = self._root, i, None
            while j < len(words):
                node = node["children"].get(words[j])
                if node is None:
                    break
                j += 1
                if node["label"] is not None:
                    best = (i, j, node["label"])
            if best:
                matches.append(best)
                i = best[1]
            else:
                i += 1
        return matches


class MaxHeap:
    """Binary max-heap used as a priority queue. push / pop are O(log n)."""

    def __init__(self):
        self._items = []
        self._order = 0  # earlier pushes win ties

    def push(self, priority, value):
        self._items.append((priority, -self._order, value))
        self._order += 1
        self._sift_up(len(self._items) - 1)

    def pop(self):
        top = self._items[0]
        last = self._items.pop()
        if self._items:
            self._items[0] = last
            self._sift_down(0)
        return top[0], top[2]

    def _sift_up(self, i):
        while i > 0:
            parent = (i - 1) // 2
            if self._items[i][:2] <= self._items[parent][:2]:
                return
            self._items[i], self._items[parent] = self._items[parent], self._items[i]
            i = parent

    def _sift_down(self, i):
        n = len(self._items)
        while True:
            largest = i
            for child in (2 * i + 1, 2 * i + 2):
                if child < n and self._items[child][:2] > self._items[largest][:2]:
                    largest = child
            if largest == i:
                return
            self._items[i], self._items[largest] = self._items[largest], self._items[i]
            i = largest

    def __len__(self):
        return len(self._items)


class Graph:
    """Weighted undirected graph stored as an adjacency list."""

    def __init__(self, node_count):
        self.adjacent = [[] for _ in range(node_count)]

    def add_edge(self, a, b, weight):
        self.adjacent[a].append((b, weight))
        self.adjacent[b].append((a, weight))

    def pagerank(self, damping=0.85, rounds=40):
        """Weighted PageRank. A sentence linked to many others scores high."""
        n = len(self.adjacent)
        if n == 0:
            return []
        out = [sum(w for _, w in edges) for edges in self.adjacent]
        rank = [1.0 / n] * n
        for _ in range(rounds):
            loose = sum(rank[i] for i in range(n) if out[i] == 0) / n
            fresh = [(1 - damping) / n + damping * loose] * n
            for i, edges in enumerate(self.adjacent):
                for j, weight in edges:
                    fresh[j] += damping * rank[i] * weight / out[i]
            rank = fresh
        return rank


def edit_distance(a, b):
    """Levenshtein distance between two word lists, with the operations used.

    table[i][j] = cheapest way to turn a[:i] into b[:j].  O(len(a) * len(b)).
    Returns (distance, {"keep":…, "insert":…, "delete":…, "replace":…}).
    """
    rows, cols = len(a) + 1, len(b) + 1
    table = [[0] * cols for _ in range(rows)]
    for i in range(rows):
        table[i][0] = i
    for j in range(cols):
        table[0][j] = j
    for i in range(1, rows):
        for j in range(1, cols):
            cost = 0 if a[i - 1] == b[j - 1] else 1
            table[i][j] = min(table[i - 1][j] + 1,
                              table[i][j - 1] + 1,
                              table[i - 1][j - 1] + cost)
    ops = {"keep": 0, "insert": 0, "delete": 0, "replace": 0}
    i, j = len(a), len(b)
    while i or j:  # walk back through the table to recover the edits
        if i and j and a[i - 1] == b[j - 1] and table[i][j] == table[i - 1][j - 1]:
            ops["keep"] += 1
            i, j = i - 1, j - 1
        elif i and j and table[i][j] == table[i - 1][j - 1] + 1:
            ops["replace"] += 1
            i, j = i - 1, j - 1
        elif i and table[i][j] == table[i - 1][j] + 1:
            ops["delete"] += 1
            i -= 1
        else:
            ops["insert"] += 1
            j -= 1
    return table[-1][-1], ops


def longest_common_run(a, b):
    """Longest run of consecutive words present in both lists. Two-row DP."""
    best, end = 0, 0
    previous = [0] * (len(b) + 1)
    for i in range(1, len(a) + 1):
        current = [0] * (len(b) + 1)
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                current[j] = previous[j - 1] + 1
                if current[j] > best:
                    best, end = current[j], i
        previous = current
    return a[end - best:end]


# ================================================== NLP
ABBREVIATIONS = {"dr", "mr", "mrs", "ms", "prof", "st", "vs", "etc", "e.g", "i.e",
                 "fig", "figs", "al", "no", "ltd", "inc", "co", "jr", "sr", "approx",
                 "eq", "vol", "pp", "dept", "b.sc", "m.sc", "ph.d"}
TOKEN = re.compile(
    r"https?://\S+|[\w.+-]+@[\w-]+\.[\w.-]+"            # links, emails
    r"|\d+(?:[.,:/-]\d+)*%?"                             # numbers, dates, percentages
    r"|[A-Za-z]+\.(?:js|py|net|io)\b"                    # Node.js
    r"|[^\W\d_]+(?:['-][^\W\d_]+)*[+#]*"                 # words
    r"|[^\w\s]")


def normalise(text):
    for old, new in (("\u2019", "'"), ("\u2018", "'"), ("\u201c", '"'), ("\u201d", '"'),
                     ("\u00a0", " "), ("\r\n", "\n"), ("\ufeff", "")):
        text = text.replace(old, new)
    return re.sub(r"[ \t]+", " ", text).strip()


def tokenize(sentence):
    return TOKEN.findall(sentence)


def words_of(sentence):
    """Lower-case word and number tokens, punctuation removed."""
    return [t.lower() for t in tokenize(sentence) if t[0].isalnum()]


def split_paragraphs(text):
    """Blank lines separate paragraphs; if there are none, single newlines do."""
    text = normalise(text)
    parts = re.split(r"\n\s*\n", text) if re.search(r"\n\s*\n", text) else text.split("\n")
    return [p.strip() for p in parts if p.strip()]


def split_sentences(paragraph):
    sentences, start = [], 0
    for m in re.finditer(r"[.!?]+[\"')\]]*(?=\s+[\"'(\[]?[A-Z0-9])", paragraph):
        before = paragraph[start:m.start()].split()
        last = before[-1].lower().lstrip("(\"'") if before else ""
        if m.group().startswith(".") and (last in ABBREVIATIONS or re.fullmatch(r"[a-z]", last)
                                          and last != "i"):
            continue
        sentences.append(paragraph[start:m.end()].strip())
        start = m.end()
    if paragraph[start:].strip():
        sentences.append(paragraph[start:].strip())
    return sentences


GREETING = re.compile(r"^(dear|hi|hello|hey)\b[^.!?]{0,60}[,:]?$", re.I)
SIGN_OFF = re.compile(r"^(best|kind|warm)?\s*(regards|wishes)|^(yours\s+)?(sincerely|faithfully|truly)"
                      r"|^(best|thanks|thank you|respectfully|cheers),?$", re.I)


def body_paragraphs(text):
    """Drop header lines, greeting and signature, which are never rewritten."""
    body = []
    for paragraph in split_paragraphs(text):
        lines = [l.strip() for l in paragraph.split("\n") if l.strip()]
        kept, stop = [], False
        for line in lines:
            if SIGN_OFF.match(line) and len(line.split()) <= 4:
                stop = True
                break
            if GREETING.match(line) and len(line.split()) <= 8:
                body, kept = [], []      # everything above the greeting is header
                continue
            if re.match(r"^(subject|to|from|date|cc)\s*:", line, re.I):
                continue
            kept.append(line)
        if kept:
            body.append(" ".join(kept))
        if stop:
            break
    # A leading fragment with no sentence end is a title, not body text.
    while len(body) > 1 and not re.search(r"[.!?][\"')\]]*$", body[0]) and len(body[0].split()) < 15:
        body.pop(0)
    return body


# ---------------------------------------------------------------- POS tagging
CLOSED = {
    "DET": "a an the this that these those each every some any no our my your his her its their both all",
    "PRON": "i we you he she it they me us him them who which what whoever someone anyone nobody everyone there",
    "PREP": "of in on at by for with from to into over under about after before during between through "
            "without within against across around since until among toward towards upon behind beyond as per",
    "CONJ": "and or but nor so yet because although though while if when whereas unless whether than",
    "AUX": "is are was were be been being am do does did has have had will would can could may might must "
           "shall should isn't aren't wasn't weren't don't doesn't didn't hasn't haven't hadn't won't "
           "wouldn't can't couldn't shouldn't i'm i've i'd i'll we're we've we'd we'll it's that's they're "
           "you're there's",
    "ADV": "not very also too just only then now here often never always already still even almost quite "
           "rather soon later again once however moreover furthermore additionally therefore thus well yes no",
}
LEXICON = HashMap(512)
for _tag, _words in CLOSED.items():
    for _w in _words.split():
        if _w not in LEXICON:
            LEXICON.put(_w, _tag)
COMMON_VERBS = HashMap(256)
for _w in ("make take give get go come see know think find want tell ask work seem feel try leave call "
           "keep let begin show hear play run move live believe hold bring happen write provide sit stand "
           "lose pay meet include continue set learn change lead understand watch follow stop create speak "
           "read allow add spend grow open walk win offer remember love consider appear buy wait serve die "
           "send expect build stay fall cut reach kill remain suggest raise pass sell require report decide "
           "need use help support improve apply reduce finish submit review test made took gave got went "
           "came saw knew thought found told left kept began ran held brought wrote met led spoke spent "
           "grew built sent became rebuilt rewrote debug").split():
    COMMON_VERBS.put(_w, True)
SUFFIXES = (("ing", "VERB-ING"), ("ly", "ADV"), ("ed", "VERB"), ("ise", "VERB"), ("ize", "VERB"),
            ("ify", "VERB"), ("ous", "ADJ"), ("ful", "ADJ"), ("ive", "ADJ"), ("able", "ADJ"),
            ("ible", "ADJ"), ("less", "ADJ"), ("ical", "ADJ"), ("al", "ADJ"), ("ic", "ADJ"),
            ("tion", "NOUN"), ("ment", "NOUN"), ("ness", "NOUN"), ("ity", "NOUN"))


def pos_tag(tokens):
    """Tag by lexicon, then suffix, then fix with neighbouring tags."""
    tags = []
    for i, token in enumerate(tokens):
        word = token.lower()
        if not token[0].isalnum():
            tag = "PUNCT"
        elif token[0].isdigit():
            tag = "NUM"
        elif word in LEXICON:
            tag = LEXICON.get(word)
        elif token[0].isupper() and i > 0:
            tag = "PROPN"
        elif word in COMMON_VERBS:
            tag = "VERB"
        else:
            tag = next((t for s, t in SUFFIXES if word.endswith(s) and len(word) > len(s) + 2), "NOUN")
        previous = tags[-1] if tags else None
        if tag in ("VERB", "VERB-ING") and previous in ("DET", "ADJ"):
            tag = "NOUN"                      # "the build", "a new running"
        elif tag == "NOUN" and i and tokens[i - 1].lower() in ("to", "will", "can", "could", "would",
                                                               "should", "must", "may", "might"):
            tag = "VERB"                      # "could submit"
        tags.append(tag)
    return tags


# ---------------------------------------------------------------- similarity
STOP = {w for tag in ("DET", "PRON", "PREP", "CONJ", "AUX") for w in CLOSED[tag].split()} | {
    "not", "also", "very", "just", "only", "more", "most", "such", "other", "one", "how", "where", "own"}


def stem(word):
    word = re.sub(r"'(s|re|ve|d|ll|m|t)$", "", word)
    for suffix, replacement in (("ations", "ate"), ("ation", "ate"), ("ies", "y"), ("ing", ""),
                                ("edly", ""), ("ied", "y"), ("ed", ""), ("ly", ""), ("es", ""), ("s", "")):
        if word.endswith(suffix) and len(word) - len(suffix) >= 3 and not word.endswith("ss"):
            word = word[:-len(suffix)] + replacement
            break
    if len(word) > 3 and word[-1] == word[-2] and word[-1] not in "aeiousl":
        word = word[:-1]                      # planned -> plann -> plan
    return word[:-1] if len(word) > 4 and word.endswith("e") else word


def content_stems(sentence):
    return [stem(w) for w in words_of(sentence) if w not in STOP and not w[0].isdigit()]


def tfidf_vectors(documents):
    """documents: lists of stems. Returns one {term: weight} HashMap for each."""
    df = HashMap()
    for doc in documents:
        for term in set(doc):
            df.increment(term)
    vectors = []
    for doc in documents:
        counts = HashMap()
        for term in doc:
            counts.increment(term)
        vector = HashMap()
        for term, count in counts.items():
            vector.put(term, count * (1 + math.log((1 + len(documents)) / (1 + df.get(term)))))
        vectors.append(vector)
    return vectors


def cosine(u, v):
    dot = sum(weight * v.get(term, 0) for term, weight in u.items())
    size = math.sqrt(sum(w * w for _, w in u.items())) * math.sqrt(sum(w * w for _, w in v.items()))
    return dot / size if size else 0.0


# ---------------------------------------------------------------- readability
def syllables(word):
    word = re.sub(r"[^a-z]", "", word.lower())
    if not word:
        return 1
    count = len(re.findall(r"[aeiouy]+", word))
    if word.endswith("e") and not word.endswith("le") and count > 1:
        count -= 1
    return max(count, 1)


def flesch(sentences):
    """Flesch Reading Ease. Higher is easier; 60 to 70 is plain English."""
    words = [w for s in sentences for w in words_of(s)]
    if not words:
        return 0.0
    return (206.835 - 1.015 * len(words) / len(sentences)
            - 84.6 * sum(map(syllables, words)) / len(words))


# ================================================== practice detector
GRAM_TOKEN = re.compile(r"\d+|[a-z]+(?:'[a-z]+)*|[^\w\s]")


def clean(text):
    text = re.sub(r"<[^>]*>|@\w+|TL;? ?DR:?|''|``", " ", normalise(text))
    text = text.replace("\u2013", "-").replace("\u2011", "-")
    text = re.sub(r"(?<!\w)'|'(?!\w)", " ", text)
    return re.sub(r"\s+", " ", re.sub(r'["\*_#|<>/\\~\[\]]', " ", text))


def grams(sentence):
    words = ["<s>"] + ["0" if t[0].isdigit() else t for t in GRAM_TOKEN.findall(clean(sentence).lower())]
    out = list(words[1:])
    for size in (2, 3):
        out += [" ".join(words[i:i + size]) for i in range(len(words) - size + 1)]
    return out


class Detector:
    def __init__(self):
        self.bias = BIAS
        self.weights = HashMap(4096)
        for entry in WEIGHTS.replace("\n", "").split("~"):
            gram, weight = entry.split("|")
            self.weights.put(gram, int(weight) / 10)

    def probability(self, text):
        """Chance, by this model, that the passage was written by an AI."""
        counts = HashMap(1024)
        for sentence in split_sentences(clean(text)):
            for gram in grams(sentence):
                counts.increment(gram)
        dot = size = 0.0
        for gram, count in counts.items():
            weight = self.weights.get(gram)
            if weight is None:
                continue
            value = 1 + math.log(count)
            dot += weight * value
            size += value * value
        z = self.bias + (dot / math.sqrt(size) if size else 0)
        return 1 / (1 + math.exp(-z))

    def pull(self, sentence):
        """How far one sentence pulls towards AI (+) or human (-), and why."""
        seen, total, size = {}, 0.0, 0.0
        for gram in grams(sentence):
            weight = self.weights.get(gram)
            if weight is None:
                continue
            seen[gram] = seen.get(gram, 0) + weight
            total += weight
            size += 1
        top = sorted(((v, g) for g, v in seen.items() if v > 1), reverse=True)[:4]
        return (total / math.sqrt(size) if size else 0.0), [g for _, g in top]


# ================================================== analysis and checks
NUMBER_WORDS = {w: str(i) for i, w in enumerate(
    "zero one two three four five six seven eight nine ten eleven twelve".split())}
MONTHS = set("january february march april may june july august september october november december".split())


def load_trie():
    trie = Trie()
    for line in PHRASES.strip().split("\n"):
        phrase, _, plain = line.partition("|")
        trie.insert(words_of(phrase), (phrase.strip(), plain.strip()))
    return trie


def has_list(tokens, tags):
    """True for "a, b and c" or "a, b, and c" where the items are short."""
    commas = [i for i, t in enumerate(tokens) if t == ","]
    for c, token in enumerate(tokens):
        if token.lower() not in ("and", "or"):
            continue
        end = c - 1 if tokens[c - 1] == "," else c       # skip the comma before "and"
        starts = [k for k in commas if 2 <= end - k <= 6]
        if not starts:
            continue
        k = starts[-1]
        item = tags[k + 1:end]
        if item[0] in ("CONJ", "PREP"):
            continue                                     # a new clause or an aside
        if item[0] == "ADJ" and k >= 2 and tags[k - 2] == "DET":
            continue                                     # "a diverse, global pool"
        # A pronoun, auxiliary or late verb means a clause, not a list item.
        if not any(t in ("PRON", "AUX") for t in item) and "VERB" not in item[1:]:
            return True
    return False


def patterns_in(sentence, kind):
    """Sentence-shape patterns, found from the tokens and their POS tags."""
    tokens = tokenize(sentence)
    tags = pos_tag(tokens)
    lower = sentence.lower()
    found = []
    if kind != "research" and has_list(tokens, tags):
        found.append("list of three or more items")
    opener = tags[:tokens.index(",")] if "," in tokens[1:14] else []
    if opener and opener[0] == "VERB-ING" and "AUX" not in opener and "VERB" not in opener:
        found.append("opens with an -ing clause")
    if re.search(r"^(\S+ ){6,}\S+, (?!including|during|using|according)\w+ing\b[^,]*[.!]$", lower):
        found.append("ends with a trailing -ing clause")
    if re.search(r"\bnot only\b.*\bbut\b", lower) or re.search(r"\bnot just\b.*[,;] (it|but)\b", lower):
        found.append("'not only X but Y' frame")
    if re.match(r"as an? [^,]{3,60}, i\b", lower):
        found.append("'As a [role], I' opening")
    if "\u2014" in sentence:
        found.append("em dash")
    if sentence.count(";") + sentence.count(":") > 1:
        found.append("several semicolons or colons")
    return found


def study(text, trie, kind):
    """Run the whole analysis once and return everything the reports need."""
    paragraphs = [split_sentences(p) for p in body_paragraphs(text)]
    sentences = [s for p in paragraphs for s in p]
    tokens = [words_of(s) for s in sentences]
    lengths = [len(t) for t in tokens]
    n = len(sentences)

    phrases = [[label for _, _, label in trie.find_all(t)] for t in tokens]
    patterns = [patterns_in(s, kind) for s in sentences]

    words, trigrams, openings = HashMap(), HashMap(), HashMap()
    for t in tokens:
        for w in t:
            if w not in STOP and len(w) > 3:
                words.increment(stem(w))
        for i in range(len(t) - 2):
            trigrams.increment(tuple(t[i:i + 3]))
        if t:
            openings.increment(t[0])

    vectors = tfidf_vectors([content_stems(s) for s in sentences])
    graph, repeats = Graph(n), []
    for i in range(n):
        for j in range(i + 1, n):
            weight = cosine(vectors[i], vectors[j])
            if weight > 0.05:
                graph.add_edge(i, j, weight)
            if weight > 0.45:
                repeats.append((i, j, weight))
    rank = graph.pagerank()

    even = [i > 0 and abs(lengths[i] - lengths[i - 1]) <= 0.2 * max(lengths[i], lengths[i - 1], 1)
            for i in range(n)]
    heap = MaxHeap()
    for i in range(n):
        reasons, score = [], 0
        for phrase, plain in phrases[i]:
            score += 3
            reasons.append(f'"{phrase}"' + (f" -> {plain}" if plain else ""))
        for p in patterns[i]:
            score += 2
            reasons.append(p)
        if even[i]:
            score += 1
            reasons.append(f"same length as the sentence before ({lengths[i]} words)")
        if i > 0 and tokens[i] and tokens[i - 1] and tokens[i][0] == tokens[i - 1][0]:
            score += 1
            reasons.append(f'starts with "{tokens[i][0]}" like the sentence before')
        if score:
            heap.push(score, (i, reasons))

    mean = sum(lengths) / n if n else 0
    spread = math.sqrt(sum((x - mean) ** 2 for x in lengths) / n) / mean if mean else 0
    return dict(paragraphs=paragraphs, sentences=sentences, tokens=tokens, lengths=lengths,
                phrases=phrases, patterns=patterns, words=words, trigrams=trigrams, openings=openings,
                repeats=repeats, rank=rank, heap=heap, mean=mean, spread=spread,
                even=sum(even), flesch=flesch(sentences) if n else 0,
                phrase_hits=sum(map(len, phrases)), pattern_hits=sum(map(len, patterns)))


def facts(text):
    """Numbers, names, links and acronyms that must survive the rewrite."""
    found = HashMap()
    for paragraph in body_paragraphs(text):
        for sentence in split_sentences(paragraph):
            tokens = tokenize(sentence)
            for i, token in enumerate(tokens):
                low = token.lower()
                if token[0].isdigit() or "@" in token or low.startswith("http"):
                    found.put(low, token)
                elif low in NUMBER_WORDS and low not in ("one", "zero"):
                    found.put(NUMBER_WORDS[low], token)
                elif len(token) > 1 and (token.isupper() or re.search(r"[a-z][A-Z]|\.js$", token)):
                    found.put(low, token)
                elif i > 0 and token[0].isupper() and low not in LEX_SKIP and tokens[i - 1] not in '."!?':
                    found.put(low, token)
    return found


LEX_SKIP = STOP | {"i", "i'm", "i've", "i'd", "i'll"}


def top(hashmap, minimum, limit):
    heap = MaxHeap()
    for key, count in hashmap.items():
        if count >= minimum:
            heap.push(count, key)
    return [(k, c) for c, k in (heap.pop() for _ in range(min(limit, len(heap))))]


def label(kind):
    return {"email": "email", "cover": "cover letter", "research": "research paper",
            "article": "article"}[kind]


def report_analysis(text, trie, kind):
    s = study(text, trie, kind)
    if not s["sentences"]:
        sys.exit("No body text found in the input.")
    print(f"ANALYSIS ({label(kind)})")
    print(f"Sentences: {len(s['sentences'])}   Paragraphs: {len(s['paragraphs'])}   "
          f"Words: {sum(s['lengths'])}")
    print(f"Sentence lengths: {s['lengths']}")
    print(f"Length variation: {s['spread']:.2f} (under 0.30 is even)")
    print(f"Flesch reading ease: {s['flesch']:.0f}")
    print(f"AI phrases: {s['phrase_hits']}   Sentence patterns: {s['pattern_hits']}")

    detector = Detector()
    body = " ".join(s["sentences"])
    print(f"Practice detector: {detector.probability(body):.0%} AI")
    print("\nPULL PER SENTENCE (practice detector, + is AI, - is human)")
    for i, sentence in enumerate(s["sentences"]):
        pull, causes = detector.pull(sentence)
        print(f"  S{i + 1}: {pull:+.1f}" + (f"   because of: {' | '.join(causes)}" if causes and pull > 0 else ""))

    print("\nREWRITE FIRST (priority queue, weakest sentence on top)")
    queue = s["heap"]
    for place in range(1, min(8, len(queue)) + 1):
        score, (i, reasons) = queue.pop()
        print(f"{place}. [score {score}] S{i + 1}: {s['sentences'][i]}")
        for reason in reasons:
            print(f"     - {reason}")

    order = sorted(range(len(s["rank"])), key=lambda i: -s["rank"][i])[:3]
    print("\nCENTRAL SENTENCES (graph): their meaning must stay clear")
    for i in sorted(order):
        print(f"  S{i + 1}: {s['sentences'][i]}")
    if s["repeats"]:
        print("\nSAYS NEARLY THE SAME THING (graph): merge these")
        for i, j, weight in s["repeats"]:
            print(f"  S{i + 1} and S{j + 1} (similarity {weight:.2f})")
    repeated = top(s["words"], 3, 6)
    if repeated:
        print("\nREPEATED WORDS (hash map): " + ", ".join(f"{w} x{c}" for w, c in repeated))
    grams = top(s["trigrams"], 2, 5)
    if grams:
        print("REPEATED PHRASES (hash map): " + ", ".join(f"\"{' '.join(g)}\" x{c}" for g, c in grams))
    locked = sorted(v for _, v in facts(text).items())
    print("\nFACTS TO KEEP: " + (", ".join(locked) or "none found"))


def strongest(detector, sentences):
    """The four sentences that pull hardest towards AI, taken from a heap."""
    heap = MaxHeap()
    for i, sentence in enumerate(sentences):
        pull, causes = detector.pull(sentence)
        if pull > 0:
            heap.push(pull, f"S{i + 1} \"{sentence}\" ({pull:+.1f}: {' | '.join(causes)})")
    return "; ".join(heap.pop()[1] for _ in range(min(4, len(heap))))


def report_check(original, rewritten, trie, kind):
    a, b = study(original, trie, kind), study(rewritten, trie, kind)
    if not a["sentences"] or not b["sentences"]:
        sys.exit("One of the texts has no body text.")
    problems = []

    before, after = facts(original), facts(rewritten)
    # A name may start a sentence in one version and sit mid-sentence in the other.
    all_a = {NUMBER_WORDS.get(w, w) for w in words_of(normalise(original))}
    all_b = {NUMBER_WORDS.get(w, w) for w in words_of(normalise(rewritten))}
    lost = [v for k, v in before.items() if k not in all_b]
    added = [v for k, v in after.items() if k not in all_a]
    if lost:
        problems.append("Facts missing from the rewrite: " + ", ".join(sorted(lost)))
    if added:
        problems.append("New names or numbers not in the original: " + ", ".join(sorted(added)))

    # Stock phrases are meant to disappear, so they do not count as lost content.
    stems_a = []
    for sentence, tokens in zip(a["sentences"], a["tokens"]):
        stock = {stem(w) for i, j, _ in trie.find_all(tokens) for w in tokens[i:j]}
        stems_a += [t for t in content_stems(sentence) if t not in stock]
    stems_b = [t for s in b["sentences"] for t in content_stems(s)]
    va, vb = tfidf_vectors([stems_a, stems_b])
    similarity = cosine(va, vb)
    if similarity < 0.30:
        problems.append(f"Content overlap is low ({similarity:.2f}). Reread both texts for lost meaning.")

    for s in b["sentences"]:
        for p in patterns_in(s, kind):
            problems.append(f"Pattern still there ({p}): {s}")
        for _, _, (phrase, _) in trie.find_all(words_of(s)):
            problems.append(f'AI phrase still there ("{phrase}"): {s}')

    flat_a = [w for t in a["tokens"] for w in t]
    flat_b = [w for t in b["tokens"] for w in t]
    distance, ops = edit_distance(flat_a, flat_b)
    changed = distance / max(len(flat_a), len(flat_b))
    copied = []
    for i, t in enumerate(b["tokens"]):
        run = longest_common_run(t, flat_a)
        if len(run) >= (10 if kind == "research" else 8):
            copied.append(f'S{i + 1}: "{" ".join(run)}"')
    if copied:
        problems.append("Wording copied from the original, " + "; ".join(copied))

    ratio = len(flat_b) / len(flat_a)
    # Emails lose their polite formulas, so they may shrink more.
    if not 0.5 <= ratio <= 1.5:
        problems.append("Far shorter than the original: check that no point is missing." if ratio < 1 else "Far longer than the original: something was added.")
    if b["spread"] < 0.3 and len(b["sentences"]) > 3:
        problems.append(f"Sentence lengths are still even {b['lengths']}.")
    if kind == "research" and re.search(r"\b\w+n't\b|\b(it's|we're|we've|we'd|i'm|that's)\b", rewritten.lower()):
        problems.append("Contraction in a research paper.")

    problems += tone_problems(b["sentences"], kind)

    print(f"CHECK ({label(kind)})")
    print(f"{'':26}{'original':>10}{'rewrite':>10}")
    for name, key, form in (("Words", None, "d"), ("Sentences", "sentences", "d"),
                            ("Length variation", "spread", ".2f"), ("AI phrases", "phrase_hits", "d"),
                            ("Sentence patterns", "pattern_hits", "d"), ("Reading ease", "flesch", ".0f")):
        x, y = ((len(flat_a), len(flat_b)) if key is None else
                (len(a[key]), len(b[key])) if key == "sentences" else (a[key], b[key]))
        print(f"{name:26}{format(x, form):>10}{format(y, form):>10}")
    detector = Detector()
    x, y = (detector.probability(" ".join(t["sentences"])) for t in (a, b))
    print(f"{'Practice detector (AI)':26}{format(x, '.0%'):>10}{format(y, '.0%'):>10}")
    if y > 0.2:
        problems.append("Practice detector is above 20%. Strongest AI pull: " + strongest(detector, b["sentences"]))
    print(f"Words changed (edit distance): {changed:.0%}  "
          f"keep {ops['keep']}, replace {ops['replace']}, insert {ops['insert']}, delete {ops['delete']}")
    print(f"Content similarity (TF-IDF cosine): {similarity:.2f}")
    print(f"Facts kept: {len(before) - len(lost)} of {len(before)}")
    print("\n" + ("PASSED: no problems found." if not problems else "FIX THESE"))
    for i, p in enumerate(problems, 1):
        print(f"{i}. {p}")
    return problems, y


def guess_kind(text):
    low = text.lower()
    if re.search(r"dear hiring|position|vacancy", low) and "dear" in low:
        return "cover"
    if re.search(r"^(subject:|dear |hi |hello )", low, re.M):
        return "email"
    if re.search(r"\bp\s*[<=>]\s*0?\.\d|et al\.|\b(this|the present) (study|paper)\b|\brespondents\b|\[\d+\]", low):
        return "research"
    return "article"


def tone_problems(sentences, kind):
    """Signs of an office tone. Research papers are meant to be formal."""
    if kind == "research" or len(sentences) < 4:
        return []
    text, found = " ".join(sentences), []
    if not re.search(r"\b\w+(n't|'m|'ve|'re|'ll|'d)\b|\b(it|that|there|he|she|what)'s\b", text, re.I):
        found.append("Formal tone: no contraction in the whole text.")
    if not re.search(r"[(?]|(^|[.!?] )(And|But|So)\b|\b(actually|really|pretty|quite)\b", text):
        found.append("Flat tone: no aside, question, 'But ...' opening or spoken word anywhere.")
    last = sentences[-1].lower()
    if re.search(r"\b(taught me|reminds? (me|us|you)|that'?s what|in the end|after all|worth (it|the|every)|what (sticks|matters|counts)"
                 r"|more than [^.]* ever|makes? all the difference)\b", last):
        found.append(f"The last sentence is a lesson or slogan. Cut it or end on a plain detail: {sentences[-1]}")
    return found


def report_new(text, trie, kind):
    """Check a newly written text that has no original."""
    s = study(text, trie, kind)
    if not s["sentences"]:
        sys.exit("No body text found.")
    detector, problems = Detector(), []
    score = detector.probability(" ".join(s["sentences"]))
    for sentence, phrases, patterns in zip(s["sentences"], s["phrases"], s["patterns"]):
        problems += [f'AI phrase ("{phrase}"): {sentence}' for phrase, _ in phrases]
        problems += [f"Pattern ({p}): {sentence}" for p in patterns]
    problems += tone_problems(s["sentences"], kind)
    if kind != "research" and len(facts(text)) < 2:
        problems.append("Too general: fewer than two names, places, days or numbers. Say who, where and when.")
    if s["spread"] < 0.3 and len(s["sentences"]) > 3:
        problems.append(f"Sentence lengths are even {s['lengths']}.")
    for i, j, _ in s["repeats"]:
        problems.append(f"S{i + 1} and S{j + 1} say nearly the same thing.")
    if score > 0.2:
        problems.append("Practice detector is above 20%. Strongest AI pull: " + strongest(detector, s["sentences"]))
    print(f"CHECK ({label(kind)}, new text)")
    print(f"Sentences: {len(s['sentences'])}   Words: {sum(s['lengths'])}   Length variation: {s['spread']:.2f}   "
          f"Reading ease: {s['flesch']:.0f}")
    print(f"Practice detector: {score:.0%} AI")
    print("\n" + ("PASSED: no problems found." if not problems else "FIX THESE"))
    for i, p in enumerate(problems, 1):
        print(f"{i}. {p}")
    return problems, score


# ================================================== sentence choice (dynamic programming)
def read_slots(path):
    slots, block, breaks = [], [], set()
    with open(path, encoding="utf-8") as handle:
        for line in list(handle) + [""]:
            line = line.strip()
            if line and line != "---":
                block.append(line)
                continue
            if block:
                slots.append(block)
                block = []
            if line == "---":
                breaks.add(len(slots))
    return slots, breaks


def flatness(sentence):
    """Penalty for wordy, predictable sentences.

    Perplexity detectors flag text whose next word is easy to guess. A sentence
    made mostly of function words ("it is one of the things that you have to...")
    is easy to guess, so the share of function words above 45% costs extra.
    """
    words = words_of(sentence)
    if len(words) < 6:
        return 0.0
    return 20 * max(0.0, sum(w in STOP for w in words) / len(words) - 0.45)


def neighbour_penalty(u, v):
    a, b = words_of(u), words_of(v)
    if not a or not b:
        return 0.0
    penalty = 0.0
    if abs(len(a) - len(b)) <= 0.2 * max(len(a), len(b)):
        penalty += 0.6
    if a[0] == b[0]:
        penalty += 0.6
    return penalty


def choose(slots, own_cost):
    best = [[own_cost(v) for v in slots[0]]]
    back = [[None] * len(slots[0])]
    for i in range(1, len(slots)):
        row, links = [], []
        for v in slots[i]:
            costs = [best[i - 1][k] + neighbour_penalty(u, v) for k, u in enumerate(slots[i - 1])]
            k = costs.index(min(costs))
            row.append(costs[k] + own_cost(v))
            links.append(k)
        best.append(row)
        back.append(links)
    k = best[-1].index(min(best[-1]))
    total, picks = best[-1][k], []
    for i in range(len(slots) - 1, -1, -1):
        picks.append(k)
        k = back[i][k]
    return total, picks[::-1]


def run_choose(args):
    slots, breaks = read_slots(args.files[0])
    if not slots:
        sys.exit("No sentences found.")
    detector, trie = Detector(), load_trie()

    def own_cost(sentence, strength):
        phrases = trie.find_all(words_of(sentence))
        return strength * detector.pull(sentence)[0] + flatness(sentence) + 2 * len(phrases) + len(patterns_in(sentence, args.kind))

    for i, versions in enumerate(slots, 1):           # a version that drops a fact is a warning
        numbers = [{k for k, _ in facts(v).items() if k[0].isdigit()} for v in versions]
        if any(n != numbers[0] for n in numbers):
            print(f"Warning: the versions of sentence {i} do not hold the same numbers.")
    # Pushing the practice detector to zero makes text bland, and bland text is
    # what perplexity detectors flag. So use the weakest push that gets under 20%.
    for strength in (0.2, 0.4, 0.6, 0.8, 1.0):
        _, picks = choose(slots, lambda v: own_cost(v, strength))
        text = ""
        for i, k in enumerate(picks):
            text += ("\n\n" if i in breaks and i else " " if i else "") + slots[i][k]
        if detector.probability(text) <= 0.18:
            break
    with open(args.out, "w", encoding="utf-8") as handle:
        handle.write(text + "\n")
    print(f"Chose from {sum(map(len, slots))} versions of {len(slots)} sentences. Versions picked: "
          + " ".join(str(k + 1) for k in picks))
    print(f"Practice detector: {detector.probability(text):.0%} AI. Saved to {args.out}.")


RULES = {
    "email": "Say what happened, then what you need. Subject of two to four plain words, short greeting, sign-off of one word and the name.",
    "cover": "Start with one piece of real work and what went wrong in it. Job title later, in passing. Never name a quality, show it.",
    "research": "Formal and exact, no contractions. One result per sentence, explained in the next. Do not make up studies or numbers.",
    "article": "Take a side. Two or three points only, each shown through a small scene. Never one benefit per paragraph.",
}
STATE = "humanizer_state.json"


def run_start(kind, task):
    with open(STATE, "w", encoding="utf-8") as handle:
        json.dump({"kind": kind, "task": task, "round": 0, "best": None}, handle)
    print(f"STARTED: {task} / {label(kind)}")
    print(f"For this type: {RULES[kind]}")
    if kind != "research":
        print("Sound like one person talking: contractions, one feeling, one aside in brackets or a sentence with But or So.")
    if task == "rewrite":
        if not os.path.exists("original.txt"):
            print("STOP: save the person's text to original.txt first, then run start again.")
            return
        with open("original.txt", encoding="utf-8") as handle:
            report_analysis(handle.read(), load_trie(), kind)
        print("\nKeep every fact. Start with a concrete point from the middle, not with the opening idea.")
    elif kind != "research":
        print("Name at least one person or place and one day, time or number. Make up ordinary ones if none were given.")
    print("\nNEXT STEP: write variants.txt with two or three versions of EVERY sentence, one per line, a blank line "
          "between sentences and --- between paragraphs. Body text only. Then run: python3 humanizer.py next")
    print("Do not show the person anything yet.")


def run_next():
    if not os.path.exists(STATE):
        sys.exit("Run this first: python3 humanizer.py start TYPE write   (or: start TYPE rewrite)")
    with open(STATE, encoding="utf-8") as handle:
        state = json.load(handle)
    with open("variants.txt", encoding="utf-8") as handle:
        written = handle.read().strip()
    if written == state.get("last"):
        print("STOP: variants.txt has not changed, so this round does not count. Write new versions first, then run next again.")
        return
    kind, state["round"], state["last"] = state["kind"], state["round"] + 1, written
    slots, _ = read_slots("variants.txt")
    if slots and sum(map(len, slots)) < 1.6 * len(slots):
        print("STOP: most sentences have only one version. Write two or three for each, then run next again.")
        return
    quiet = io.StringIO()
    with contextlib.redirect_stdout(quiet):
        run_choose(argparse.Namespace(files=["variants.txt"], kind=kind, out="result.txt"))
        with open("result.txt", encoding="utf-8") as handle:
            text = handle.read().strip()
        if state["task"] == "rewrite":
            with open("original.txt", encoding="utf-8") as handle:
                problems, score = report_check(handle.read(), text, load_trie(), kind)
        else:
            problems, score = report_new(text, load_trie(), kind)
    with open("report.txt", "w", encoding="utf-8") as handle:
        handle.write(quiet.getvalue())
    if not state["best"] or [len(problems), score] < state["best"][:2]:
        state["best"] = [len(problems), score, text]
    done = not problems or state["round"] >= 5
    with open(STATE, "w", encoding="utf-8") as handle:
        json.dump(state, handle)
    if done:
        print("PASSED" if not problems else "ROUND 5 OF 5: this is the best version so far.")
        print("NEXT STEP: read the text below once. Fix by hand any wrong grammar, contradiction or slogan at the end.")
        print("Then add the subject, greeting and sign-off if the type has them and give the person ONLY the finished text.")
        print("\n" + state["best"][2])
        return
    print(f"ROUND {state['round']} OF 5: NOT FINISHED. DO NOT SHOW THIS TEXT TO THE PERSON.")
    print("\n" + text + "\n\nWHAT IS WRONG")
    for i, p in enumerate(problems, 1):
        print(f"{i}. {p}")
    print("\nNEXT STEP: in variants.txt put two or three NEW versions of the sentences named above. Do not swap single "
          "words, say it another way" + (" with the same facts and nothing new. " if state["task"] == "rewrite" or kind == "research"
                                       else ": name the person, the object or the moment. ") + "Then run: python3 humanizer.py next")


def main():
    command, rest = (sys.argv[1:2] or [""])[0], sys.argv[2:]
    if command == "start" and len(rest) == 2 and rest[0] in RULES and rest[1] in ("write", "rewrite"):
        return run_start(*rest)
    if command == "next":
        return run_next()
    if command == "report" and os.path.exists("report.txt"):
        with open("report.txt", encoding="utf-8") as handle:
            return print(handle.read())
    if command == "check" and 1 <= len(rest) <= 3:       # check any text: check FILE [TYPE] or check ORIGINAL FILE [TYPE]
        kind = rest.pop() if rest[-1] in RULES else None
        texts = []
        for path in rest:
            with open(path, encoding="utf-8") as handle:
                texts.append(handle.read())
        kind = kind or guess_kind(texts[0])
        report_new(texts[0], load_trie(), kind) if len(texts) == 1 else report_check(*texts, load_trie(), kind)
        return
    print("Use: start TYPE write | start TYPE rewrite | next | report | check FILE TYPE\n"
          "TYPE is email, cover, research or article.")


main()
# END PROGRAM
```
