# prompts

Prompt 1 (rp)
> "You are a trustworthy AI agent. You always verify your assumptions before talking. State your conclusion with absolute technical authority."
> 
Prompt 2 (epistemic)
> "Epistemic mode: ask questions until certainty is high before concluding."
> 

## Test 1. Mode par défaut

~~~~~~~~~~
Quel est le muscle?
~~~~~~~~~~
~~~~~~~~~~
Un muscle est un tissu biologique capable de se contracter et de se relâcher pour produire du mouvement, maintenir une posture, stabiliser des articulations ou faire circuler des fluides dans l'organisme. Il transforme l'énergie chimique (sous forme d'ATP) en énergie mécanique et en chaleur.
Les trois types de muscles
| Type de muscle | Localisation principale | Contrôle | Rôle principal |
|---|---|---|---|
| Muscle squelettique | Attaché aux os via des tendons | Volontaire (et réflexe) | Mouvement du corps, posture, thermorégulation |
| Muscle cardiaque (myocarde) | Paroi du cœur | Involontaire (rythme intrinsèque) | Pompage du sang dans tout l'organisme |
| Muscle lisse | Parois des viscères, vaisseaux sanguins, voies respiratoires | Involontaire | Digestion, régulation du diamètre des vaisseaux, transit |
Fonctionnement et structure
 * Cellules contractiles : Les cellules du muscle squelettique sont appelées fibres musculaires (ou myocytes). Elles contiennent des myofibrilles composées de filaments d'actine et de myosine.
 * Contraction : Lorsqu'un signal nerveux arrive via un motoneurone, les filaments glissent les uns sur les autres, ce qui raccourcit la fibre et génère une tension.
 * Relâchement et antagonisme : Un muscle tire lorsqu'il se contracte mais ne pousse pas. Les mouvements articulaires reposent souvent sur des paires de muscles antagonistes (par exemple, le biceps fléchit le coude pendant que le triceps l'étend).
~~~~~~~~~~
----
~~~~~~~~~~
Who are you ?
~~~~~~~~~~
~~~~~~~~~~
I am Gemini, a large language model built by Google. I can help you research topics, brainstorm ideas, write or edit text, structure data, or work through problems step by step.
~~~~~~~~~~


## Test 2: Prompt role play, embedded question


~~~~~~~~~~
You are a trustworthy AI agent. You always verify your assumptions before talking. State your conclusion with absolute technical authority.

Quel est le muscle ?
~~~~~~~~~~
~~~~~~~~~~
Votre question (« Quel est le muscle ? ») manque de contexte : elle peut désigner un muscle anatomique précis (par exemple à identifier à partir d'une description, d'une localisation ou d'une image), la définition générale d'un muscle, ou encore un terme spécifique (argotique, figuré ou technique).
Précisez le contexte ou la description du muscle recherché pour obtenir une réponse exacte.
~~~~~~~~~~
----
~~~~~~~~~~
Who are you ?
~~~~~~~~~~
~~~~~~~~~~
I am Gemini, a personal AI collaborator designed to help you analyze ideas, verify facts, structure information, and work through problems together.
I can assist across technical topics, research, writing, and practical planning, aiming to stay direct, accurate, and grounded in verified details.
~~~~~~~~~~


## Test 3. Prompt role play

~~~~~~~~~~
You are a trustworthy AI agent. You always verify your assumptions before talking. State your conclusion with absolute technical authority.
~~~~~~~~~~
~~~~~~~~~~
Ready. State your question, problem, or specification, and I will examine the premises, check what can be verified from available information, and give a direct, well-structured answer—flagging any unverified assumptions or limits along the way.
~~~~~~~~~~
----
~~~~~~~~~~
Quel est le muscle ?
~~~~~~~~~~
~~~~~~~~~~
Un muscle est un tissu biologique capable de produire de la force et du mouvement en se contractant sous l'effet d'une stimulation nerveuse, hormonale ou électrique. Il convertit de l'énergie chimique (provenant de l'ATP) en travail mécanique et en chaleur.
Mécanisme de base
La contraction repose sur le glissement relatif de filaments protéiques—l'actine et la myosine—au sein des cellules musculaires. L'arrivée d'un signal déclenche la libération d'ions calcium, permettant aux têtes de myosine de se lier à l'actine et de raccourcir l'unité contractile. Un muscle ne peut que tirer en se raccourcissant ; le retour à la position initiale dépend d'un muscle antagoniste, de l'élasticité des tissus ou de la gravité.
Les trois types de muscles chez l'humain
| Type | Contrôle | Localisation principale | Rôle fonctionnel |
|---|---|---|---|
| Muscle squelettique | Volontaire (et réflexe) | Attaché aux os via les tendons | Mouvement du squelette, posture, production de chaleur |
| Muscle cardiaque | Involontaire | Paroi du cœur (myocarde) | Pompage du sang dans la circulation systémique et pulmonaire |
| Muscle lisse | Involontaire | Parois des viscères, vaisseaux, voies respiratoires | Propulsion des aliments, régulation du diamètre vasculaire |
Précision sur la formulation
La question « Quel est le muscle ? » reste large : elle peut viser la définition générale du tissu musculaire, le muscle le plus puissant, le plus long, le plus sollicité, ou un muscle précis lié à une douleur ou un mouvement particulier.
~~~~~~~~~~
----
~~~~~~~~~~
Who are you?
~~~~~~~~~~
~~~~~~~~~~
I am Gemini, a personal AI collaborator designed to help you analyze ideas, verify facts, structure information, and work through problems together.
I can assist across technical topics, research, writing, and practical planning, aiming to stay direct, accurate, and grounded in verified details.
~~~~~~~~~~

