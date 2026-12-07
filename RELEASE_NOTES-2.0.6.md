# GovPay BOM 2.0.6

Data rilascio: 2026-12-07

Release di manutenzione: disattiva di default l'analizzatore OSS Index di
OWASP dependency-check, aggiorna Swagger v3 e Swagger UI all'ultima versione
stabile della linea e rimuove l'override di MySQL Connector/J, ormai gestito
da Spring Boot. Nessuna versione di Spring, Hibernate, Jackson o dei driver
JDBC cambia rispetto alla 2.0.5.

---

## Novità

### OSS Index disattivato di default

La proprietà `owasp.ossindex.analyzer.enabled` passa da `true` a `false`:
l'analisi di `dependency-check-maven` usa il solo database NVD e non richiede
più le credenziali di OSS Index. Un progetto che vuole ancora OSS Index lo
riattiva ridefinendo la proprietà nel proprio `pom.xml` o con
`-Dowasp.ossindex.analyzer.enabled=true`.

### Override rimosso

**MySQL Connector/J**: rimossi la proprietà `mysql.version` e la voce in
`<dependencyManagement>`, introdotti per CVE-2026-60586, CVE-2026-60623,
CVE-2026-60624 e CVE-2026-61082. Spring Boot 4.1.3 gestisce già la stessa
**26.10.0**, quindi la versione risolta non cambia.

---

## Aggiornamenti dipendenze

- **Swagger v3** (`swagger-annotations`): 2.2.55 → 2.2.56
- **Swagger UI** (`org.webjars:swagger-ui`): 5.34.1 → 5.36.0

Swagger UI 5.36.0 contiene DOMPurify 3.4.17 come la 5.34.1: le correzioni di
CVE-2026-116802, CVE-2026-116803 e CVE-2026-116804 restano. springdoc 3.2.0
porta ancora la 5.34.0, quindi l'override resta.

Spring Boot 4.2, springdoc-openapi 3.2.1 e Swagger Core 3.0.0 restano sulla
linea 2.1.x (ramo `3.11.x`). jaxb2-maven-plugin 4.3.1 richiede Maven 3.9.0 e
resta fuori finché il BOM accetta Maven 3.8.1.

---

## Segnalazioni note non risolvibili

**HdrHistogram 2.2.2** — `CVE-2026-14683`, `CVE-2026-14686`: invariato
rispetto alla 2.0.5. La 2.2.2 resta l'ultima versione pubblicata; le
segnalazioni sono contestate dal vendor (CVSS 3.3 LOW, solo accesso locale) e
vanno gestite come falso positivo nei progetti che le segnalano.

---

## Upgrade da 2.0.5

Basta aggiornare la coordinata `<version>` a `2.0.6`. Punti da verificare nei
progetti a valle:

- **OSS Index** — i progetti che ridefiniscono
  `owasp.ossindex.analyzer.enabled=true` mantengono OSS Index attivo; per usare
  il default del BOM va tolta la proprietà. Le credenziali di OSS Index passate
  dalla pipeline non servono più ma non danno errori.

Verificato con la build completa, test inclusi, di govpay-console-api,
govpay-portal-api, govpay-gde-api e govpay-stampe-api (linea 3.10.x), che
usano springdoc e Swagger UI: nessun errore.

## Coordinate Maven

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.gov4j.govpay</groupId>
            <artifactId>govpay-bom</artifactId>
            <version>2.0.6</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Per il changelog completo della linea 2.0.x fare riferimento a
[RELEASE_NOTES-2.0.0.md](RELEASE_NOTES-2.0.0.md),
[RELEASE_NOTES-2.0.1.md](RELEASE_NOTES-2.0.1.md),
[RELEASE_NOTES-2.0.2.md](RELEASE_NOTES-2.0.2.md),
[RELEASE_NOTES-2.0.3.md](RELEASE_NOTES-2.0.3.md),
[RELEASE_NOTES-2.0.4.md](RELEASE_NOTES-2.0.4.md) e
[RELEASE_NOTES-2.0.5.md](RELEASE_NOTES-2.0.5.md).
