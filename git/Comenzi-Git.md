# Git și GitHub — comenzile proiectului

## Ce este Git?
Git este un program care urmărește versiunile fișierelor. Cu ajutorul lui putem vedea ce modificări am făcut și putem salva etape ale lucrării.

## Ce este GitHub?
GitHub este un serviciu online pe care putem păstra repository-ul și îl putem prezenta profesorului folosind un link.

## Comenzile explicate pe pași

### 1. Verificarea Git
```bash
git --version
```
Arată versiunea Git instalată.

### 2. Configurarea datelor
```bash
git config --global user.name "Numele Prenumele"
git config --global user.email "adresa@example.com"
```
Înlocuim valorile cu numele și e-mailul propriu. Aceste comenzi identifică autorul viitoarelor commituri locale.

### 3. Inițializarea repository-ului
```bash
git init
```
Transformă folderul proiectului într-un repository local.

### 4. Verificarea stării
```bash
git status
```
Arată ce fișiere sunt noi sau modificate.

### 5. Adăugarea fișierelor
```bash
git add .
```
Pregătește modificările pentru salvare.

### 6. Salvarea unei versiuni
```bash
git commit -m "Adaugare documentatie si diagrame"
```
Creează o versiune a proiectului în istoricul Git.

### 7. Ramura principală
```bash
git branch -M main
```
Numește ramura principală „main”.

### 8. Legătura cu GitHub
```bash
git remote add origin https://github.com/whoisevelina-cloud/Jurnal_financiar_studenti.git
```
Asociază folderul local cu repository-ul online.

### 9. Publicarea fișierelor
```bash
git push -u origin main
```
Trimite modificările locale către GitHub. Poate fi necesară autentificarea.

### 10. Alte comenzi utile
```bash
git log --oneline
git pull origin main
git clone https://github.com/whoisevelina-cloud/Jurnal_financiar_studenti.git
```
- `git log --oneline` — afișează istoricul pe scurt.
- `git pull origin main` — aduce modificările de pe GitHub.
- `git clone` — copiază un repository existent pe calculator.

## Cum lucrăm cu repository-ul deja creat

Pentru că repository-ul de pe GitHub **există deja**, cea mai simplă metodă este să-l clonăm:

```bash
git clone https://github.com/whoisevelina-cloud/Jurnal_financiar_studenti.git
cd Jurnal_financiar_studenti
```

Copiem în acest folder documentele Word și imaginile pe care dorim să le încărcăm, apoi executăm:

```bash
git status
git add .
git commit -m "Adaugare document Word si imagini"
git push
```

**Notă:** acest fișier conține explicațiile comenzilor. Scrierea lor în document nu înseamnă că aceste comenzi au fost executate pe calculatorul elevului. La lucrarea școlară se pot adăuga capturi reale din Git Bash.

**Sursă:** https://git-scm.com/book/en/v2 și https://docs.github.com/
