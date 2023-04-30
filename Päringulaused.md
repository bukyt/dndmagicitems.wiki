# Lihtsamad

SELECT * FROM relvad WHERE dmg_type='bludgeoning';
![Lihtne1](https://user-images.githubusercontent.com/116277045/235372955-6aa93cd9-2211-41e4-af13-4f1a2fa8b46a.png)

SELECT nimi FROM genereeritud_esemed WHERE baas_efekt='Tulelöök';
![Lihtne2](https://user-images.githubusercontent.com/116277045/235372958-dd1f1e99-81f7-47ee-8c65-e97b87c21592.png)

# Raskemad
SELECT esemed.nimi AS "Baasrelv(hind alla 9g)" FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi WHERE hind < 9 ORDER BY esemed.nimi ASC;
![Raske1](https://user-images.githubusercontent.com/116277045/235372962-63e8502e-c5dd-4fd6-9fe1-a6167b7d38f0.png)

SELECT AC, turvised.nimi 
FROM turvised JOIN esemed ON turvised.nimi=esemed.nimi JOIN genereeritud_esemed ON esemed.nimi=baas_ese WHERE genereeritud_esemed.baas_ese LIKE '%Mail%';
![Raske2](https://user-images.githubusercontent.com/116277045/235372964-9a5b379d-255e-4866-b791-0dde60c9ace9.png)

SELECT dmg_type, kategooria, relvad.nimi
FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi 
			JOIN genereeritud_esemed ON esemed.nimi=baas_ese 
			JOIN efektid ON genereeritud_esemed.baas_efekt=efektid.nimi 
WHERE tüüp='Fire';
![Raske3](https://user-images.githubusercontent.com/116277045/235372973-baa049ca-6979-4672-830a-e6a1d3d33113.png)
