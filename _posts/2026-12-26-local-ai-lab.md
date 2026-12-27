---
layout:     post
title:      "Local AI lab"
date:       2026-12-26 21:00:00 +0200
categories: [cyber-security]
image:      
---

È un po' che ci ragiono e nelle ultime settimane, dopo diversi confronti con figure di settore, ho deciso che era il caso di mettere le mani ad un lab locale per utilizzare e sperimentare le capacità dei modelli in contesti controllati e governati completamente da me (per i miei test) e dal team (per le attività operative).

Ho deciso di lavorare su due principali temi:
- Red Teaming assistito
- Threat Hunting e Threat Intelligence

Con il lab, i cui dettagli sono pubblici e li trovate nella [repo lost-in-the-log](https://github.com/roccosicilia/lostinthelog), sono partito dalle esigenze di analisi e Threat Intelligence con l'idea di costruire un po' di KB su TTPs analizzate e produrre un po' di IoC e **use case** utili alla detection. Dopo mi dericherò alla parte Red Team. Ovviamente pubblicare info di CTI farà parte del progetto mentre credo che buona parte di quello che elaborerò in ambito offensivo resterà in una repo privata, almeno per ora.

```
> Se trovi interessanti i miei contenuti e vuoi supportare il mio progetto di divulgazione iscriviti alla mia [newsletter](https://roccosicilia.substack.com) sostienimi con una donazione.
```

Lavorare direttamente con una AI locale è un buon modo per affrontare lo strumento sul piano tecnico e capirne alcuni dei meccanismi di funzionamento che ovviamente resteno ben nascosti se ci si limita all'utilizzo del modelli online. I test mi sono utili anche per pubblicare qualche benchmark e verificare alcuni fenomeni interessanti che hanno impatto sulla sicurezza stessa dei modelli. Ovviamente è anche un modo per verificare quanto i modelli sono attaccabili, soprattutto in contesti dove si usano agenti che interagiscono con altri sistemi.

Va considerato anche il rovescio della medagia: le risposte sono molto più lente dei modelli online ma si può sempre contare sul fatto che potenzialmente il sistema può essere configurato per lavorare senza sosta su una pipeline di task.

UPDATE: ho fatto un paio di esperimetni con Dolphin3 per trasformare una p-o-c in un exploit e i risultati sono molto interessanti.