Ik heb dit project opgezet met vanilla html, css en javascript en ik gebruik geen frameworks, modules etc. 

Na het bedenken van een idee voor deze opdracht, heb ik een schets gemaakt die [hier te bekijken is](https://github.com/PipHarsveld/podplaza/wiki/Eerste-prototype). In deze schets heb ik een aantal basisfunctionaliteiten uitgewerkt die horen bij een podcastapp. Deze functionaliteiten zijn onder andere het starten en pauzeren van een podcast, het aanpassen van de snelheid en het terug- en doorspoelen. Daarnaast heb ik ook een aantal functionaliteiten toegevoegd die specifiek gericht zijn op de wensen en eisen van Marie. Zo heb ik een transcriptie toegevoegd die per zin getoond wordt op het moment dat die zin uitgesproken wordt. Dit was nog best een uitdaging om te realiseren maar heb ik als volgt gedaan:

Ik ben begonnen met het opdelen van het transcript van de podcast in losse zinnen, inclusief begintijd en persoon die het zegt. Dit heb ik allemaal samengevoegd in een array die te vinden is in het bestand [captions.js](https://github.com/PipHarsveld/podplaza/blob/main/public/scripts/captions.js). Vervolgens heb ik een functie geschreven die de transcriptie per zin laat zien op het moment dat die zin uitgesproken wordt. Dit heb ik gedaan door de begintijd van de zin te vergelijken met de huidige tijd van de podcast. Als de huidige tijd van de podcast gelijk is aan of groter is dan de begintijd van de zin, dan wordt de zin getoond. Dit is de exacte code waar ik dat mee voor elkaar gekregen heb:

```javascript
// Show the caption based on the audio time
audio.addEventListener("timeupdate", () => {
  const totalTime = audio.duration;
  const percentage = (currentTime / totalTime) * 100;
  currentTime = audio.currentTime;

  slider.value = percentage;

  for (let i = 0; i < captions.length; i++) {
    if (currentTime >= captions[i].time) {
      caption.innerHTML = captions[i].caption;
    }
  }
});

// Update the audio time based on the slider value
slider.oninput = function () {
  audio.currentTime = (audio.duration / 100) * this.value;
};


// Update the current time display
function updateCurrentTime() {
  const currentTime = audio.currentTime;
  const minutes = Math.floor(currentTime / 60);
  const seconds = Math.floor(currentTime % 60);
  const formattedTime = `${minutes}:${seconds.toString().padStart(2, "0")}`;
  currentTimeElement.textContent = formattedTime;
}
```

Nadat ik dit voor elkaar had gekregen, de basisfunctionaliteiten werkend had en wat stijling had toegepast, ben ik gaan focussen op het toevoegen van vibratie. Het was nog best wat uitzoekwerk omdat ik hier nog niet eerder mee gewerkt had, maar met de volgende code is het wel gelukt:

```javascript
  if (currentTime >= 145 && currentTime < 146.5) {
    const pattern = [100, 100, 100]; // vibration pattern
    if ("vibrate" in navigator) {
      navigator.vibrate(pattern); // trigger vibration
    }
  } else if (currentTime >= 146.5) {
    if ("vibrate" in navigator) {
      console.log("stopping vibration");
      navigator.vibrate(0); // stop vibration
    }
  } 
```

Na een tijd uitzoeken waarom dit niet werkte, kwam ik erachter dat ik mijn mobiel op stil had staan en daardoor de trillingen geblokt werden. Om deze functionaliteit te testen is het dan ook van belang dat je je mobiel niet op stil hebt staan.