[[https://github.com/stechy1/drd/blob/master/screenshots/item_shop_1.png|alt=Obchod s předměty]]

Předměty lze v aplikaci získat různými způsoby. Nejobvyklejším způsobem bude koupě předmětu v obchodě.

Největší část okna zabírají tabulky s různými druhy předmětů. Aktuálně jsou k dispozici zbraně (na blízko i na dálku), zbroj, dále standartní předměty, které se vždy hodí mít po ruce. Nakonec jsou k dispozici speciální předměty, které slouží jako batoh - lze do nich ukládat další předměty.

Tabulky obsahují nejdůležitější informace o předmětu. Společné informace jsou:
 - obrázek - grafická vizualizace jak si autor předmět představuje
 - název
 - autor - ten, kdo vytvořil obrázek; je důležité zejména, pokud se budou stahovat další obrázky z online databáze
 - váha - je důležitá do započítání naložení postavy
 - cena - kolik předmět stojí

Když si chce hrdina koupit předmět, tak do sloupečku počet vloží množství, které chce koupit a klikne na tlačítko **přidat**. Tím se vloží předmět do _nákupního košíku_. Pro pozdější změnu množství stačí pouze změnit číslo.

V levé spodní části obrazovky se zobrazuje celková suma za nákup. Pokud je text označen **zeleně**, tak to znamená, že postava má dostatek peněz k uskutečnění obchodu, jinak je text označen **červeně**.

Když je postava spokojena s nákupním košíkem, tak lze pokračovat v nákupu pomocí tlačítka umístěného vpravo dole s nápisem _Pokračovat v nákupu_. Tím se zobrazí výsledný nákupní košík s rekapitulací předmětů, které chce postava koupit. Pro uskutečnění nákupu je tu tlačítko _Dokončit_, případně _Zpět_, pokud si postava nákup rozmyslí.

[[https://github.com/stechy1/drd/blob/master/screenshots/item_shop_2.png|alt=Rekapitulace nákupního košíku]]

Obchod slouží také jako správce předmětů. V pravé části okna jsou tlačítka umožňující správu předmětů, konkrétně:
 - přidat předmět
 - odebrat předmět z lokální databáze
 - editovat předmět v lokální databázi
 - nahrát předmět do online databáze
 - stáhnout předmět z online databáze
 - odebrat předmět z online databáze
 - zvýraznit předměty, které mají rozdílné hodnoty oproti online databázi
 - synchronizovat předměty - stáhne veškeré předměty, které uživatel nahrál z online databáze do lokální; stáhne pouze ty, které ještě uloženy nejsou
 - přepínač mezi offline a online databází předmětů

Pro aktivování tlačítek je třeba nejdříve přejít do *editačního módu* pomocí přepínače v dolní části obrazovky.
Tím se zpřístupní editace předmětů v _lokální databázi_

Po kliknutí na _přidat předmět_ nebo _editovat předmět_ se zobrazí dialogové okno s editačními poli specifickými pro konkrétní předmět. Obvykle je polí více, než je sloupečků v tabulce.

Pro editaci předmětů v online databázi je třeba, aby se uživatel nejdříve [[přihlásil|Přihlášení-uživatele]].

Předměty, které obsahují rozdílné hodnoty oproti online databázi se po stisknutí příslušného tlačítka zvýrazní. Dále se změní funkce tlačítek **download/upload**. 
 - download - stáhne změny z databze a uloží je. 
 - upload - nahraje změny do online databáze.