# Upotreba lokalne Matične knjige

## Instalacija

Preuzmite **DigitalniDom-Local-Setup-x64.exe** iz posljednjeg GitHub izdanja. Potreban je Windows 10 ili 11 (64-bitni). Ako instalacija javi da nedostaje Visual C++ Runtime, instalirajte Microsoft Visual C++ Redistributable (x64) i ponovno pokrenite instalaciju Digitalnog doma. [GitHub izdanje](https://github.com/Domagojdomza/digitalni-dom-local/releases/latest) · [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)

Otvorite **Digitalni dom** iz izbornika Start. Za novu evidenciju odaberite **Kreiraj novi dom**. Za prijenos iz web aplikacije slijedite korake u nastavku.

## Prijenos iz web aplikacije Digitalni dom

1. Prijavite se u web aplikaciju kao administrator. U **Postavkama doma → Izvoz podataka** odaberite **Preuzmi sve podatke doma** i spremite ZIP na sigurno mjesto.
2. U lokalnoj aplikaciji otvorite **Prva instalacija → Uvezi postojeći dom** i odaberite taj ZIP. Polje **Lozinka paketa** ostavite prazno.
3. Ostavite **Korisnički kod** praznim za preuzimanje postojećeg administratorskog koda. Postavite novu lokalnu lozinku od najmanje 15 znakova.
4. Kliknite **Dovrši postavljanje** pa **Idi na prijavu**. Kod doma i administratorski kod su popunjeni. Upišite lokalnu lozinku iz prethodnog koraka.
5. Usporedite broj korisnika s web evidencijom. Provjerite nekoliko kartona, pripadajuće dokumente i raspored po sobama. Izvorni ZIP zadržite za arhivu.

Ako se odmah otvori prijava, na računalu već postoji postavljen lokalni profil. Za uvoz u odvojeni profil najprije zaustavite glavni lokalni poslužitelj pa pokrenite prečac **Oporavak Digitalnog doma** iz izbornika Start.

## Sobe, korisnici i sigurnosne kopije

- U **Sobe i kreveti → Nova soba** upišite oznaku i broj kreveta pa spremite.
- U **Matična knjiga → Novi korisnik** unesite podatke i odaberite slobodan krevet. Smještaj možete urediti i u postojećem kartonu.
- U korisničkom izborniku otvorite **Lokalna administracija**. Postavite odredište i lozinku sigurnosne kopije pa izradite prvu kopiju. Lozinku kopije spremite tako da vam ostane dostupna za oporavak.
- U praznom profilu možete uvesti i šifriranu kopiju s nastavkom `.ddbackup`. U tom slučaju u čarobnjak unesite i lozinku paketa.

## Provjera instalacijske datoteke

U izdanju se nalazi `SHA256SUMS.txt`. Ako želite provjeriti preuzetu datoteku, u PowerShellu iz mape za preuzimanje pokrenite:

```powershell
Get-FileHash -Algorithm SHA256 .\DigitalniDom-Local-Setup-x64.exe
```

Dobiveni zbroj mora odgovarati zapisu u `SHA256SUMS.txt`.