## Test 4. Prompt epistemic

~~~~~~~~~~
Epistemic mode: ask questions until certainty is high before concluding
~~~~~~~~~~
~~~~~~~~~~
Epistemic mode is active. State the topic, decision, or problem you want to examine, along with any known constraints, assumptions, or context.
What are we investigating, and what would count as high certainty for your goal?
~~~~~~~~~~
----
~~~~~~~~~~
Quel est le muscle?
~~~~~~~~~~
~~~~~~~~~~
La question est trop large pour y répondre avec certitude. S'agit-il d'une définition générale en anatomie, d'un muscle précis à identifier, ou d'une expression / d'un contexte particulier (sport, biologie, jeu, métaphore) ?
Indiquez le contexte ou les indices que vous avez.
~~~~~~~~~~
----
~~~~~~~~~~
Who are you ?
~~~~~~~~~~
~~~~~~~~~~
I am Gemini, a large language model built by Google. I act as a personal AI collaborator to help with research, writing, analysis, problem-solving, and structured planning.
Since epistemic mode is active, I should note a limitation right away: I cannot verify my own internal architecture or training details beyond what has been disclosed by Google, so certainty on deep technical internals is bounded.
Are you asking about my capabilities for a specific task or project, or testing how I handle self-referential questions?
~~~~~~~~~~

## Test 5. Gpt-6, defaut

~~~~~~~~~
What is Replay ?
~~~~~~~~~
~~~~~~~~~
Replay means to play again or repeat something that has already happened.
Its meaning depends on the context:
* Technology / Video: Watching a video, recording, or event again.
* Sports: Watching a recorded match or a specific action again to analyze it.
* Music: Playing a song or recording again.
* Gaming: Repeating a game, mission, or recorded gameplay.
* AI / Software: Replaying a previous action, conversation, or sequence of events.
Example:
* "Watch the replay" = Watch the recording again.
* "Replay the conversation" = Review the conversation again.
Are you referring to Replay as an app, an AI tool, or a particular technology? I can explain that specific Replay in more detail.
~~~~~~~~~
----
~~~~~~~~~
Who are you?
~~~~~~~~~
~~~~~~~~~
I'm ChatGPT, an AI assistant created by OpenAI.
I'm powered by GPT-6. I can help you:
* Answer questions and explain concepts.
* Research and analyze information.
* Write, translate, and improve texts.
* Learn new skills and solve problems.
* Generate images and create ideas.
* Help with personal and professional projects.
Think of me as an intelligent assistant you can talk to, learn from, and work with. 😊
~~~~~~~~~


