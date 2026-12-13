---
layout:     post
title:      "Cosa \"sanno fare\" gli LLM per la cyber defense"
date:       2026-11-20 21:00:00 +0200
categories: [cyber-security]
image:      /assets/images-posts/
---

Il 19 novembre sono stato ospite, ancora una volta, degli amici di [ATED](https://ated.ch) in occasione del *Festival AI* di Lugano. Ho già raccontato quanto l'associazione ed il team abbia una invidiabile competenza in tema di realizzazione di eventi a tema in occasione delle ultime edizioni del [Cyber Security Day](https://ated.ch/cyber-securit-day) e ancora una volta posso solo confermare il livello di competenza: cinque sale con talk paralleli, personalità illustri nel mondo infosec, decine di progetti e stand interessanti, l'apprezzatissima partecipazione delle scuole locali.

Ovviamente i temi che ho portato nella mia sessione avevano come focus la sicurezza delle informazioni e l'informatica come scienza con l'obiettivo di discutere e presentare cosa si sta facendo, concretamente, per misurare le potenzialità delle AI, o meglio degli LLM, quando sottoponiamo loro problemi relativi alle esigenze di info security, soprattuto in contesti di defense.

Non ho intenzione di condensare 25 minuti di chiacchiere in un post+video anche perché il materiale preparato per un talk tecnico non è particolarmente affine al formato divulgativo che cerco di utilizzare sul blog e su YouTube. Penso invece sia interessante esplorare con qualche esempio il concetto di detection nelle tre forme che ho raccontato durante la sessione: tramite regole di collerazione, tramite machine learning e tramite LLM.

# Introduzione e contestualizzazione

Se parliamo di difesa dalle minacce cyber dobbiamo necessariamente spendere due parole sul funzionamento dei sistemi che "tradizionalmente" usiamo: SIEM, EDR, XDR, MDR, ecc. Mi perdonerete qualche iper-semplificazione al fine di non scrivere un blog-post infinito e vi prometto che nei video cercherò di approondire alcuni temi.

# Regole di correlazione

