[[https://github.com/stechy1/drd/blob/master/screenshots/settings.png|alt=Nastavení aplikace]]

Jako každá jiná aplikace, ani tato se neobejde bez nastavení.
Do nastavení se dostanete z hlavního okna přes Nástroje -> Nastavení.

V současné době lze v nastavení pouze zapínat/vypínat online databázi. 

Po prvním spuštění aplikace je online databáze deaktivovaná, takže je potřeba ji aktivovat. 
Nejdříve je potřeba přepnout přepínač doprava - zapnuto. Tím se aktivuje tlačítko pro výběr souboru.
Soubor musí obsahovat přístupové údaje k Firebase databázi. Příklad těchto údajů je vidět na konci této stránky.

Když vyberete správný soubor, tak se zobrazí notifikace, zda-li bylo navázání spojení úspěšné, či nikoliv.
Pokud spojení bylo úspěšné, lze začít využívat veškeré výhody, které online databáze nabízí. Vhodné je se nejdříve zaregistrovat. Tím se zpřístupní možnost nahrávat předměty/nestvůry do online databáze.

```
{
  "type": "service_account",
  "project_id": "PUT_YOUR_PROJECT_ID",
  "private_key_id": "PUT_YOUR_PRIVATE_KEY_ID",
  "private_key": "PUT_YOUR_PRIVATE_KEY",
  "client_email": "PUT_YOUR_CLIENT_EMAIL",
  "client_id": "PUT_YOUR_CLIENT_ID",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://accounts.google.com/o/oauth2/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "PUT_YOUR_CERT_URL"
}
```