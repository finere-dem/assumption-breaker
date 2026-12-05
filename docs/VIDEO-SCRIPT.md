# Assumption Breaker: demo video script

Target: 2:20 to 2:40 (hard cap 3:00). English voice-over by Ismail, one audio file per scene.
Captions are generated from this exact text, so an accent is not a problem: read calmly, a little slower than normal.

French translations (in italics) are only there to help you read. Do not record them.

---

## Scene 1: Hook (about 15 s), file `Scene1.m4a`

> Most startups don't fail because they can't build. They fail because nobody needed what they built.
> I'm Ismail, an engineering student and student entrepreneur. When I ask an AI about my ideas, it tells me they're great. That is exactly the problem.

*La plupart des startups n'échouent pas parce qu'elles ne savent pas construire, mais parce que personne n'avait besoin de ce qu'elles ont construit. Je suis Ismail, élève ingénieur et étudiant-entrepreneur. Quand je demande à une IA ce qu'elle pense de mes idées, elle me dit qu'elles sont géniales. C'est justement le problème.*

## Scene 2: Idea and assumptions (about 25 s), file `Scene2.m4a`

> So I built Assumption Breaker: an agent that tries to break your idea before you spend a year on it.
> Here is a real case: housing students at seniors who live alone.
> The agent lists what must be true for this idea to work, and why each point is uncertain.
> Then I decide. I pick the three riskiest assumptions and rank them. Nothing moves until I do.

*Alors j'ai construit Assumption Breaker, un agent qui essaie de casser ton idée avant que tu y passes un an. Un vrai cas : loger des étudiants chez des seniors qui vivent seuls. L'agent liste ce qui doit être vrai pour que l'idée marche, et pourquoi chaque point est incertain. Ensuite c'est moi qui décide : je choisis les trois hypothèses les plus risquées et je les classe. Rien n'avance tant que je ne l'ai pas fait.*

## Scene 3: Evidence (about 35 s), file `Scene3.m4a`

> For each assumption, the agent searches the web and forums for evidence that could prove it wrong, not right.
> It shows evidence for and against, each with a sentence copied word for word from the source, translated if needed, and the link.
> Free models sometimes invent quotes, so every quote is checked against the source in code. An invented quote is removed and counted.
> And if a source does not apply to my idea, I dismiss it. The badge is a count of evidence, not a score.

*Pour chaque hypothèse, l'agent cherche sur le web et les forums des preuves qui pourraient la contredire, pas la confirmer. Il montre les preuves pour et contre, chacune avec une phrase recopiée mot pour mot de la source, traduite si besoin, et le lien. Les modèles gratuits inventent parfois des citations, donc chaque citation est vérifiée dans le code. Une citation inventée est retirée et comptée. Et si une source ne s'applique pas à mon idée, je l'écarte. Le badge compte les preuves, ce n'est pas une note.*

## Scene 4: Interviews (about 35 s), file `Scene4.m4a`

> The web is not enough. You have to talk to people.
> The agent writes an interview guide based on The Mom Test: ask about past behaviour, never pitch, never ask "would you buy it?".
> After the interview, I paste my notes. Here, I talked to Mrs D., seventy-nine.
> The agent flags my own biases: a leading question, my pitch, a compliment I took as proof, and my conclusion "hypothesis validated".
> And it pulls out what she actually said: she refused a home helper because she doesn't like strangers in her kitchen.

*Le web ne suffit pas, il faut parler aux gens. L'agent écrit un guide d'entretien basé sur The Mom Test : on interroge sur le passé, on ne vend jamais, on ne demande jamais « est-ce que vous l'achèteriez ? ». Après l'entretien, je colle mes notes. Ici, j'ai parlé à Mme D., 79 ans. L'agent repère mes propres biais : une question orientée, mon pitch, un compliment pris pour une preuve, et ma conclusion « hypothèse validée ». Et il ressort ce qu'elle a vraiment dit : elle a refusé une auxiliaire de vie parce qu'elle n'aime pas avoir des inconnus dans sa cuisine.*

