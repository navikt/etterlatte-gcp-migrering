# etterlatte-gcp-migrering

Verktøy for å gjennomføre databasemigrering mellom Google Cloud SQL databaser på en sikker måte.

Med denne fremgangsmåten er det også mulig å velge spesifikke tabeller som skal migreres. Dette i motsetning til andre verktøy som kun tilbyr
migrering av hele databaser.

Obs merk at denne applikasjonen er begrenset til maks 512 mb.
Om man deployer med en ugydlig config må man sjekke loggene til applikasjonsressursen evt serviceressursen som blir opprettet i
tillegg til podden.

## Plan for databasemigrering

Skal gjøres i dev før produksjon - alltid!

## Forarbeid

1. Flytt all logikk og trafikk til målappen. Sørg for at alle apper går via den nye appen før databasen migreres. Dette deler migreringen i to uavhengige steg og gjør rollback enklere.
2. Eksporter skjemadefinisjoner for tabellene som skal flyttes
    ```shell
    pg_dump -h localhost -p 5432 -U <BRUKER> -d <KILDEDATABASE> --schema-only --exclude-table-data=flyway_schema_history
    ```
3. Få opprettet skjema-innhold i den databasen man skal flytte data inn i (helst via Flyway)

   Merk: Det kan være lurt å tenke på om man vi vil legge på indeksene i etterkant da
   insert med hele tabellen sammen med indeksering kan ta lang tid. Sjekk indekstørrelse opp mot tabellstørrelse for
   å avgjøre dette evt en test i dev/lokalt.
4. Lag servicebruker i GCP med SQL admin-tilganger (hvis den ikke allerede finnes): https://console.cloud.google.com/iam-admin/serviceaccounts/create
5. Legg til servicebrukeren manuelt i Cloud Console for BEGGE databaser:

   Gå til: ```SQL instances → Users → Add user account```

   OBS: Sjekk hva eksisterende bruker  heter:
    * Eksempel: 
      * Fullt navn``migrering-user@<PROSJEKT_ID>.iam.gserviceaccount.com``
      * Kort navn:``migrering-user@<PROSJEKT_ID>.iam``
6. Grant tilganger på kildedatabasen (helst via Flyway):
    ```postgresql
    GRANT USAGE ON SCHEMA public TO "cloudsqliamserviceaccount";   
    GRANT SELECT ON ALL TABLES IN SCHEMA public TO "cloudsqliamserviceaccount";
    GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO "cloudsqliamserviceaccount";
   ```
7. Grant tilganger på måldatabasen (helst via Flyway):
    ```postgresql
    GRANT USAGE ON SCHEMA public TO "cloudsqliamserviceaccount";
    GRANT INSERT ON ALL TABLES IN SCHEMA public TO "cloudsqliamserviceaccount";
    GRANT UPDATE ON ALL SEQUENCES IN SCHEMA public TO "cloudsqliamserviceaccount";
    ```
8. Verifiser at brukeren har riktige tilganger med kommandoen \dp i psql.

### Forarbeid - migreringspod

1. Klon repo:
   ```shell
   git clone https://github.com/navikt/etterlatte-gcp-migrering
   ```
2. Generer nøkkel for servicebruker
    * Gå til IAM → Service Accounts → Keys → Add key → JSON i GCP.
    * Lim inn JSON-nøkkelen i secret.yaml.
3. Apply secret for servicebruker:
   ```shell
   kubectl apply -f secret.yaml
   ```
4. Start migreringspod:
   ```shell
   kubectl apply -f gcloud.yaml
   ```
5. Sjekk de offentlige IP-adressene til både kilde- og målinstansen i GCP Console. Oppdater `network-dev.yaml` eller `network-prod.yaml` hvis adressene ikke stemmer med egress-regelen for TCP-port `3307`.
6. Apply network policy
   ```shell
   kubectl apply -f network-<dev/prod>.yaml
   ```
