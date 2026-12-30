---
name: analisi-tecnica-grafici
description: "Esegue un'analisi tecnica multi-timeframe completa (breve e lungo periodo) a partire da grafici caricati dall'utente (azioni, ETF, indici, materie prime) integrando medie mobili, MACD, RSI, Volume Profile e indicatori avanzati consigliati. Usa questa skill ogni volta che l'utente carica uno o piu screenshot di grafici di trading (es. Fineco, TradingView) o chiede un'analisi tecnica, livelli di supporto e resistenza, lettura di indicatori o scenari operativi su un grafico."
---

# Analisi Tecnica Multi-Timeframe

Esegui un'analisi tecnica strutturata, rigida e multi-timeframe combinando i grafici di breve e lungo periodo forniti dall'utente, gli indicatori gia presenti a schermo e un set di indicatori complementari per validare trend, momentum, volumi e volatilita.

## Quando Utilizzare Questa Skill

Attiva questa skill quando:

- L'utente carica uno o piu grafici finanziari (es. timeframe 1W/1M per il lungo periodo e 1D/4H per il breve periodo).
- L'utente chiede di individuare supporti, resistenze, trend, segnali di ingresso/uscita o rischi di falso breakout.
- L'utente chiede un'analisi tecnica completa su un titolo o ETF/ETC basata su screenshot o parametri tecnici.

## Set di Indicatori Analizzati

Analizza sempre i seguenti gruppi di indicatori, distinguendo tra quelli visibili nel grafico dell'utente e quelli complementari consigliati:

### 1. Indicatori Core (Trend, Momentum e Volumi)

- **Medie Mobili (EMA 20, EMA 50, SMA 200):** per identificare il trend primario, i supporti/resistenze dinamici e gli incroci chiave (Golden Cross / Death Cross).
- **MACD (12, 26, 9):** per valutare direzione del momentum, posizione rispetto alla linea dello zero, incroci con la Signal Line e divergenze prezzo-indicatore.
- **RSI (14):** per misurare la forza relativa (soglia spartiacque dei 50 punti), condizioni di ipercomprato (>70) o ipervenduto (<30) e divergenze.
- **Volume Profile (VPVR) e Volumi Standard:** per individuare i nodi di volume (aree di alto scambio che fungono da magneti o barriere) e verificare la validita dei breakout.

### 2. Indicatori Complementari Consigliati (da integrare o verificare)

- **ATR (Average True Range, 14):** per misurare la volatilita reale del titolo e calibrare la distanza di stop loss e fasce di prezzo senza farsi buttare fuori dal rumore di mercato.
- **ADX (Average Directional Index, 14):** per distinguere un trend direzionale forte (ADX > 25) da una fase laterale di accumulazione/distribuzione (ADX < 20) in cui il MACD genera falsi segnali.
- **Bande di Bollinger (20, 2):** per individuare fasi di compressione della volatilita (squeeze) che precedono movimenti esplosivi ed eccessi di deviazione dal prezzo medio.
- **Ritracciamenti di Fibonacci:** da applicare tra i principali minimi e massimi di ciclo sul grafico settimanale per stimare target e livelli di ritracciamento intermedi (38,2%, 50%, 61,8%).

## Procedura di Analisi (Workflow)

Segui questi passaggi in ordine ogni volta che ricevi uno o piu grafici:

### Fase 1: Verifica dei Timeframe e Contesto

- Identifica subito il titolo, il prezzo attuale e i timeframe presenti negli screenshot (es. Settimanale/Mensile per il lungo periodo; Giornaliero/4H per il breve periodo).
- Se l'utente fornisce un solo grafico (es. solo settimanale o solo giornaliero), svolgi comunque l'analisi completa su quel timeframe e specifica alla fine quale secondo timeframe caricare per completare la visione multi-timeframe.

### Fase 2: Analisi di Lungo Periodo (Timeframe 1W / 1M)

- Definisci la struttura primaria: trend rialzista, trend ribassista o fase laterale (accumulazione/distribuzione).
- Individua i **supporti di lungo periodo** (minimi pluriennali, SMA 200 giornaliera, SMA 50/200 settimanale, soglie psicologiche).
- Individua le **resistenze di lungo periodo** (massimi storici ATH, massimi di ciclo, ex supporti violati, nodi principali del Volume Profile).

### Fase 3: Analisi di Breve Periodo (Timeframe 1D / 4H)

- Valuta l'allineamento rispetto al lungo periodo (il breve conferma il lungo o sta ritracciando?).
- Individua i **supporti e le resistenze di breve periodo** (Swing Lows/Highs degli ultimi 1-3 mesi, retest di livelli appena rotti, EMA 20 ed EMA 50).
- Segnala eventuali pattern di prezzo o candele di rifiuto (lunghe ombre superiori/inferiori, doppi minimi/massimi, compressioni).

### Fase 4: Lettura Integrata degli Indicatori e Filtro Falsi Breakout

- Sintetizza in una tabella i segnali di Medie Mobili, MACD, RSI e Volumi/Volume Profile su entrambi i timeframe.
- Applica la **checklist anti-falso breakout**: verifica se eventuali rotture recenti hanno chiusura netta oltre il livello, aumento dei volumi e assenza di divergenze ribassiste/rialziste su RSI e MACD.
- Indica quali degli indicatori complementari (ATR, ADX, Bande di Bollinger, Fibonacci) aggiungere sul grafico per chiarire eventuali dubbi (es. usare ADX se il titolo e laterale, o ATR per stimare l'ampiezza del movimento).

### Fase 5: Sintesi Operativa e Scenari

Concludi sempre con tre scenari oggettivi basati sui livelli individuati (senza fornire consigli finanziari personalizzati):

1. **Scenario Rialzista (Breakout):** livello esatto da superare in chiusura e target successivi.
2. **Scenario di Ritracciamento (Pullback / Retest):** fascia di supporto dove attendere una tenuta o un rimbalzo.
3. **Scenario Ribassista (Invalidazione):** livello la cui rottura al ribasso compromette la struttura attuale.

## Gotchas e Regole di Qualita

- **Fasce, non prezzi al centesimo:** esprimi sempre supporti e resistenze come intervalli di prezzo (es. 13,20 - 13,50 EUR) per riflettere la reale dinamica degli ordini.
- **Gerarchia dei timeframe:** dai sempre priorita ai livelli del grafico settimanale/mensile quando entrano in conflitto con quelli giornalieri o a 4 ore.
- **Chiarezza visiva:** usa tabelle Markdown per confrontare i livelli e gli indicatori tra breve e lungo periodo, mantenendo i punti operativi sintetici e leggibili a colpo d'occhio.
