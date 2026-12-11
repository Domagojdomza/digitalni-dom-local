# Digitalni dom – puna lokalna verzija

Besplatna Windows instalacija za vlastite potrebe doma. Uključuje svih deset modula za rad doma, s lokalnom bazom podataka i korisničkim računima. Može raditi na istom računalu uz izdanje Matična knjiga jer svaka instalacija ima zasebnu bazu podataka.

## Instalacija i prijenos podataka

1. Na Windows 10 ili 11 (64-bitni) instalirajte `DigitalniDom-Local-Full-Setup-x64.exe`. Ako instalacija zatraži Visual C++ Redistributable (x64), preuzmite ga sa [službene Microsoftove stranice](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/).
2. Otvorite **Digitalni dom – Puna lokalna verzija** iz izbornika Start. Odaberite **Kreiraj novi dom** za praznu evidenciju ili **Uvezi postojeći dom** za ZIP izvoza cijelog doma iz web aplikacije.
3. Pri uvozu ostavite **Lozinku paketa** praznom. Ostavite i **Korisnički kod** praznim za preuzimanje postojećeg administratorskog koda. Postavite novu lokalnu administratorsku lozinku od najmanje 15 znakova.
4. Prijavite se i provjerite kartone, sobe, privitke te evidencije iz modula koje ste koristili na webu. Zadržite originalni ZIP za arhivu i izradite lokalnu sigurnosnu kopiju.

## Radnici i pristup

U **Radnici → Lokalni pristup** administrator izrađuje privremenu lozinku za odabranog radnika. Privremena lozinka prikazuje se jednom. Radnik koristi vlastiti korisnički kod i pri prvoj prijavi mijenja privremenu lozinku. Ranije web lozinke izostavljene su iz ZIP izvoza.

## Moduli i sigurnosne kopije

Dostupni su korisnici i kartoni, operativni rad i njega, smjene i rasporedi, financije, nabava, kontakti, katalog lijekova, fizioterapija, čišćenje i kuhinja. Prikaz pojedinih modula za radnike ovisi o ulozi računa.

U **Postavke doma → Lokalna administracija** postavite mapu i lozinku za dnevnu sigurnosnu kopiju. Tamo se može izraditi i ručna kopija. Za probni oporavak zaustavite glavni lokalni poslužitelj i pokrenite prečac **Oporavak pune lokalne verzije**.

Ako računala radnika trebaju dijeliti istu evidenciju, instalirajte aplikaciju na jedno namjensko računalo. Lokalni mrežni pristup uključite u **Lokalnoj administraciji** uz TLS certifikat kojem računala radnika vjeruju i vatrozid ograničen na mrežu doma.

Rad doma dostupan je bez interneta. Administracija hostirane platforme, ugovorni zapisi web davatelja i pozivnice e-mailom ostaju u okviru web usluge. Za njih zadržite originalni izvoz. `.ddbackup` kopije namijenjene su oporavku u izdanju koje ih je stvorilo.
