# PULS 3.1 – AI-genväg

PULS AI tar emot JSON som text: mode (camera, library, text, voice), engine (device, cloud, chatgpt), notes. Genvägen måste byggas på iPhone. Ingen API-nyckel.

1. Öppna befintliga PULS AI. Behåll mottagning av Genvägsinmatning.
2. Hämta ordlista från Genvägsinmatning (Get Dictionary from Input).
3. Hämta ordlistevärde för mode, engine, notes (tre åtgärder, alla från samma ordlista). Döp variablerna Läge, Motor, Anteckning.
4. Om Läge är camera: Ta foto. Annars om library: Välj bilder (en bild). Annars om voice: Diktera text. Annars: använd Anteckning. Ställ in variabel Måltidsunderlag i varje gren.
5. Text: använd instruktionen nedan, med Anteckning som variabel. Lägg till Måltidsunderlag i modellens inmatning; för bild måste modellen/åtgärden faktiskt stödja bildbilagor. Om enhetsmodellen inte tar bild, prova moln eller ChatGPT med uttryckligt val.
6. Om Motor är device: Använd modell – På enheten. Annars om cloud: Använd modell – Private Cloud Compute. Annars: Använd modell – ChatGPT. Använd samma instruktion och underlag i varje gren. Ställ in variabel Svar från modellresultatet.
7. Kopiera Svar till urklipp. Visa notis: Tillbaka till PULS och tryck Hämta AI-svar.
8. Återgå manuellt till den installerade webbappen. Tryck Hämta AI-svar eller klistra in manuellt och Granska näringsvärden. Använd värden, korrigera och Spara intag.

## Instruktion till modellen

Uppskatta måltidens näring från underlaget och användarens anteckning. Identifiera livsmedel och uppskatta tillagade portionsvikter. Var särskilt uppmärksam på osäkerhet kring olja, smör, sås och portionsstorlek. Om bilden inte går att tolka, be om komplettering i stället för att hitta på värden. Svara endast med giltig JSON, utan markdown. Alla näringsvärden gäller hela portionen, makron i gram. Avrunda rimligt. Struktur: {"name":"Måltid","kcal":650,"protein":35,"fat":25,"carbs":70,"kcal_min":500,"kcal_max":800,"ingredients":[{"name":"Ingrediens","grams":150,"kcal":200}],"uncertainty":"Beskriv osäkerheten"}.

Exempelvärdena ovan är endast schemaexempel. Använd inte dem som standardresultat.

## Begränsningar

Inga automatiska appbyten tillbaka implementerade. Urklipp kan kräva användarens godkännande. AI-genvägen och bildstöd måste verifieras på telefonen. Ingen logg sparas automatiskt av AI.
