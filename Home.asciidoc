# IssueTracker
S použitím ASP.NET MVC vytvořte aplikaci pro sledování chyb a požadavků. Aplikace by měla dovolit evidenci zákazníků, zaměstnanců, projektů a jejich chyb nebo požadavků (Issues).

<b> Způsob uložení dat: </b> XML 

<b>Entity jsou následující: </b> 
* <u>Zákazníkem</u> je člověk nebo firma, která má alespoň <b>jméno</b> a kontaktní <b>e-mailovou adresu</b>. 
* <u>Zaměstnanci</u> jsou osoby řešící problémy. 
* <u>Projekty</u> jsou vázané zákazníka. Ke každému projektu se eviduje <b>seznam chyb a požadavků</b>, <b>typ </b> (chyba/požadavek), <b>stav</b> (např. nový/řeší se/vyřešeno/zamítnuto), <b>zadavatel</b> (jméno člověka kdo nahlásil chybu), <b>řešitel</b> (zaměstnanec), <b>datum zadání</b>, <b>datum dokončení</b>.  <br>

<b>Aplikace by měla:</b>
* Zobrazit, vytvářet a editovat zákazníky, osoby, projekty, chyby/požadavky a změny.
* Obsahovat přehled projektů, kde budou projekty rozděleny do skupiny podle zákazníka.
* V přehledu projektů zobrazit počty nezpracovaných/řešících se/dokončených chyb, a stejně tak i požadavků
* Obsahovat přehled všech chyb a požadavků s možností filtru podle projektu, typu a stavu 
* V přehledu chybu/požadavků viditelně odlišovat jejich typ (chyba/požadavek) a stav 
* Ošetřovat vstupy uživatele a nedovolit chybné zadání údajů 
* Umožnit uživatelům vést u daného požadavku diskuzi 
* Umožnit uživateli zaregistrovat se ke sledování změn nad jakýmkoliv požadavkem a poskytnou nástroje pro správu aktivních notifikací. 
* Oznámení by se měla, jak zobrazovat v systému, tak být podle preferencí zasílána uživateli e-mailem.