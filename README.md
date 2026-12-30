# GitHub-Repository-Stars
A short program that showcases the 30 most starred repositories written in Python on GitHub.

# GitHub Python Stars

Το πρόγραμμα βρίσκει τα δημοφιλέστερα Python projects στο GitHub και τα εμφανίζει σε ένα διαδραστικό γράφημα με μπάρες.

## Δυνατότητες

- Εμφανίζει έως 30 repositories με πάνω από 10.000 αστέρια.
- Δείχνει τον ιδιοκτήτη και την περιγραφή όταν περνάτε το ποντίκι πάνω από μια μπάρα.
- Τα ονόματα των repositories είναι σύνδεσμοι.

## Πώς δουλεύει

1. Στέλνει ένα αίτημα στο GitHub API με τη βιβλιοθήκη `requests`.
2. Λαμβάνει την απάντηση σε μορφή JSON και την τυπώνει στην οθόνη.
3. Κρατάει από κάθε repository το όνομα, τον σύνδεσμο, τα αστέρια, τον ιδιοκτήτη και την περιγραφή.
4. Δημιουργεί το γράφημα με τη βιβλιοθήκη `plotly` και το ανοίγει στον browser.

## Στιγμιότυπο

![Στιγμιότυπο του γραφήματος](docs/screenshot.png)

## Απαιτήσεις

- Σύνδεση στο internet και web browser.
- Για την έτοιμη έκδοση: Windows x64 (δεν χρειάζεται Python).
- Για τον πηγαίο κώδικα: Python 3.10 ή νεότερη και οι βιβλιοθήκες `requests`, `plotly`, `pandas`.


## GitHub token (προαιρετικό)

Το πρόγραμμα λειτουργεί και χωρίς token. Αν θέλετε υψηλότερα όρια αιτημάτων, ορίστε το στο PowerShell πριν από την εκτέλεση:

```terminal
setx GITHUB_TOKEN "your_token_here"
Μετά κάνε restart  τόν editor.
```

Μη γράφετε ποτέ το token μέσα στον κώδικα.

## Τεχνολογίες

Python, Requests, Plotly, PyInstaller, GitHub API.

## Γνωστοί περιορισμοί

- Δεν λειτουργεί χωρίς internet.
- Δεν εμφανίζει δικά του μηνύματα σε περίπτωση σφάλματος.
- Δείχνει μόνο την πρώτη σελίδα αποτελεσμάτων.

## Άδεια

MIT, δείτε το αρχείο [LICENSE](LICENSE).