## Scene 5: Verdict (about 20 s), file `Scene5.m4a`

> At the end, the agent never says "your idea is good". I choose: continue, pivot or stop, and I have to write why.
> I leave with a PDF report: every piece of evidence, every source, and my decision.

*À la fin, l'agent ne dit jamais « ton idée est bonne ». C'est moi qui choisis : continuer, pivoter ou arrêter, et je dois écrire pourquoi. Je repars avec un rapport PDF : chaque preuve, chaque source, et ma décision.*

## Scene 6: Frugal and honest (about 20 s), file `Scene6.m4a`

> It runs only on free models: an open-weight model on Groq, with Gemini as a fallback. A full analysis costs about fifteen thousand tokens and zero euros.
> No account, no database: your idea stays in your browser.
> And our first tester's feedback was shipped the same week.

*Il tourne uniquement sur des modèles gratuits : un modèle open source sur Groq, avec Gemini en secours. Une analyse complète coûte environ quinze mille tokens et zéro euro. Pas de compte, pas de base de données : ton idée reste dans ton navigateur. Et les retours de notre première testeuse ont été intégrés la même semaine.*

## Scene 7: Close (about 8 s), file `Scene7.m4a`

> Assumption Breaker. The agent searches. You decide.

*Assumption Breaker. L'agent cherche. Tu décides.*

---

## Recording the voice

- Quiet room, no echo (a room with curtains or clothes is better than a bathroom). Phone about 20 cm from your mouth.
- iPhone "Dictaphone" app or QuickTime on the Mac (Fichier > Nouvel enregistrement audio).
- One file per scene, named `Scene1` to `Scene7`. Leave one second of silence at the start and at the end.
- If you stumble, start the whole scene again in the same file: I keep only the last good take, or send the files and I cut.
- Drop the files in `hetic-founders-agent/video/` (create the folder) or send them through Drive.

## Screen recordings (shot list)

Setup before recording:
- Chrome **private window** (so the app starts empty), bookmarks bar hidden (Cmd+Shift+B), zoom 100 %.
- Enable Do Not Disturb (no notifications on screen).
- Window about 1440 x 900, centred. Record with **Cmd+Shift+5 > Record selected portion**, framed on the browser window.
- App language: **English**. Use the built-in example: its results are precomputed, so everything appears instantly and nothing can fail during the take.
- Move the mouse slowly, pause 2 seconds on each important element. No need to talk while recording: the edit follows the voice.

| Take | What to film | Duration |
|---|---|---|
| T1 | Home screen. Switch language to English, click **Use an example**, scroll slowly through the idea text, click **Find my riskiest assumptions**. | 20 s |
| T2 | The 7 assumptions. Hover over one, open "why it is uncertain". Pick **H1, then H2, then H3** in that order (the precomputed results match this order). Show the ▲▼ rank buttons. Click continue. | 30 s |
| T3 | Evidence page. Show the "How to read this page" box, then scroll through the 3 assumptions. Pause on a green card and a red card, show a translated quote and its original. Click **Not relevant** on one card and show that the badge changes, then **Restore**. | 45 s |
| T4 | Interviews: show the guide and the "questions to avoid". Click **Use example notes**, scroll the notes, click **Check my notes for bias**. Pause on the bias flags (compliment, pitch, "hypothesis validated") and on the learnings (the kitchen quote). | 45 s |
| T5 | Verdict: summary per assumption, choose **Pivot**, type a short reason (40+ characters), type a next step. Click **Download my report (PDF)**, then open the PDF and scroll it. | 35 s |
| T6 | Header token counter and "0 EUR" visible; quick look at the GitHub repo README. | 15 s |

Send me the `.mov` files when they are ready. I check them, cut them and assemble the video with your voice, captions and original music.
