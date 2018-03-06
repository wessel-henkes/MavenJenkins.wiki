Download jenkins op https://jenkins.io/download/

# ## Troubleshoot
Vaak is je port 8080 bezet en krijg je erg veel errors. Om dit op te lossen moet je de port vrijmaken.

Open CMD als Admin
Typ netstat -ano | findstr :8080 en klik enter 1
Voer het commando taskkill /PID DATNUMMERZOALSHIERBOVEN /f en klik enter
Probeer de applicatie opnieuw uit te voeren