7. Restart pod slik at den leser inn secret og network policy
    * ``kubectl scale deployment gcloud --replicas=0``
    * Vent til pod er slått av, kjør deretter:
    * ``kubectl scale deployment gcloud --replicas=1``

## Selve migreringen
1. Scale ned target apper (kun nødvendig hvis vi faktisk skal flytte data):
    ```shell
   kubectl scale deployment <KILDEAPP> --replicas=0
   ```
2. Skru av audit-logging på databasen vi skriver til, slik at vi ikke spammer loggen. DETTE SKAL SKRUS PÅ IGJEN UANSETT UTFALL !!
3. Ta backup av begge databaser før du begynner. Dette kan du gjøre i GCP.
4. Finn navn på migreringspod:
   ```shell
   kubectl get pods | grep gcloud
   ```
5. Exec inn i pod:
   ```shell
   kubectl exec -it <PODNAVN> -c gcloud -- sh
   ```
   Bytt ut `PODNAVN` med navnet fra forrige steg, og fjern vinkelparentesene.
6. Autentiser servicebrukeren:
   ```shell
   gcloud auth activate-service-account <SERVICE_USER_FULLT_NAVN> --key-file /var/run/secrets/nais.io/migration-user/user
   ```
7. Sett prosjekt (ved behov, kjør ``gcloud projects list``):
    ```shell
    gcloud config set project <PROJECT_ID>
    ```
8. Finn connection name for kildedatabasen:
   ```shell
   gcloud sql instances describe KILDEINSTANS --format="get(connectionName)" --project PROJECT_ID
   ```
   Eksempel dev:
   ```shell
   gcloud sql instances describe etterlatte-vedtaksvurdering --format="get(connectionName)" --project etterlatte-dev-9b0b
   ```
9. Start Cloud SQL Auth Proxy v2 mot kildeinstansen. Bytt `KILDE_CONNECTION_NAME` med verdien fra forrige steg, uten vinkelparenteser. La proxyen kjøre i forgrunnen så du ser eventuelle feil.
   ```shell
   cloud-sql-proxy --auto-iam-authn \
     --credentials-file /var/run/secrets/nais.io/migration-user/user \
     --port 5432 \
     KILDE_CONNECTION_NAME
   ```
10. Når proxyen lytter på port `5432`, åpne en ny `kubectl exec`-sesjon i samme pod og test tilkoblingen. Bruk kortnavnet til IAM-brukeren (uten `.gserviceaccount.com`). Med `-d` angir du navnet på PostgreSQL-databasen, ikke instansens `connectionName`.
   ```shell
   psql -h 127.0.0.1 -p 5432 -U SERVICEBRUKER_KORTNAVN -d KILDEDATABASE \
     -c 'SELECT current_database(), current_user;'
   ```
11. Dump data fra kildedatabasen i sesjonen der du kjørte `psql`. Bruk samme brukernavn og databasenavn som i testen.
   ```shell
   pg_dump --format=custom -h 127.0.0.1 -p 5432 -U SERVICEBRUKER_KORTNAVN -d KILDEDATABASE -f /data/dump-custom.sql --data-only --exclude-table-data=flyway_schema_history && echo "data er dumpet"
   ```
12. Stopp proxyen med `Ctrl+C` i sesjonen der den kjører, slik at port `5432` blir ledig.
13. Finn connection name for måldatabasen:
    ```shell
    gcloud sql instances describe MAALINSTANS --format="get(connectionName)" --project PROJECT_ID
    ```
14. Start proxyen i forgrunnen mot målinstansen. Bytt `MAAL_CONNECTION_NAME` med verdien fra forrige steg.
    ```shell
    cloud-sql-proxy --auto-iam-authn \
      --credentials-file /var/run/secrets/nais.io/migration-user/user \
      --port 5432 \
      MAAL_CONNECTION_NAME
    ```
