# Lihtsamad

SELECT * FROM relvad WHERE dmg_type='bludgeoning';

SELECT nimi FROM genereeritud_esemed WHERE baas_efekt='Tulelöök';

# Raskemad
--Otsib esemete tabelist relvi, mille maksumus on alla 9 kullatüki kasutades seost relvade tabeliga.
SELECT esemed.nimi AS "Baasrelv(hind alla 9g)" FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi WHERE hind < 9 ORDER BY esemed.nimi ASC;

--Otsib siiani genereeritud maagiliste asjade seast, milliseid armori tüüpe on juba kasutatud.
SELECT AC, turvised.nimi 
FROM turvised JOIN esemed ON turvised.nimi=esemed.nimi 
				JOIN genereeritud_esemed ON esemed.nimi=baas_ese 
WHERE genereeritud_esemed.baas_ese LIKE '%Mail%';

--Otsib relvi ka näitab nende atribuute, kus kasutatud efekt on 'Fire'
SELECT dmg_type, kategooria, relvad.nimi
FROM relvad JOIN esemed ON relvad.nimi=esemed.nimi 
			JOIN genereeritud_esemed ON esemed.nimi=baas_ese 
			JOIN efektid ON genereeritud_esemed.baas_efekt=efektid.nimi 
WHERE tüüp='Fire';
