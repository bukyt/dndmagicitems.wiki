# Lihtsamad

SELECT * FROM relvad WHERE dmg_type='bludgeoning';

SELECT nimi FROM genereeritud_esemed WHERE baas_efekt='Tulelöök';

# Raskemad
SELECT esemed.nimi AS "Baasrelv(hind alla 9g)" FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi WHERE hind < 9 ORDER BY esemed.nimi ASC;

SELECT AC, turvised.nimi 
FROM turvised JOIN esemed ON turvised.nimi=esemed.nimi JOIN genereeritud_esemed ON esemed.nimi=baas_ese WHERE genereeritud_esemed.baas_ese LIKE '%Mail%';

SELECT dmg_type, kategooria, relvad.nimi
FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi 
			JOIN genereeritud_esemed ON esemed.nimi=baas_ese 
			JOIN efektid ON genereeritud_esemed.baas_efekt=efektid.nimi 
WHERE tüüp='Fire';