15. Test tilkoblingen som i steg 10, men med navnet på måldatabasen. Last deretter inn data i samme sesjon:
    ```shell
    pg_restore -h 127.0.0.1 -U SERVICEBRUKER_KORTNAVN -d MAALDATABASE -p 5432 --data-only /data/dump-custom.sql
    ```
16. Slett SQL-dump fra pod:
    ```shell
    rm /data/dump.sql
    ```
17. Scale opp kilde- og målapper igjen:

    Dette fordi vi får overvåkningsfeil hvis kildeappen ikke kjører
    ```shell
    kubectl scale deployment <KILDEAPP> --replicas=1
    kubectl scale deployment <MÅLAPP> --replicas=1
    ```
18. Skru på igjen audit-logging
    Merge PR med audit-logging-properties på i dev|prod.yaml, og (for å få riktig filtrering på hva som skal auditlogges):
    ```shell
    nais postgres enable-audit <MÅLAPP>
    ```

## Verifisering

Sjekk at audit-logging ble skrudd på:
```shell
nais postgres verify-audit MÅLAPP> --team etterlatte
```
Sjekk størrelser på tabeller og indekser i måldatabasen.
Sjekk at tegnsett ble riktig, at æ, ø og å er som forventet.

Det beste er å sjekke mot egne verdier, men Copilot anbefaler noe som dette:
```postgresql
SELECT relname AS table_name, pg_size_pretty(pg_total_relation_size(relid)) AS "Total Size", pg_size_pretty(pg_indexes_size(relid)) AS "Index Size", pg_size_pretty(pg_relation_size(relid)) AS "Actual Size" FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;
```

## Opprydding
Når migrering er fullført og verifisert:
```shell
kubectl delete -f gcloud.yaml
kubectl delete -f secret.yaml
kubectl delete -f network-<dev/prod>.yaml

# OBS: Slett secrets som er lagt inn for service-bruker i GCP-console 
# ENDA MERE OBS: SKRU PÅ AUDITLOGGING!
```

## Kjente feil

#### Proxyen starter ikke, eller `psql` får `Connection refused`

`cloud_sql_proxy: not found` betyr at du bruker kommandonavnet fra v1. Imaget i `gcloud.yaml` har v2, som heter `cloud-sql-proxy`. Hvis `psql` får `Connection refused` på `127.0.0.1:5432`, sjekk at proxyen lytter i samme pod før du feilsøker IP-adressene.

#### Proxyen får timeout mot instansen på TCP-port 3307

Sammenlign instansens offentlige IP (type `PRIMARY`) med adressen i `network-dev.yaml` eller `network-prod.yaml`. Eksempel for Beregning i dev:

```shell
gcloud sql instances describe etterlatte-beregning \
  --project etterlatte-dev-9b0b --format='yaml(ipAddresses)'
```

At `gcloud sql instances describe` svarer, viser at du når Cloud SQL Admin API. Det bekrefter ikke at podden når databaseinstansen.

#### Feil: "error: invalid command \N"

Dette er ikke en faktisk \N-feil. Det kan være en tilgangsfeil som skjer tidlig i kjøringen.
Det du egentlig vil se i loggen er noe slikt:

ERROR: permission denied for table behandling_versjon

Løsning: Gi cloudsqliamserviceaccount tilgang til tabellen som feiler. Se Forarbeid - Databaser

#### Feil: "password authentication failed"

Betyr at servicebrukeren ikke er lagt til i database-instansen.
Løsning: Se Forarbeid - Databaser steg 4.

#### Feil: "Number of retries exceeded while attempting to acquire PostgreSQL advisory lock"

Skjer hvis to pods prøver å kjøre Flyway-migrering samtidig.
Løsning: Konfigurer lockRetryCount eller sørg for at kun én pod kjører av gangen.

#### Feil: Ikke tilgang til nye tabeller selv om tilgang er gitt tidligere

Nye tabeller arver ikke eksisterende GRANT. Tilganger må gis på nytt.
Løsning: Kjør GRANTkommandoene på nytt. Se Forarbeid - Databaser steg 5 og 6.
