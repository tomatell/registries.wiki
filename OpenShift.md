Vytvorenie škálovateľnej aplikácie:  
`rhc app create -a registries -n unionsoft -s --no-git nodejs-0.10 mongodb-2.4`

Získanie url pre DB kde `registriesdb` a `unionsoft` môže byť nahradené za správne mená inštancií:  
`rhc ssh registriesdb -n unionsoft -- 'env|grep OPENSHIFT_MONGODB_DB_URL'|head -n 1|sed -e 's/OPENSHIFT_MONGODB_DB_URL=//'`

Získanie adresy pre push:  
`rhc app show registriesdemo -n unionsoft|grep "Git URL"|sed -e 's/^.*Git URL: *//'`

Nastavenie potrebných premenných, kde treba správne nastavit parametre:  
`rhc env set REGISTRIES_MONGODB_DB_URL=<url> -a registriesdemo -n unionsoft`