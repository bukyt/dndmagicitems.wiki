sp_lisaarmor - loob uue turvise või muudab eksisteerivat, anda tuleb <br />
   a_hind - numeric, palju maksab kullas<br />
   a_kaal - integer, turvise kaal<br />
   a_ac - integer, turvise AC (stat mis näitab kui raske on inimesele pihta saada) <br />
   a_kaaluklass - varchar, Light, Medium, Heavy<br />
   a_stealth - boolean, true kui turvis ei mõjuta negatiivselt peitmis veeretusi<br />
   a_nimi - varchar, eseme nimi<br />
<br />
sp_lisaefekt - loob uue efekti või muudab eksisteerivat, anda tuleb <br />
   e_hind - numeric lisandub baas eseme hinnale<br />
   e_nimi - varchar efekti nimi<br />
   e_tüüp - varchar efekti täpsustus<br />
   e_täring - varchar efekti tugevus<br />
   e_seletus - varchar efekti detailne kirjeldus<br />
<br />
sp_lisakasutatav - loob uue kasutatava eseme või muudab eksisteerivat, ehk esemed millel on kindel arv kasutusi<br />
   k_hind - numeric<br />
   k_kasutusi - integer näitab palju saab kasutada<br />
   k_võimendus - integer näitab kui mitu korda efekti korrutab<br />
   k_ala - integer mis ala peale efekt mõjub, ring raadiusega x jalgades, kuna mäng on jalgades kirjutatud<br />
   k_nimi - eseme nimi<br />
<br />
sp_lisamuudesemed - loob uue eseme mis ei sobi teistesse kategooriatesse<br />
   m_hind - numeric, eseme hind<br />
   m_tüüp - varchar, üldine sõna mis teeb<br />
   m_omadused - varchar, eseme seletus<br />
   m_nimi - eseme nimi<br />
<br />
sp_lisarelv - loob uue relva<br />
   r_dmgtype - varchar, relva kahju tüüp<br />
   r_hind - numeric, relva hind<br />
   r_omadused - varchar, erii omadused relval, olemas https://roll20.net/compendium/dnd5e/Weapons#content<br />
   r_skill - varchar, relva kasutamiseks vajalik skill, DEX,STR või DEX/STR üldiselt, võib muu ka olla WIS,INT, CHA ja CON.<br />
   r_kategooria - varchar, Simple/Martial vajalik mängu kontekstis<br />
   r_ulatus - varchar, lähi ja kaug range, kui on melee on kirjas, laskvatel relvadel formaadis x/y<br />
   r_dmg - varchar relva damage, xdy<br />
   r_nimi - varchar relva nimi<br />
   r_kaal - int<br />
<br />
sp_loomaagilineese - loob uue maagilise eseme andes ette eksisteeriva eseme ja efekti nimed<br />
   ese_nimi - varchar eseme nimi<br />
   effekt_nimi - varchar efekti nimi<br />

sp_loomaagilineese - loob uue maagilise eseme andes ette eksisteeriva eseme ja efekti nimed<br />
   ese_nimi - varchar eseme nimi<br />
   effekt_nimi - varchar efekti nimi<br />

sp_looMaagilineEseKontrolliga- loob uue maagilise eseme andes ette eksisteeriva eseme ja efektiga ainult juhul kui eseme nimi ja efekti nimi leiduvad tabelites. Kui vähemalt yhte sisenditest vastavates tabelites ei leidu, siis antakse teade et sisendid ei kattu ja midagi ei juhtu.<br />
   ese_nimi - varchar eseme nimi<br />
   effekt_nimi - varchar efekti nimi<br />

sp_genereeriEseRandom- loob maagilise eseme, valides suvalise baaseseme ja suvalise efekti vastavast tabelist. Sisend puudub.