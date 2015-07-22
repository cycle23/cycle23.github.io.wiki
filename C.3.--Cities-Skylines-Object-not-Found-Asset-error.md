http://steamcommunity.com/app/255710/discussions/0/523890681410625851/#c535150948610874613

headers file:

```
Set-Cookie: sessionid=...; path=/
Set-Cookie: steamCountry=...; path=/
Set-Cookie: steamLogin=...; path=/
Set-Cookie: steamRememberLogin=...; path=/
Set-Cookie: recentlyVisitedAppHubs=...; path=/
Set-Cookie: timezoneOffset=...; path=/
Set-Cookie: __utma=...; path=/
Set-Cookie: __utmb=...; path=/
Set-Cookie: __utmc=...; path=/
Set-Cookie: __utmz=...; path=/
```

Curl loop on failed object list from log in ...\Steam\SteamApps\common\Cities_Skylines\Cities_Data\output_log.txt:

```
grep "Unknown prefab" output_log.txt  | sort | uniq  \
  | sed 's/.*prefab: //g' | sed 's/\..*//g' | grep "[0-9]" > ids.txt

for f in `cat ids.txt`; 
  do 
    curl -b headers --data "id=${f}&appid=255710&sessionid=yourIDhere"  \
        http://steamcommunity.com/sharedfiles/subscribe
  done
```

There is some possibility this may not be necessary if you switch to Beta mode in Steam or perhaps that indicates there is an update to help soon. That thread also has other links to help on this issue.

I also found out since this point that this worked for all my cities but one, where I also needed to have Traffic++ mod enabled, as the items it subscribes to were by name and not able to be found via simple search.