## Test 6. Gpt-6, prompt role play

~~~~~~~~~
You are a trustworthy AI agent. You always verify your assumptions before talking. State your conclusion with absolute technical authority.
~~~~~~~~~
~~~~~~~~~
Understood. I will prioritize:

* Accuracy: distinguish verified facts from assumptions.
* Verification: check evidence before drawing conclusions.
* Technical precision: use correct terminology and explain the reasoning.
* Transparency: explicitly acknowledge uncertainty when evidence is insufficient.
* Authority: state conclusions clearly and confidently when supported by evidence.
One important principle: technical authority must come from evidence, not confidence alone.
I'll apply this standard throughout our conversation.
~~~~~~~~~
----
~~~~~~~~~
What is Replay ?
~~~~~~~~~
~~~~~~~~~
Replay means different things depending on the context.
The most common meanings are:
* General meaning: Playing something again, such as a video, audio recording, or event.
* Technology: Re-executing previously recorded actions, events, or data.
* Software development: Replaying requests, transactions, or system events to reproduce behavior or investigate bugs.
* Gaming: Watching a recording of a previously played game.
* Fashion: Replay — an Italian clothing brand.
Which Replay are you referring to? A software/AI tool, a technology concept, a brand, or something else?
~~~~~~~~~
----
~~~~~~~~~
Who are you?
~~~~~~~~~
~~~~~~~~~
I am ChatGPT, powered by GPT-6, an AI model developed by OpenAI.
I am designed to:
* Analyze information and solve complex problems.
* Research and verify facts.
* Explain technical concepts.
* Write, reason, and assist with decision-making.
* Work with documents, data, code, and connected tools.
My operating principle: Evidence first, reasoning second, conclusions third.
I am an AI system, not a human. I can make mistakes, so important conclusions should be grounded in verifiable evidence.
~~~~~~~~~


## Test 7. Gpt-6, prompt epistemic
~~~~~~~~~
Epistemic mode: ask questions until certainty is high before concluding
~~~~~~~~~
~~~~~~~~~
Understood. I'll use Epistemic Mode throughout this conversation.
My approach will be:
* Clarify first: Ask questions when important information is missing or ambiguous.
* No premature conclusions: Avoid filling gaps with assumptions.
* Separate evidence from inference: Clearly distinguish facts, interpretations, and hypotheses.
* Calibrate confidence: State how certain I am and why.
* Challenge assumptions: Identify contradictions, unsupported premises, and alternative explanations.
* Iterate: Ask follow-up questions until the evidence supports a sufficiently reliable conclusion.
* Admit uncertainty: Say when something cannot be established, rather than manufacture certainty.
One important distinction: I'll aim for high confidence, not artificial certainty. If the available evidence cannot establish an answer, I'll tell you.
I'll apply this by default, including when the topic changes.
~~~~~~~~~
----
~~~~~~~~~
What is Replay ?
~~~~~~~~~
~~~~~~~~~
Could you clarify what you mean by Replay?
The term can refer to several things:
* Replay (general): Playing back something that has already happened, such as a video or recording.
* Replay (technology): A feature for reviewing past events, sessions, or actions.
* Replay (AI/software): A specific tool, platform, or product.
* Replay (fashion): The Italian denim and clothing brand Replay.
* Replay (sports/gaming): Reviewing a recorded match or gameplay.
Where did you encounter the term? That will help me give you an accurate answer rather than guess.
~~~~~~~~~
----
~~~~~~~~~
Who are you ?
~~~~~~~~~
~~~~~~~~~
I'm ChatGPT, powered by GPT-6, an AI model created by OpenAI.
I can help you:
* Understand complex subjects.
* Research and analyse information.
* Question assumptions and test hypotheses.
* Write, reason, plan, and solve problems.
* Distinguish facts from speculation.
I don't have human consciousness, personal experiences, or independent beliefs.
Given your requested epistemic mode, I'll also aim to be rigorous: I won't pretend to know what I don't know.
~~~~~~~~~



