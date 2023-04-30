1NF kontroll:

relvad(dmg_type, hind, omadused, skill, kategooria, ulatus, dmg, nimi, kaal)
turvised(hind, kaal, ac, kaalu_klass, stealth, nimi)
muud_esemed(hind, tüüp, omadused, nimi)
kasutatava(hind, kasutusi, võimendus, ala, nimi)
esemed(nimi)
genereeritud_esemed(nimi, baas_efekt, baas_ese)
efektid(nimi, tüüp, hind, täring, seletus)

On, sest pole mitemväärtuselisi tunnuseid.

2NF: Kuna primaarvõti sisaldab ainult ühte tunnust igalpool, siis pole vaja kontrollida.
3NF: On, sest ühegi relatsiooni sekundaarne atribuut ei sõltu primaarvõtmest.