# Adresse der Edge Function ändern

## Änderung
In `src/routes/karriere.bewerbung.tsx` ausschließlich die Basisadresse von `API_URL` austauschen. Die vollständige Zieladresse lautet danach:

`https://gyybulqjpzkpgqzlntrj.supabase.co/functions/v1/submit-application`

Der bestehende Pfad `/functions/v1/submit-application` bleibt erhalten. Branding-ID, Zugangsschlüssel, Formularfelder, Meta-Pixel und sämtliche übrigen Abläufe bleiben unverändert.

## Prüfung
- Prüfen, dass ausschließlich die Zieladresse geändert wurde.
- Die automatische Codeprüfung auf Fehler prüfen.
- Keine echte Bewerbung zum Testen versenden.
