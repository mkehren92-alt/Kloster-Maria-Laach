import React, { useEffect, useMemo, useState } from "react";
import { Lock, CheckCircle2, Coins, Trophy, RotateCcw, Volume2 } from "lucide-react";

export default function MariaLaachQuestMap() {
  const stations = [
    {
      id: 1,
      title: "Das Eingangstor",
      coins: 5,
      x: "48%",
      y: "40%",
      codeLetter: "O",
      text: "Hier beginnt deine Reise in das mittelalterliche Kloster. Benediktiner lebten nach der Regel: Ora et labora – bete und arbeite. Ein Kloster war im Mittelalter nicht nur ein religiöser Ort, sondern auch ein Schutzraum, Arbeitsort und Bildungszentrum.",
      task: "Welche Aussage passt zu Benediktinern?",
      answers: ["Sie waren Ritter", "Sie lebten nach festen Regeln", "Sie lebten allein im Wald"],
      solution: 1,
      feedback: "Richtig: Benediktiner lebten nach einer festen Ordensregel.",
      images: [
        "https://images.unsplash.com/photo-1565081651297-78781b26e5ed?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1543782248-03e2fe7d5730?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 2,
      title: "Die Basilika",
      coins: 10,
      x: "56%",
      y: "31%",
      codeLetter: "R",
      text: "Die Basilika war das geistliche Zentrum des Klosters. Hier beteten die Mönche mehrmals täglich. Der Tagesablauf wurde durch Gebetszeiten, Glocken und Gottesdienste gegliedert.",
      task: "Wozu diente die Glocke im Kloster besonders?",
      answers: ["Zum Angriff", "Zum Gebet rufen", "Zum Verkaufen von Waren"],
      solution: 1,
      feedback: "Richtig: Glocken riefen die Mönche zum Gebet und strukturierten den Tag.",
      images: [
        "https://images.unsplash.com/photo-1520637836862-4d197d17c50a?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1604014237800-1c9102c219da?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 3,
      title: "Der Kreuzgang",
      coins: 10,
      x: "67%",
      y: "35%",
      codeLetter: "A",
      text: "Der Kreuzgang verband wichtige Räume des Klosters miteinander. Er war ein Ort der Ruhe, des Nachdenkens und der geordneten Bewegung durch das Kloster.",
      task: "Warum war Stille im Kreuzgang wichtig?",
      answers: ["Zur Konzentration und Besinnung", "Weil Besucher verboten waren", "Damit niemand arbeiten musste"],
      solution: 0,
      feedback: "Richtig: Stille half bei Konzentration, Gebet und Besinnung.",
      images: [
        "https://images.unsplash.com/photo-1591017403286-fd8493524e1e?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1588392382834-a891154bca4d?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 4,
      title: "Die Bibliothek",
      coins: 15,
      x: "58%",
      y: "48%",
      codeLetter: "E",
      text: "Klöster bewahrten Bücher und Wissen. In Bibliotheken wurden religiöse, medizinische, historische und antike Texte gesammelt. Dadurch blieben viele Texte über Jahrhunderte erhalten.",
      task: "Warum waren Klosterbibliotheken wichtig?",
      answers: ["Zur Aufbewahrung von Wissen", "Nur als Schmuck", "Zum Lagern von Waffen"],
      solution: 0,
      feedback: "Richtig: Klosterbibliotheken bewahrten Wissen und machten Bildung möglich.",
      images: [
        "https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1481627834876-b7833e8f5570?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 5,
      title: "Das Skriptorium",
      coins: 15,
      x: "45%",
      y: "26%",
      codeLetter: "T",
      text: "Im Skriptorium schrieben Mönche Bücher von Hand ab. Das war mühsam und dauerte oft Monate. Kunstvolle Verzierungen in Handschriften nennt man Illuminationen.",
      task: "Wie heißen kunstvolle Verzierungen in mittelalterlichen Handschriften?",
      answers: ["Illuminationen", "Navigationen", "Deklamationen"],
      solution: 0,
      feedback: "Richtig: Solche Verzierungen nennt man Illuminationen.",
      images: [
        "https://images.unsplash.com/photo-1516979187457-637abb4f9353?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1455885666463-9b9e4fdfd1f1?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1512820790803-83ca734da794?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 6,
      title: "Die Werkstätten",
      coins: 10,
      x: "35%",
      y: "55%",
      codeLetter: "L",
      text: "Ein Kloster musste viele Dinge selbst herstellen. Es gab Werkstätten, Bäckereien, Vorratsräume und landwirtschaftliche Arbeit. Klöster waren deshalb auch Wirtschaftszentren.",
      task: "Welche Tätigkeit gehörte typischerweise zum Klosterleben?",
      answers: ["Felder bewirtschaften", "Turniere veranstalten", "Raubzüge planen"],
      solution: 0,
      feedback: "Richtig: Arbeit gehörte fest zum Klosterleben.",
      images: [
        "https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1529070538774-1843cb3265df?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 7,
      title: "Die Klostergärten",
      coins: 10,
      x: "52%",
      y: "66%",
      codeLetter: "A",
      text: "In Klostergärten wurden Gemüse, Obst und Heilkräuter angebaut. Mönche kannten viele Pflanzen und nutzten sie für Ernährung und Medizin.",
      task: "Warum waren Kräutergärten im Kloster wichtig?",
      answers: ["Für Medizin und Ernährung", "Für Ritterspiele", "Für Münzprägung"],
      solution: 0,
      feedback: "Richtig: Kräuter dienten Medizin, Pflege und Ernährung.",
      images: [
        "https://images.unsplash.com/photo-1466692476868-aef1dfb1e735?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1515150144380-bca9f1650ed9?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1523348837708-15d4a09cfac2?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 8,
      title: "Gästehaus und Pilger",
      coins: 5,
      x: "75%",
      y: "70%",
      codeLetter: "B",
      text: "Klöster nahmen Reisende, Arme und Pilger auf. Wer unterwegs war, fand dort oft Schutz, Nahrung und Unterkunft.",
      task: "Warum suchten Reisende im Mittelalter Klöster auf?",
      answers: ["Wegen Schutz und Versorgung", "Für Kampftraining", "Zum Kauf von Autos"],
      solution: 0,
      feedback: "Richtig: Klöster boten Schutz, Unterkunft und Versorgung.",
      images: [
        "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1534570122623-99e8378a9aa7?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1549294413-26f195200c16?auto=format&fit=crop&w=900&q=80"
      ]
    },
    {
      id: 9,
      title: "Der Mönchsfriedhof",
      coins: 10,
      x: "25%",
      y: "20%",
      codeLetter: "O",
      text: "Religion prägte das Leben im Mittelalter stark. Der Friedhof erinnerte die Mönche an Vergänglichkeit, Gemeinschaft und die Hoffnung auf ein Leben nach dem Tod.",
      task: "Warum war Religion im Mittelalter besonders wichtig?",
      answers: ["Sie bestimmte viele Lebensbereiche", "Sie war nur Privatsache", "Sie spielte kaum eine Rolle"],
      solution: 0,
      feedback: "Richtig: Religion bestimmte Alltag, Denken und Gesellschaft stark.",
      images: [
        "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1518709268805-4e9042af2176?auto=format&fit=crop&w=900&q=80",
        "https://images.unsplash.com/photo-1520637736862-4d197d17c50a?auto=format&fit=crop&w=900&q=80"
      ]
    }
  ];

  const [currentStation, setCurrentStation] = useState(1);
  const [selected, setSelected] = useState({});
  const [completed, setCompleted] = useState({});
  const [coins, setCoins] = useState(0);
  const [imageStep, setImageStep] = useState(0);
  const [showFinal, setShowFinal] = useState(false);

  useEffect(() => {
    const saved = localStorage.getItem("maria-laach-quest-progress");
    if (saved) {
      const data = JSON.parse(saved);
      setCurrentStation(data.currentStation || 1);
      setSelected(data.selected || {});
      setCompleted(data.completed || {});
      setCoins(data.coins || 0);
      setShowFinal(data.showFinal || false);
    }
  }, []);

  useEffect(() => {
    localStorage.setItem(
      "maria-laach-quest-progress",
      JSON.stringify({ currentStation, selected, completed, coins, showFinal })
    );
  }, [currentStation, selected, completed, coins, showFinal]);

  useEffect(() => {
    const timer = setInterval(() => setImageStep((s) => s + 1), 2200);
    return () => clearInterval(timer);
  }, []);

  const active = stations.find((s) => s.id === currentStation);
  const solvedCount = Object.keys(completed).length;
  const code = stations.filter((s) => completed[s.id]).map((s) => s.codeLetter).join("");
  const progressPercent = Math.round((solvedCount / stations.length) * 100);

  const finalUnlocked = solvedCount === stations.length;

  function selectAnswer(index) {
    if (completed[active.id]) return;
    setSelected((prev) => ({ ...prev, [active.id]: index }));
  }

  function finishQuest() {
    const answer = selected[active.id];
    if (answer !== active.solution) return;

    if (!completed[active.id]) {
      setCompleted((prev) => ({ ...prev, [active.id]: true }));
      setCoins((c) => c + active.coins);
    }

    if (active.id < stations.length) {
      setTimeout(() => setCurrentStation(active.id + 1), 500);
    } else {
      setShowFinal(true);
    }
  }

  function resetGame() {
    localStorage.removeItem("maria-laach-quest-progress");
    setCurrentStation(1);
    setSelected({});
    setCompleted({});
    setCoins(0);
    setShowFinal(false);
  }

  function speakText(text) {
    if (!window.speechSynthesis) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = "de-DE";
    utterance.rate = 0.92;
    window.speechSynthesis.speak(utterance);
  }

  const activeImage = active.images[imageStep % active.images.length];

  return (
    <div className="w-full min-h-screen bg-gradient-to-br from-slate-100 to-blue-100 p-4 font-sans text-slate-900">
      <div className="max-w-7xl mx-auto">
        <div className="bg-white/90 backdrop-blur rounded-3xl shadow-xl p-5 mb-5 border border-white">
          <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
            <div>
              <h1 className="text-3xl md:text-4xl font-bold">Digitale Lernlandkarte – Maria Laach</h1>
              <p className="text-slate-700 mt-1">Schließe Stationen nacheinander ab, sammle Goldmünzen und löse das Abschlusswort.</p>
            </div>
            <div className="flex gap-3 items-center">
              <div className="bg-yellow-100 rounded-2xl px-4 py-3 font-bold flex items-center gap-2 shadow-sm">
                <Coins size={22} /> {coins} Münzen
              </div>
              <button onClick={resetGame} className="bg-slate-800 hover:bg-slate-900 text-white rounded-2xl px-4 py-3 flex gap-2 items-center">
                <RotateCcw size={18} /> Neustart
              </button>
            </div>
          </div>
          <div className="mt-4 h-4 bg-slate-200 rounded-full overflow-hidden">
            <div className="h-full bg-yellow-400 transition-all" style={{ width: `${progressPercent}%` }} />
          </div>
          <p className="text-sm text-slate-600 mt-2">Fortschritt: {solvedCount} von {stations.length} Stationen abgeschlossen</p>
        </div>

        <div className="grid lg:grid-cols-[1.4fr_0.9fr] gap-5">
          <div className="relative rounded-3xl overflow-hidden shadow-2xl border border-slate-300 bg-white">
            <img src="/mnt/data/image.png" alt="Karte Maria Laach" className="w-full object-cover" />

            {stations.map((station) => {
              const locked = station.id > currentStation && !completed[station.id];
              const done = completed[station.id];
              const isActive = station.id === currentStation;

              return (
                <button
                  key={station.id}
                  disabled={locked}
                  onClick={() => !locked && setCurrentStation(station.id)}
                  className={`absolute w-11 h-11 rounded-full border-4 border-white shadow-xl font-bold transition-all flex items-center justify-center ${
                    done ? "bg-emerald-500 text-white" : isActive ? "bg-yellow-400 text-black animate-bounce" : locked ? "bg-slate-500 text-white opacity-80" : "bg-blue-500 text-white"
                  }`}
                  style={{ left: station.x, top: station.y }}
                  title={station.title}
                >
                  {locked ? <Lock size={18} /> : done ? <CheckCircle2 size={20} /> : station.id}
                </button>
              );
            })}
          </div>

          <div className="bg-white rounded-3xl shadow-2xl p-5 border border-slate-200">
            <div className="flex items-center justify-between gap-3 mb-3">
              <h2 className="text-2xl font-bold">Station {active.id}: {active.title}</h2>
              <span className="bg-yellow-100 rounded-full px-3 py-1 font-bold text-sm">🪙 {active.coins}</span>
            </div>

            <div className="relative overflow-hidden rounded-2xl mb-4 h-56 bg-slate-200">
              <img src={activeImage} alt={active.title} className="w-full h-full object-cover transition-all duration-700" />
              <div className="absolute bottom-3 left-3 bg-black/60 text-white text-xs rounded-full px-3 py-1">animierter Bildwechsel</div>
            </div>

            <div className="flex gap-2 mb-4">
              <button onClick={() => speakText(active.text)} className="bg-blue-600 hover:bg-blue-700 text-white rounded-xl px-3 py-2 flex items-center gap-2 text-sm">
                <Volume2 size={16} /> Vorlesen
              </button>
              {completed[active.id] && <span className="bg-emerald-100 text-emerald-800 rounded-xl px-3 py-2 text-sm font-semibold">abgeschlossen</span>}
            </div>

            <p className="leading-relaxed text-slate-700 mb-5">{active.text}</p>

            <div className="bg-slate-100 rounded-2xl p-4 mb-4">
              <h3 className="font-bold mb-2">Quest-Aufgabe</h3>
              <p className="mb-3">{active.task}</p>
              <div className="space-y-2">
                {active.answers.map((answer, index) => {
                  const chosen = selected[active.id] === index;
                  const right = index === active.solution;
                  const showResult = completed[active.id] || selected[active.id] !== undefined;
                  return (
                    <button
                      key={index}
                      onClick={() => selectAnswer(index)}
                      className={`w-full text-left px-4 py-3 rounded-xl border transition-all ${
                        chosen && right ? "bg-emerald-100 border-emerald-500" : chosen && !right ? "bg-red-100 border-red-500" : "bg-white hover:bg-yellow-50 border-slate-200"
                      }`}
                    >
                      {answer}
                    </button>
                  );
                })}
              </div>

              {selected[active.id] !== undefined && selected[active.id] !== active.solution && !completed[active.id] && (
                <p className="mt-3 text-red-700 font-semibold">Noch nicht richtig. Lies den Infotext erneut und versuche es noch einmal.</p>
              )}

              {(completed[active.id] || selected[active.id] === active.solution) && (
                <p className="mt-3 text-emerald-700 font-semibold">{active.feedback}</p>
              )}
            </div>

            <button
              onClick={finishQuest}
              disabled={selected[active.id] !== active.solution || completed[active.id]}
              className={`w-full rounded-2xl py-3 font-bold transition-all ${
                selected[active.id] === active.solution && !completed[active.id]
                  ? "bg-yellow-500 hover:bg-yellow-600 text-white"
                  : "bg-slate-300 text-slate-600 cursor-not-allowed"
              }`}
            >
              Quest abschließen und Münzen sammeln
            </button>

            <div className="mt-5 bg-blue-50 rounded-2xl p-4">
              <h3 className="font-bold mb-1">Geheimer Abschlusscode</h3>
              <p className="tracking-[0.35em] font-mono text-lg">{code || "_"}</p>
              <p className="text-sm text-slate-600 mt-1">Jede abgeschlossene Station gibt dir einen Buchstaben.</p>
            </div>
          </div>
        </div>

        <div className="mt-6 bg-white rounded-3xl shadow-xl p-6">
          <h2 className="text-2xl font-bold mb-4">🎥 Videos zur Vertiefung</h2>
          <div className="grid md:grid-cols-2 gap-5">
            <iframe className="w-full aspect-video rounded-2xl" src="https://www.youtube.com/embed/sfWP3bQ4aFw" title="Maria Laach" allowFullScreen />
            <iframe className="w-full aspect-video rounded-2xl" src="https://www.youtube.com/embed/uHPogH89uXE" title="Klosterleben" allowFullScreen />
          </div>
        </div>

        {finalUnlocked && (
          <div className="mt-6 bg-gradient-to-br from-yellow-200 to-amber-400 rounded-3xl shadow-2xl p-8 text-center border-4 border-yellow-500">
            <Trophy className="mx-auto mb-3" size={54} />
            <h2 className="text-3xl font-bold mb-2">Abschlussquest freigeschaltet!</h2>
            <p className="text-lg mb-4">Du hast alle Stationen abgeschlossen und {coins} Goldmünzen gesammelt.</p>
            <p className="text-2xl font-black tracking-[0.35em] mb-4">{code}</p>
            <p className="max-w-2xl mx-auto">Erkläre abschließend in 5–7 Sätzen: Warum waren Klöster im Mittelalter mehr als nur religiöse Orte?</p>
          </div>
        )}
      </div>
    </div>
  );
}
