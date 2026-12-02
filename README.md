\# Permutációs keresztezések a Kárpát-medencében (TSP)



Genetikus algoritmus (GA) alapú megoldás és operátor-összehasonlítás a 16 Kárpát-medencei város közötti utazó ügynök problémára (TSP).



\## Feladat áttekintése

\- \*\*Probléma:\*\* 16 városos körút optimalizálása légvonalbeli (Haversine) távolságok alapján (Held–Karp optimum: `1731.4 km`).

\- \*\*Vizsgált operátorok:\*\* Order Crossover (`OX`), Partially Mapped Crossover (`PMX`) és Cycle Crossover (`CX`), azonos inverziós mutációval és versengő szelekcióval.

\- \*\*Kísérleti beállítások:\*\* 30 független futás rögzített seed-listával (`SEED = 42..71`), azonos kiértékelési költségvetéssel (`POP = 60`, `GENS = 300`).



\## Fájlok a repositoryban

\- `P\_H02\_TSP\_Karpat.ipynb` – A teljes implementációt, a kísérleteket és a vizualizációkat (boxplot, konvergenciagörbék, térkép) tartalmazó Google Colab notebook.

\- `jelentes.md` – Az elvárt–kapott ellenőrző táblázat és az eredmények rövid szöveges értékelése.



\## Futtatás

1\. Nyisd meg a `P\_H02\_TSP\_Karpat.ipynb` fájlt \[Google Colab](https://colab.research.google.com/)-ban (vagy lokális Jupyter környezetben).

2\. Futtasd a cellákat sorrendben (`Runtime -> Run all`).

3\. Szükséges Python csomagok: `numpy`, `pandas`, `matplotlib`.

