sp_lisaarmor - loob uue turvise või muudab eksisteerivat, anda tuleb <br />
   a_hind - numeric, palju maksab kullas<br />
   a_kaal - integer, turvise kaal<br />
   a_ac - integer, turvise AC (stat mis näitab kui raske on inimesele pihta saada) 
   a_kaaluklass - varchar, Light, Medium, Heavy
   a_stealth - boolean, true kui turvis ei mõjuta negatiivselt peitmis veeretusi
   a_nimi - varchar, eseme nimi

sp_lisaefekt - loob uue efekti või muudab eksisteerivat, anda tuleb 
   e_hind - numeric lisandub baas eseme hinnale
   e_nimi - varchar efekti nimi
   e_tüüp - varchar efekti täpsustus
   e_täring - varchar efekti tugevus
   e_seletus - varchar efekti detailne kirjeldus

sp_lisakasutatav - loob uue kasutatava eseme või muudab eksisteerivat, ehk esemed millel on kindel arv kasutusi
   k_hind - numeric
   k_kasutusi - integer näitab palju saab kasutada
   k_võimendus - integer näitab kui mitu korda efekti korrutab
   k_ala - integer mis ala peale efekt mõjub, ring raadiusega x jalgades, kuna mäng on jalgades kirjutatud
   k_nimi - eseme nimi

sp_lisamuudesemed - loob uue eseme mis ei sobi teistesse kategooriatesse
   m_hind - numeric, eseme hind
   m_tüüp - varchar, üldine sõna mis teeb
   m_omadused - varchar, eseme seletus
   m_nimi - eseme nimi

sp_lisarelv - loob uue relva
   r_dmgtype - varchar, relva kahju tüüp
   r_hind - numeric, relva hind
   r_omadused - varchar, erii omadused relval, olemas https://roll20.net/compendium/dnd5e/Weapons#content
   r_skill - varchar, relva kasutamiseks vajalik skill, DEX,STR või DEX/STR üldiselt, võib muu ka olla WIS,INT, CHA ja CON.
   r_kategooria - varchar, Simple/Martial vajalik mängu kontekstis
   r_ulatus - varchar, lähi ja kaug range, kui on melee on kirjas, laskvatel relvadel formaadis x/y
   r_dmg - varchar relva damage, xdy
   r_nimi - varchar relva nimi
   r_kaal - int

sp_loomaagilineese - loob uue maagilise eseme andes ette eksisteeriva eseme ja efekti nimed
   ese_nimi - varchar eseme nimi
   effekt_nimi - varchar efekti nimi