Tento dokument popisuje štruktúru dát v $rootScope aplikácie.

# $rootScope.security
dáta týkajúce sa bezpečnosti
## $rootScope.security.currentUser
Práve prihlásený používateľ. Ak nie je prihlásený žiaden používateľ, hodnota môže byť undefined, null, alebo false. Ak je používateľ prihlásený, vlastnosť obsahuje systemCredentials daného používateľa mimo vybrané polia (napr. password hash).

# $rootScope.go = function(where)
Univerzalna funkcia pre zmenu lokacie