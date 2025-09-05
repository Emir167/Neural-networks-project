# Predikcija cena električne energije korišćenjem LSTM i BiLSTM

Autor: Emir Saračević 2021/0056

# Uvod

Predikcija cena električne energije je izazovna zbog sezonalnosti, nelinearnosti i uticaja spoljašnjih faktora (vreme, proizvodnja iz obnovljivih izvora, opterećenje sistema, regulativa). Cilj projekta je prognoza spot cene (SMPEP2) na polusatnom nivou primenom dubokih sekvencijalnih modela (LSTM/BLSTM) i poređenje sa jednostavnijim pristupima. Fokus je na praktično upotrebljivim prognozama i izazovima poput outlajera i nestacionarnosti.

# Skup podataka

Vremenska serija sa polusatnom granularnošću (duži period). Ciljna varijabla: SMPEP2. Korišćene ulazne promenljive (izbor):

Kalendarski atributi: DateTime, HolidayFlag, DayOfWeek, WeekOfYear, Day, Month, Year, PeriodOfDay

Sistem/ponuda-potražnja: SystemLoadEA/EP2, Forecast/ActualWindProduction, SMPEA

Vremenski uslovi: ORKTemperature, ORKWindspeed

Kontekst: CO2Intensity

# Postavka i metodologija

Priprema podataka: tipovi, interpolacija/forward-fill, uklanjanje nerelevantnih kolona; outlajeri tretirani ponderima (ne uklanjani).

Korelacije: uklanjanje visoko korelisnih kolona radi smanjenja multikolinearnosti.

Skaliranje: RobustScaler (otporan na outlajere).

Podela: hronološki train/validation/test (bez curenja informacija).

# Modeli: LSTM i BiLSTM (sekvencijalne mreže za duge zavisnosti).

Tjuniranje: broj jedinica, LOOKBACK dužina sekvence, lr, batch size, epohe, dropout; early stopping.

Evaluacija: MAE, RMSE, R², MAPE, SMAPE + hit-rate (±5, ±10 jedinica i ±5%, ±10%).

Vizualizacija: uporedni grafovi stvarno vs. predikcija (celi period i poslednjih 10 dana test-a).

# Rezultati (ključne brojke)

Validacioni skup: MAE 12.21, RMSE 17.96, R² 0.419, MAPE 60.04%, SMAPE 80.46%; hit-rate > 52% u okviru ±10 jedinica (≈27% za ±5).

Test skup: MAE 15.60, RMSE 28.81, R² 0.443, MAPE 76.25%, SMAPE 77.98%; hit-rate ≈ 48% (±10) i ≈ 25.7% (±5).

Model dobro prati dnevne/sezonske oscilacije i stabilne periode; veća odstupanja nastaju pri naglim pikovima cena (tipično povećava RMSE).

# Zaključak

LSTM/BiLSTM uspešno modeluju cene na polusatnom nivou i generalizuju na neviđenim podacima.

Najveći izazov ostaju iznenadni skokovi; većinu vremena modeli tačno prate trend i kratkoročne promene.

Dalji rad: naprednije tretiranje outlajera (detekcija/robustne funkcije gubitka), dodatne eksterne varijable (cene goriva, uvoz/izvoz), LightGBM/CatBoost hibridi, attention/transformer komponente.
