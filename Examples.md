```
C:\mm\bin>maxmind-geoip2-csv2sql-converter.bat -c GeoLite2-Country-CSV.mysql.default.ini -k M8jFjv3vZWrOCaZN -i 4,6 -ds true
MaxMind GeoIP2 csv2sql Converter v1.0
https://github.com/mbto/maxmind-geoip2-csv2sql-converter
Supported locales: en,ru,de,es,fr,ja,pt-BR,zh-CN, IP versions: v4,v6
Country emoji: 251 (Default: 250 country + 1 for unresolved)
Available processors: 4

Resolved config path 'C:\mm\bin\GeoLite2-Country-CSV.mysql.default.ini'
Resolving output directory path
Resolved output directory path 'C:\mm\bin\converted'
Grabbing archive
Requesting https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-Country-CSV&license_key=M8jFjv3vZWrOCaZN&suffix=zip
Extracted from headers: archive name 'GeoLite2-Country-CSV_20210713.zip' @ 2 027 318 bytes (1,93 mb)
Downloading archive to 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713.zip'
Resolved archive path 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713.zip' in 0m 3s @ 2 027 318 bytes (1,93 mb)
Resolved scripts path 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713'
Summary:
  Edition ID: GeoLite2-Country-CSV
  DBMS name: mysql
  Profile name: default
Arguments of converting:
  IP versions: v4,v6
  Locales: en,ru,de,es,fr,ja,pt-BR,zh-CN
  Locations filter: no filter
  Max megabytes count per file: 64
  Max records per line: 100
  Values count per insert: no limit
Sources from 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713.zip'
  'GeoLite2-Country-Locations-en.csv'
  'GeoLite2-Country-Locations-ru.csv'
  'GeoLite2-Country-Locations-de.csv'
  'GeoLite2-Country-Locations-es.csv'
  'GeoLite2-Country-Locations-fr.csv'
  'GeoLite2-Country-Locations-ja.csv'
  'GeoLite2-Country-Locations-pt-BR.csv'
  'GeoLite2-Country-Locations-zh-CN.csv'
  'GeoLite2-Country-Blocks-IPv4.csv'
  'GeoLite2-Country-Blocks-IPv6.csv'
Extracting archive
Extracting 'GeoLite2-Country-Blocks-IPv4.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Blocks-IPv4.csv'
Extracting 'GeoLite2-Country-Locations-es.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-es.csv'
Extracting 'GeoLite2-Country-Locations-en.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-en.csv'
Extracting 'GeoLite2-Country-Locations-de.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-de.csv'
Extracting 'GeoLite2-Country-Locations-pt-BR.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-pt-BR.csv'
Extracting 'GeoLite2-Country-Locations-fr.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-fr.csv'
Extracting 'GeoLite2-Country-Locations-ru.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-ru.csv'
Extracting 'GeoLite2-Country-Locations-zh-CN.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-zh-CN.csv'
Extracting 'GeoLite2-Country-Locations-ja.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-ja.csv'
Extracting 'GeoLite2-Country-Blocks-IPv6.csv' -> 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Blocks-IPv6.csv'
Extracted 10 entries in 0m 0s
[     main] Started 'location converter'
[     main] Started converting 'GeoLite2-Country-Locations-en.csv'
[     main] Started converting 'GeoLite2-Country-Locations-ru.csv'
[     main] Started converting 'GeoLite2-Country-Locations-de.csv'
[     main] Started converting 'GeoLite2-Country-Locations-es.csv'
[     main] Started converting 'GeoLite2-Country-Locations-fr.csv'
[     main] Started converting 'GeoLite2-Country-Locations-ja.csv'
[     main] Started converting 'GeoLite2-Country-Locations-pt-BR.csv'
[     main] Started converting 'GeoLite2-Country-Locations-zh-CN.csv'
[ Thread-0] Started 'location writer'
[ Thread-0] Started building 'country_000.sql'
[     main] Finished converting 'GeoLite2-Country-Locations-en.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-ru.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-de.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-es.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-fr.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-ja.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-pt-BR.csv'
[     main] Finished converting 'GeoLite2-Country-Locations-zh-CN.csv'
[     main] Waiting for terminate writer from 'location converter'
[ Thread-0] Finished building 'country_000.sql' @ 65 333 bytes (0,06 mb)
[ Thread-0] Finished 'location writer' in 0m 0s
[     main] Terminated writer from 'location converter'
[     main] Finished 'location converter' in 0m 0s
[-worker-3] Started 'ipv6 converter'
[-worker-1] Started 'ipv4 converter'
[-worker-1] Started converting 'GeoLite2-Country-Blocks-IPv4.csv'
[-worker-3] Started converting 'GeoLite2-Country-Blocks-IPv6.csv'
[ Thread-2] Started 'ipv6 writer'
[ Thread-1] Started 'ipv4 writer'
[ Thread-1] Started building 'ipv4_000.sql'
[ Thread-2] Started building 'ipv6_000.sql'
[-worker-3] Finished converting 'GeoLite2-Country-Blocks-IPv6.csv'
[-worker-3] Waiting for terminate writer from 'ipv6 converter'
[ Thread-2] Finished building 'ipv6_000.sql' @ 29 045 478 bytes (27,70 mb)
[ Thread-2] Finished 'ipv6 writer' in 0m 2s
[-worker-3] Terminated writer from 'ipv6 converter'
[-worker-3] Finished 'ipv6 converter' in 0m 2s
[-worker-1] Finished converting 'GeoLite2-Country-Blocks-IPv4.csv'
[-worker-1] Waiting for terminate writer from 'ipv4 converter'
[ Thread-1] Finished building 'ipv4_000.sql' @ 43 538 412 bytes (41,52 mb)
[ Thread-1] Finished 'ipv4 writer' in 0m 2s
[-worker-1] Terminated writer from 'ipv4 converter'
[-worker-1] Finished 'ipv4 converter' in 0m 2s
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Blocks-IPv4.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-es.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-en.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-de.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-pt-BR.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-fr.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-ru.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-zh-CN.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Locations-ja.csv'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\GeoLite2-Country-Blocks-IPv6.csv'
Generating scripts
'country_create' -> 'country_create.sql'
'ipv4_create' -> 'ipv4_create.sql'
'ipv6_create' -> 'ipv6_create.sql'
'country_indexes' -> 'country_indexes.sql'
'ipv4_indexes' -> 'ipv4_indexes.sql'
'ipv6_indexes' -> 'ipv6_indexes.sql'
'load_data' -> 'load_data.sql'
'windows_loader' -> 'loader.bat'
'unix_loader' -> 'loader.sh'
Finished generating scripts in 0m 0s
Started building 'maxmind-geoip2-csv2sql.zip' with 12 entries
Archiving 'country_create.sql' @ 1 910 bytes (0,00 mb)
Archiving 'ipv4_create.sql' @ 893 bytes (0,00 mb)
Archiving 'ipv6_create.sql' @ 915 bytes (0,00 mb)
Archiving 'country_000.sql' @ 65 333 bytes (0,06 mb)
Archiving 'ipv4_000.sql' @ 43 538 412 bytes (41,52 mb)
Archiving 'ipv6_000.sql' @ 29 045 478 bytes (27,70 mb)
Archiving 'country_indexes.sql' @ 78 bytes (0,00 mb)
Archiving 'ipv4_indexes.sql' @ 1 312 bytes (0,00 mb)
Archiving 'ipv6_indexes.sql' @ 1 312 bytes (0,00 mb)
Archiving 'load_data.sql' @ 453 bytes (0,00 mb)
Archiving 'loader.bat' @ 247 bytes (0,00 mb)
Archiving 'loader.sh' @ 181 bytes (0,00 mb)
Finished building 'maxmind-geoip2-csv2sql.zip' in 0m 1s @ 13 412 819 bytes (12,79 mb)
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\country_000.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv4_000.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv6_000.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\country_create.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv4_create.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv6_create.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\country_indexes.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv4_indexes.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\ipv6_indexes.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\load_data.sql'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\loader.bat'
Deleted 'C:\mm\bin\converted\GeoLite2-Country-CSV_20210713\loader.sh'
Stats:
  country: 252
  country includes which unknown: 2
  ipv4: 340547
  ipv6: 111084
Complete in 0m 7s
```
![Screenshot_1](https://user-images.githubusercontent.com/8545291/125509070-15576215-2761-49a5-9096-9b7d7f715a33.png)
![Screenshot_2](https://user-images.githubusercontent.com/8545291/125509671-3ca45a81-7caf-4655-9dc4-885f7583e276.png)
![Screenshot_3](https://user-images.githubusercontent.com/8545291/125509689-7454257a-efc1-4eca-9afc-28fb0b69c93d.png)
![Screenshot_4](https://user-images.githubusercontent.com/8545291/125509691-728ca6ab-ee3e-4e0a-8baf-412bd217e289.png)
![Screenshot_5](https://user-images.githubusercontent.com/8545291/125509696-55842672-0645-4a44-8064-41643fadeedb.png)
![Screenshot_6](https://user-images.githubusercontent.com/8545291/125509697-21e7d95b-f4bc-4573-be88-a803416f16b2.png)
![Screenshot_1](https://user-images.githubusercontent.com/8545291/125510879-b9beccb3-21d1-4734-8def-b683a359c87d.png)
```
C:\mm\bin>C:/mm/bin/converted/GeoLite2-Country-CSV_20210713/loader.bat
Active code page: 65001
mysql: [Warning] Using a password on the command line interface can be insecure.
Done
```
![Screenshot_5](https://user-images.githubusercontent.com/8545291/125511175-9d1d0d47-1562-4a32-99ca-d23a1dfbfb59.png)
![Screenshot_3](https://user-images.githubusercontent.com/8545291/125510883-895dca1e-5e8a-49a1-801c-35d525656712.png)
![Screenshot_4](https://user-images.githubusercontent.com/8545291/125510886-e430812c-3ae2-4910-acaf-e5c0aab28b84.png)
![Screenshot_1](https://user-images.githubusercontent.com/8545291/125511640-e1d93ab5-2584-4e0f-9c55-519178997f1e.png)