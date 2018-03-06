Download jenkins op https://jenkins.io/download/

# ## Troubleshoot
Vaak is je port 8080 bezet en krijg je erg veel errors. Om dit op te lossen moet je de port vrijmaken.
Open CMD als Admin
1. Typ netstat -ano | findstr :8080 en klik enter 
https://camo.githubusercontent.com/6940523deb60850d202edbddbbc3e7b66c341812/68747470733a2f2f692e696d6775722e636f6d2f634748626a726a2e706e67
2. Voer het commando taskkill /PID DATNUMMERZOALSHIERBOVEN /f en klik enter
3. Probeer de applicatie opnieuw uit te voeren