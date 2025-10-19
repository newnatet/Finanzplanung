import React, { useState, useMemo } from 'react';
import { TrendingUp, PiggyBank, Wallet, AlertCircle } from 'lucide-react';

export default function FinanzplanungsRechner() {
  const [startkapital, setStartkapital] = useState(80000);
  const [monatlicheRate, setMonatlicheRate] = useState(900);
  const [jahresrendite, setJahresrendite] = useState(7);
  const [inflation, setInflation] = useState(2);
  const [ansparlaufzeit, setAnsparlaufzeit] = useState(25);
  const [entnahmequote, setEntnahmequote] = useState(4);
  const [grundfreibetrag, setGrundfreibetrag] = useState(1000);
  const [abgeltungssteuer, setAbgeltungssteuer] = useState(20);
  const [kvpvBeitrag, setKvpvBeitrag] = useState(25);

  const berechnungen = useMemo(() => {
    // 1. ANSPARPHASE - Vierteljährliche Verzinsung
    const quartalszins = jahresrendite / 4 / 100;
    const anzahlQuartale = ansparlaufzeit * 4;
    
    let kapital = startkapital;
    const jahresdetails = [];
    
    for (let jahr = 1; jahr <= ansparlaufzeit; jahr++) {
      const jahresstart = kapital;
      
      for (let quartal = 1; quartal <= 4; quartal++) {
        // 3 monatliche Einzahlungen pro Quartal
        for (let monat = 1; monat <= 3; monat++) {
          kapital += monatlicheRate;
        }
        // Verzinsung am Quartalsende
        kapital = kapital * (1 + quartalszins);
      }
      
      jahresdetails.push({
        jahr,
        jahresstart,
        jahresende: kapital,
        zuwachs: kapital - jahresstart,
        einzahlungen: monatlicheRate * 12
      });
    }
    
    const nominalesEndkapital = kapital;
    const inflationsbereinigt = nominalesEndkapital / Math.pow(1 + inflation / 100, ansparlaufzeit);
    const gesamteinzahlungen = startkapital + (monatlicheRate * 12 * ansparlaufzeit);
    const gesamtzinsen = nominalesEndkapital - gesamteinzahlungen;
    
    // 2. ENTNAHMEPHASE
    const jahresentnahme = nominalesEndkapital * (entnahmequote / 100);
    const monatsentnahme = jahresentnahme / 12;
    
    // Steuerberechnung
    const freibetragMonatlich = grundfreibetrag / 12;
    const jahresentnahmeNachFreibetrag = Math.max(0, jahresentnahme - grundfreibetrag);
    const steuerpflichtigMonat = Math.max(0, monatsentnahme - freibetragMonatlich);
    
    const abgeltungssteuerJahr = jahresentnahmeNachFreibetrag * (abgeltungssteuer / 100);
    const abgeltungssteuerMonat = abgeltungssteuerJahr / 12;
    
    // KV/PV auf Brutto-Entnahme
    const kvpvJahr = jahresentnahme * (kvpvBeitrag / 100);
    const kvpvMonat = kvpvJahr / 12;
    
    // Netto-Entnahmen
    const nettoJahr = jahresentnahme - abgeltungssteuerJahr - kvpvJahr;
    const nettoMonat = nettoJahr / 12;
    
    // Inflationsbereinigte Netto-Entnahmen (in heutigen Euro)
    const nettoMonatInflationsbereinigt = nettoMonat / Math.pow(1 + inflation / 100, ansparlaufzeit);
    
    // Plausibilitätsprüfung: Wie lange reicht das Kapital bei 4% Entnahme?
    const entnahmedauer = nominalesEndkapital > 0 ? 100 / entnahmequote : 0;
    
    return {
      ansparphase: {
        nominalesEndkapital,
        inflationsbereinigt,
        gesamteinzahlungen,
        gesamtzinsen,
        jahresdetails,
        effektiverZins: ((nominalesEndkapital / gesamteinzahlungen) ** (1 / ansparlaufzeit) - 1) * 100
      },
      entnahmephase: {
        jahresentnahme,
        monatsentnahme,
        grundfreibetrag,
        freibetragMonatlich,
        steuerpflichtigJahr: jahresentnahmeNachFreibetrag,
        steuerpflichtigMonat,
        abgeltungssteuerJahr,
        abgeltungssteuerMonat,
        kvpvJahr,
        kvpvMonat,
        nettoJahr,
        nettoMonat,
        nettoMonatInflationsbereinigt,
        entnahmedauer
      }
    };
  }, [startkapital, monatlicheRate, jahresrendite, inflation, ansparlaufzeit, entnahmequote, grundfreibetrag, abgeltungssteuer, kvpvBeitrag]);

  const formatEuro = (betrag) => {
    return new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(betrag);
  };

  const formatEuroGenau = (betrag) => {
    return new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR', minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(betrag);
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
      <div className="max-w-7xl mx-auto">
        <div className="bg-white rounded-2xl shadow-2xl p-8 mb-8">
          <h1 className="text-4xl font-bold text-gray-800 mb-2 flex items-center gap-3">
            <TrendingUp className="text-blue-600" size={40} />
            Finanzplanungs-Rechner
          </h1>
          <p className="text-gray-600 mb-6">Detaillierte Analyse Ihrer Vermögensentwicklung mit vierteljährlicher Verzinsung</p>
          
          {/* Parameter-Eingabe */}
          <div className="grid md:grid-cols-3 gap-6 mb-8">
            <div className="bg-blue-50 p-4 rounded-lg">
              <h3 className="font-semibold text-blue-900 mb-4 flex items-center gap-2">
                <PiggyBank size={20} />
                Ansparphase
              </h3>
              <div className="space-y-3">
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Startkapital (€)</label>
                  <input type="number" value={startkapital} onChange={(e) => setStartkapital(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Monatliche Rate (€)</label>
                  <input type="number" value={monatlicheRate} onChange={(e) => setMonatlicheRate(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Jahresrendite (%)</label>
                  <input type="number" step="0.1" value={jahresrendite} onChange={(e) => setJahresrendite(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Laufzeit (Jahre)</label>
                  <input type="number" value={ansparlaufzeit} onChange={(e) => setAnsparlaufzeit(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
              </div>
            </div>

            <div className="bg-green-50 p-4 rounded-lg">
              <h3 className="font-semibold text-green-900 mb-4 flex items-center gap-2">
                <Wallet size={20} />
                Entnahmephase
              </h3>
              <div className="space-y-3">
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Entnahmequote (%)</label>
                  <input type="number" step="0.1" value={entnahmequote} onChange={(e) => setEntnahmequote(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Grundfreibetrag (€/Jahr)</label>
                  <input type="number" value={grundfreibetrag} onChange={(e) => setGrundfreibetrag(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Abgeltungssteuer (%)</label>
                  <input type="number" step="0.1" value={abgeltungssteuer} onChange={(e) => setAbgeltungssteuer(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
                <div>
                  <label className="text-sm text-gray-700 block mb-1">KV/PV-Beitrag (%)</label>
                  <input type="number" step="0.1" value={kvpvBeitrag} onChange={(e) => setKvpvBeitrag(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
              </div>
            </div>

            <div className="bg-amber-50 p-4 rounded-lg">
              <h3 className="font-semibold text-amber-900 mb-4">Weitere Parameter</h3>
              <div className="space-y-3">
                <div>
                  <label className="text-sm text-gray-700 block mb-1">Inflation (%/Jahr)</label>
                  <input type="number" step="0.1" value={inflation} onChange={(e) => setInflation(Number(e.target.value))}
                    className="w-full px-3 py-2 border rounded-lg" />
                </div>
              </div>
            </div>
          </div>

          {/* Hinweis */}
          <div className="bg-amber-50 border-l-4 border-amber-500 p-4 mb-8">
            <div className="flex items-start gap-3">
              <AlertCircle className="text-amber-600 flex-shrink-0 mt-1" size={20} />
              <div className="text-sm text-amber-800">
                <strong>Wichtiger Hinweis:</strong> Diese Berechnungen sind Simulationen und keine exakten Prognosen. 
                Tatsächliche Renditen können variieren, Steuersätze können sich ändern. 
                Die Berechnung verwendet vierteljährliche Verzinsung und gleichmäßige monatliche Entnahmen.
              </div>
            </div>
          </div>

          {/* Ergebnisse Ansparphase */}
          <div className="mb-8">
            <h2 className="text-2xl font-bold text-gray-800 mb-4">📊 Ansparphase - Ergebnisse nach {ansparlaufzeit} Jahren</h2>
            
            <div className="grid md:grid-cols-4 gap-4 mb-6">
              <div className="bg-gradient-to-br from-blue-500 to-blue-600 text-white p-4 rounded-lg">
                <div className="text-sm opacity-90 mb-1">Nominales Endkapital</div>
                <div className="text-2xl font-bold">{formatEuro(berechnungen.ansparphase.nominalesEndkapital)}</div>
              </div>
              <div className="bg-gradient-to-br from-green-500 to-green-600 text-white p-4 rounded-lg">
                <div className="text-sm opacity-90 mb-1">Inflationsbereinigt</div>
                <div className="text-2xl font-bold">{formatEuro(berechnungen.ansparphase.inflationsbereinigt)}</div>
                <div className="text-xs opacity-75">in heutigen Euro</div>
              </div>
              <div className="bg-gradient-to-br from-purple-500 to-purple-600 text-white p-4 rounded-lg">
                <div className="text-sm opacity-90 mb-1">Gesamteinzahlungen</div>
                <div className="text-2xl font-bold">{formatEuro(berechnungen.ansparphase.gesamteinzahlungen)}</div>
              </div>
              <div className="bg-gradient-to-br from-orange-500 to-orange-600 text-white p-4 rounded-lg">
                <div className="text-sm opacity-90 mb-1">Gesamtzinsen</div>
                <div className="text-2xl font-bold">{formatEuro(berechnungen.ansparphase.gesamtzinsen)}</div>
                <div className="text-xs opacity-75">+{berechnungen.ansparphase.effektiverZins.toFixed(2)}% effektiv p.a.</div>
              </div>
            </div>

            <div className="bg-gray-50 p-4 rounded-lg mb-4">
              <h3 className="font-semibold text-gray-800 mb-3">Berechnungsdetails:</h3>
              <ul className="text-sm text-gray-700 space-y-1">
                <li>• Quartalszinssatz: {(jahresrendite / 4).toFixed(4)}% (= {jahresrendite}% / 4)</li>
                <li>• Anzahl Quartale: {ansparlaufzeit * 4}</li>
                <li>• Monatliche Einzahlung: {formatEuro(monatlicheRate)}</li>
                <li>• Verzinsung: Am Ende jeden Quartals nach 3 monatlichen Einzahlungen</li>
                <li>• Inflationsbereinigung: Division durch {Math.pow(1 + inflation / 100, ansparlaufzeit).toFixed(4)} (= (1 + {inflation}%)^{ansparlaufzeit})</li>
              </ul>
            </div>

            {/* Jahresübersicht Ansparphase - erste 5 und letzte 5 Jahre */}
            <div className="overflow-x-auto">
              <h3 className="font-semibold text-gray-800 mb-3">Jahresweise Entwicklung (Auswahl):</h3>
              <table className="w-full text-sm">
                <thead className="bg-gray-100">
                  <tr>
                    <th className="px-4 py-2 text-left">Jahr</th>
                    <th className="px-4 py-2 text-right">Kapital Jahresstart</th>
                    <th className="px-4 py-2 text-right">Einzahlungen</th>
                    <th className="px-4 py-2 text-right">Zuwachs</th>
                    <th className="px-4 py-2 text-right">Kapital Jahresende</th>
                  </tr>
                </thead>
                <tbody>
                  {berechnungen.ansparphase.jahresdetails.filter((_, idx) => idx < 5 || idx >= ansparlaufzeit - 5).map((detail) => (
                    <tr key={detail.jahr} className="border-b hover:bg-gray-50">
                      <td className="px-4 py-2">{detail.jahr}</td>
                      <td className="px-4 py-2 text-right">{formatEuro(detail.jahresstart)}</td>
                      <td className="px-4 py-2 text-right">{formatEuro(detail.einzahlungen)}</td>
                      <td className="px-4 py-2 text-right text-green-600">{formatEuro(detail.zuwachs)}</td>
                      <td className="px-4 py-2 text-right font-semibold">{formatEuro(detail.jahresende)}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
              {ansparlaufzeit > 10 && (
                <p className="text-xs text-gray-500 mt-2 italic">Angezeigt: Erste 5 und letzte 5 Jahre</p>
              )}
            </div>
          </div>

          {/* Ergebnisse Entnahmephase */}
          <div>
            <h2 className="text-2xl font-bold text-gray-800 mb-4">💰 Entnahmephase - Detaillierte Berechnung</h2>
            
            <div className="bg-gradient-to-br from-indigo-500 to-purple-600 text-white p-6 rounded-lg mb-6">
              <h3 className="text-xl font-bold mb-4">Ihre monatliche Netto-Entnahme:</h3>
              <div className="text-4xl font-bold mb-2">{formatEuroGenau(berechnungen.entnahmephase.nettoMonat)}</div>
              <div className="text-lg opacity-90">
                Entspricht {formatEuroGenau(berechnungen.entnahmephase.nettoMonatInflationsbereinigt)} in heutigen Euro
              </div>
            </div>

            {/* Detailtabelle Entnahmephase */}
            <div className="overflow-x-auto">
              <table className="w-full text-sm">
                <thead className="bg-gray-100">
                  <tr>
                    <th className="px-4 py-3 text-left">Position</th>
                    <th className="px-4 py-3 text-right">Monatlich</th>
                    <th className="px-4 py-3 text-right">Jährlich</th>
                  </tr>
                </thead>
                <tbody>
                  <tr className="border-b bg-blue-50">
                    <td className="px-4 py-3 font-semibold">Brutto-Entnahme ({entnahmequote}%)</td>
                    <td className="px-4 py-3 text-right font-semibold">{formatEuroGenau(berechnungen.entnahmephase.monatsentnahme)}</td>
                    <td className="px-4 py-3 text-right font-semibold">{formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)}</td>
                  </tr>
                  <tr className="border-b">
                    <td className="px-4 py-3 pl-8">davon: Grundfreibetrag</td>
                    <td className="px-4 py-3 text-right text-green-600">- {formatEuroGenau(berechnungen.entnahmephase.freibetragMonatlich)}</td>
                    <td className="px-4 py-3 text-right text-green-600">- {formatEuroGenau(berechnungen.entnahmephase.grundfreibetrag)}</td>
                  </tr>
                  <tr className="border-b bg-yellow-50">
                    <td className="px-4 py-3 font-semibold">Steuerpflichtiger Betrag</td>
                    <td className="px-4 py-3 text-right font-semibold">{formatEuroGenau(berechnungen.entnahmephase.steuerpflichtigMonat)}</td>
                    <td className="px-4 py-3 text-right font-semibold">{formatEuroGenau(berechnungen.entnahmephase.steuerpflichtigJahr)}</td>
                  </tr>
                  <tr className="border-b">
                    <td className="px-4 py-3 pl-8">Abgeltungssteuer ({abgeltungssteuer}%)</td>
                    <td className="px-4 py-3 text-right text-red-600">- {formatEuroGenau(berechnungen.entnahmephase.abgeltungssteuerMonat)}</td>
                    <td className="px-4 py-3 text-right text-red-600">- {formatEuroGenau(berechnungen.entnahmephase.abgeltungssteuerJahr)}</td>
                  </tr>
                  <tr className="border-b">
                    <td className="px-4 py-3 pl-8">KV/PV-Beiträge ({kvpvBeitrag}% auf Brutto)</td>
                    <td className="px-4 py-3 text-right text-red-600">- {formatEuroGenau(berechnungen.entnahmephase.kvpvMonat)}</td>
                    <td className="px-4 py-3 text-right text-red-600">- {formatEuroGenau(berechnungen.entnahmephase.kvpvJahr)}</td>
                  </tr>
                  <tr className="border-b bg-green-50">
                    <td className="px-4 py-3 font-bold">Netto nach allen Abzügen</td>
                    <td className="px-4 py-3 text-right font-bold text-green-700">{formatEuroGenau(berechnungen.entnahmephase.nettoMonat)}</td>
                    <td className="px-4 py-3 text-right font-bold text-green-700">{formatEuroGenau(berechnungen.entnahmephase.nettoJahr)}</td>
                  </tr>
                  <tr className="bg-indigo-50">
                    <td className="px-4 py-3 font-bold">Inflationsbereinigt (heutige €)</td>
                    <td className="px-4 py-3 text-right font-bold text-indigo-700">{formatEuroGenau(berechnungen.entnahmephase.nettoMonatInflationsbereinigt)}</td>
                    <td className="px-4 py-3 text-right font-bold text-indigo-700">{formatEuroGenau(berechnungen.entnahmephase.nettoMonatInflationsbereinigt * 12)}</td>
                  </tr>
                </tbody>
              </table>
            </div>

            <div className="bg-gray-50 p-4 rounded-lg mt-4">
              <h3 className="font-semibold text-gray-800 mb-3">Berechnungsschritte Entnahmephase:</h3>
              <ol className="text-sm text-gray-700 space-y-1 list-decimal list-inside">
                <li>Brutto-Jahresentnahme: {formatEuro(berechnungen.ansparphase.nominalesEndkapital)} × {entnahmequote}% = {formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)}</li>
                <li>Monatsentnahme: {formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)} ÷ 12 = {formatEuroGenau(berechnungen.entnahmephase.monatsentnahme)}</li>
                <li>Grundfreibetrag abziehen: {formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)} - {formatEuroGenau(berechnungen.entnahmephase.grundfreibetrag)} = {formatEuroGenau(berechnungen.entnahmephase.steuerpflichtigJahr)}</li>
                <li>Abgeltungssteuer ({abgeltungssteuer}%): {formatEuroGenau(berechnungen.entnahmephase.steuerpflichtigJahr)} × {abgeltungssteuer}% = {formatEuroGenau(berechnungen.entnahmephase.abgeltungssteuerJahr)}</li>
                <li>KV/PV ({kvpvBeitrag}% auf Brutto): {formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)} × {kvpvBeitrag}% = {formatEuroGenau(berechnungen.entnahmephase.kvpvJahr)}</li>
                <li>Netto: {formatEuroGenau(berechnungen.entnahmephase.jahresentnahme)} - {formatEuroGenau(berechnungen.entnahmephase.abgeltungssteuerJahr)} - {formatEuroGenau(berechnungen.entnahmephase.kvpvJahr)} = {formatEuroGenau(berechnungen.entnahmephase.nettoJahr)}</li>
                <li>Inflationsbereinigt: {formatEuroGenau(berechnungen.entnahmephase.nettoMonat)} ÷ {Math.pow(1 + inflation / 100, ansparlaufzeit).toFixed(4)} = {formatEuroGenau(berechnungen.entnahmephase.nettoMonatInflationsbereinigt)}</li>
              </ol>
            </div>

            {/* Plausibilitätsprüfung */}
            <div className="bg-blue-50 p-4 rounded-lg mt-4">
              <h3 className="font-semibold text-blue-900 mb-2">📋 Plausibilitätsprüfung:</h3>
              <ul className="text-sm text-blue-800 space-y-1">
                <li>✓ Gesamtabzüge: {((berechnungen.entnahmephase.abgeltungssteuerJahr + berechnungen.entnahmephase.kvpvJahr) / berechnungen.entnahmephase.jahresentnahme * 100).toFixed(2)}% vom Brutto</li>
                <li>✓ Bei {entnahmequote}% Entnahme ohne Rendite würde das Kapital theoretisch {berechnungen.entnahmephase.entnahmedauer.toFixed(0)} Jahre reichen</li>
                <li>✓ Kaufkraftverlust durch Inflation: {((1 - berechnungen.entnahmephase.nettoMonatInflationsbereinigt / berechnungen.entnahmephase.nettoMonat) * 100).toFixed(1)}%</li>
                <li>✓ Effektive Entnahmequote (netto): {(berechnungen.entnahmephase.nettoJahr / berechnungen.ansparphase.nominalesEndkapital * 100).toFixed(2)}%</li>
              </ul>
            </div>
          </div>

          {/* Zusammenfassung */}
          <div className="mt-8 p-6 bg-gradient-to-r from-gray-50 to-gray-100 rounded-lg border-l-4 border-gray-400">
            <h3 className="text-xl font-bold text-gray-800 mb-4">📝 Zusammenfassung</h3>
            <div className="space-y-2 text-gray-700">
              <p><strong>Ansparphase:</strong> Nach {ansparlaufzeit} Jahren haben Sie aus {formatEuro(berechnungen.ansparphase.gesamteinzahlungen)} Einzahlungen ein Vermögen von {formatEuro(berechnungen.ansparphase.nominalesEndkapital)} aufgebaut (Zinsen: {formatEuro(berechnungen.ansparphase.gesamtzinsen)}).</p>
              <p><strong>Kaufkraft:</strong> In heutigen Euro entspricht dies {formatEuro(berechnungen.ansparphase.inflationsbereinigt)}.</p>
              <p><strong>Entnahmephase:</strong> Bei {entnahmequote}% Entnahme können Sie monatlich {formatEuroGenau(berechnungen.entnahmephase.nettoMonat)} netto (nach Steuern und KV/PV) entnehmen, was {formatEuroGenau(berechnungen.entnahmephase.nettoMonatInflationsbereinigt)} in heutiger Kaufkraft entspricht.</p>
              <p><strong>Empfehlung:</strong> Passen Sie die Entnahmequote an, wenn Sie im Ruhestand zusätzliches Einkommen haben oder höhere Sicherheitsreserven wünschen.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
