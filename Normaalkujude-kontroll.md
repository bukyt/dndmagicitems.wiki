1NF kontroll:<br />

relvad(dmg_type, hind, omadused, skill, kategooria, ulatus, dmg, nimi, kaal)<br />
turvised(hind, kaal, ac, kaalu_klass, stealth, nimi)<br />
muud_esemed(hind, tüüp, omadused, nimi)<br />
kasutatava(hind, kasutusi, võimendus, ala, nimi)<br />
esemed(nimi)<br />
genereeritud_esemed(nimi, baas_efekt, baas_ese)<br />
efektid(nimi, tüüp, hind, täring, seletus)<br />

On, sest pole mitemväärtuselisi tunnuseid.<br />

2NF: Kuna primaarvõti sisaldab ainult ühte tunnust igalpool, siis pole vaja kontrollida.<br />
3NF: On, sest ühegi relatsiooni sekundaarne atribuut ei sõltu primaarvõtmest.<br />