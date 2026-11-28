# GovPay BOM 2.0.5

Data rilascio: 2026-11-28

Release di sicurezza e manutenzione: porta Spring Boot a 4.1.3 con le
correzioni di sicurezza di Spring Framework, Spring Security e Spring Data
uscite da agosto, risolve le segnalazioni su Tomcat, Logback, Jackson,
FreeMarker, Micrometer e Swagger UI, e allinea tutte le dipendenze e i plugin
all'ultima patch stabile. Introduce inoltre il controllo della versione minima
di Maven, il profilo `dist` per gli script SQL dei batch e il filtro delle
risorse come in `spring-boot-starter-parent`.

---

## Sicurezza — segnalazioni risolte

### Spring

- **Spring Framework 7.0.9+** — CVE-2026-47883 (open redirect in
  `UrlHandlerFilter`), CVE-2026-47884 (SSRF/RCE via `XsltView`),
  CVE-2026-47885, CVE-2026-47886, CVE-2026-47887, CVE-2026-47889,
  CVE-2026-47890, CVE-2026-47891, CVE-2026-59281, CVE-2026-59282,
  CVE-2026-59313, CVE-2026-59314.
- **Spring Security 7.1.1+** — CVE-2026-41707 (HIGH, cache dei claim `jti` in
  `DPoPProofJwtDecoderFactory`), CVE-2026-47842, CVE-2026-59270,
  CVE-2026-59276, CVE-2026-59277.
- **Spring Data JPA 4.1.1+** (via `spring-data-bom` 2026.0.1+) —
  CVE-2026-47834 (bypass della validazione di `Sort`).

Fix: Spring Boot **4.1.3**, Spring Framework **7.0.11**, Spring Security
**7.1.3**, Spring Data **2026.0.3**, Spring Batch **6.0.6**.

### Tomcat embedded

CVE-2026-53404, CVE-2026-53434, CVE-2026-50229, CVE-2026-55276,
CVE-2026-55955, CVE-2026-55956, CVE-2026-59083, CVE-2026-59084,
CVE-2026-66299.

Fix: **11.0.27**, ora fornita direttamente da Spring Boot 4.1.3 (l'override
introdotto durante il ciclo 2.0.5 è stato rimosso).

### Logback

- **CVE-2026-19880** (CWE-22, path traversal tramite un valore MDC usato come
  discriminator di un `FileAppender`). Affette tutte le versioni da 0.9.14 a
  1.6.2, nessun backport sul ramo 1.5.x.

Fix: **1.6.8** (Spring Boot 4.1.3 gestisce ancora 1.5.38: l'override resta).

### Jackson

- Jackson 3: **GHSA-7hhh-6rmp-j9qf** (`jackson-core`),
  **GHSA-cxp5-3px4-pw24** e **GHSA-wv8q-qhhj-9h54** (`jackson-databind`),
  CVSS 7.5.
- Jackson 2: **CVE-2026-68497** / **GHSA-q4xh-88c3-wmh7** (HIGH, DoS nel
  parsing di `Duration` e `XMLGregorianCalendar`) e **GHSA-wjgm-6hv5-3cvf**
  (deserializzazione di `Path` senza allowlist degli schemi).

Fix: Jackson 3 **3.3.0**, Jackson 2 **2.23.0**.

### FreeMarker

- **CVE-2026-84939** / **GHSA-27j2-h3m2-8237** (CVSS 9.1, path traversal nel
  caricamento dei template).

Fix: **2.3.35**, ora fornita direttamente da Spring Boot.

### Micrometer

- **CVE-2026-59296** (CVSS 5.9, newline non sanificati in nomi e tag delle
  metriche).

Fix: **1.17.3**, fornita da Spring Boot 4.1.3.

### Swagger UI (DOMPurify)

- **CVE-2026-116802**, **CVE-2026-116803**, **CVE-2026-116804** su DOMPurify
  3.4.16.

Fix: `org.webjars:swagger-ui` **5.34.1** (DOMPurify 3.4.17). springdoc 3.2.0
porta la 5.34.0, quindi l'override resta.

---

## Novità

### Versione minima di Maven

`maven-enforcer-plugin` 3.7.0 è attivo nei `<build><plugins>` del BOM ed è
quindi ereditato da tutti i progetti: richiede **Maven 3.8.1 o successivo**
(proprietà `maven.min.version`), il minimo di `dependency-check-maven` 13.x.
Con Maven più vecchi la build si ferma subito con un messaggio esplicito.

### Profilo `dist` per gli script SQL dei batch

Nuovo profilo, non attivo di default: estrae gli schemi Spring Batch da
`spring-batch-core` e gli script di svecchiamento (`sql/cleanup/**`) dalla
govpay-common che il batch ha già tra le dipendenze
(`dependency:unpack-dependencies`), e li impacchetta in `target/sql.zip` con
`maven-assembly-plugin`. Il batch fornisce solo `src/assembly/sql.xml` e si
attiva con `mvn -Pjar,dist`. Un batch con una govpay-common che non contiene
gli script ottiene un `sql.zip` con i soli schemi Spring Batch.

### Filtro delle risorse

Come in `spring-boot-starter-parent`: i file `application*.properties`, `.yml`
e `.yaml` sono filtrati con il delimitatore `@` (`resource.delimiter`), gli
altri file di `src/main/resources` sono copiati senza filtro. Permette, ad
esempio, `springdoc.swagger-ui.version=@swagger-ui.version@`.

### Ordine di import di `junit-bom`

`junit-bom` è ora importato prima di `spring-boot-dependencies`: prima la
proprietà `junit-jupiter.version` non aveva effetto e restava la versione di
Spring Boot.

### Override rimossi

Non più necessari perché Spring Boot 4.1.3 fornisce già versioni corrette:
Tomcat, Netty, FreeMarker, Micrometer, Apache HttpClient 5 e HttpCore 5.
Rimossa anche la gestione di `jackson-datatype-jsr310`: in Jackson 3 il
supporto `java.time` è incluso in `jackson-databind`.

---

## Aggiornamenti dipendenze

- **Spring Boot**: 4.1.0 → 4.1.3
- **Spring Framework**: 7.0.8 → 7.0.11
- **Spring Security**: 7.1.0 → 7.1.3
- **Spring Data**: 2026.0.0 → 2026.0.3
- **Spring Batch**: 6.0.4 → 6.0.6
- **Hibernate ORM**: 7.4.5.Final → 7.4.17.Final
- **Jackson 3**: 3.2.2 → 3.3.0
- **Jackson 2**: 2.21.5 → 2.23.0
- **Logback**: 1.5.38 → 1.6.8
- **SLF4J**: 2.0.18 → 2.0.20
- **Log4j 2**: 2.25.5 → 2.26.1
- **PostgreSQL JDBC**: 42.7.13 → 42.7.15
- **MySQL Connector/J**: 26.7.0 → 26.10.0
- **Microsoft SQL Server JDBC**: 13.4.0.jre11 → 13.6.3.jre11
- **Oracle JDBC** (`ojdbc11`): 23.26.3.0.0 → 23.26.4.0.0
- **H2**: 2.4.240 → 2.5.252
- **springdoc-openapi**: 3.1.0 → 3.2.0
- **Swagger UI**: 5.32.14 → 5.34.1
- **Swagger v3** (`swagger-annotations`): 2.2.54 → 2.2.55
- **Swagger v1** (`swagger-annotations`): 1.6.2 → 1.6.17
- **jackson-databind-nullable**: 0.2.11 → 0.2.13
- **OpenAPI Generator**: 7.23.0 → 7.28.0
- **Google Guava**: 33.7.1-jre → 33.8.0-jre
- **Apache Commons Lang 3**: 3.20.0 → 3.22.0
- **Apache Commons Codec**: 1.22.1 → 1.23.0
- **Lombok**: 1.18.46 → 1.18.48
- **JUnit**: 6.0.3 → 6.1.3
- **Mockito**: 5.23.0 → 5.25.0

### Plugin

- **OWASP dependency-check-maven**: 12.2.2 → 13.0.0
- **maven-enforcer-plugin**: nuovo, 3.7.0
- **maven-dependency-plugin**: nuovo, 3.11.0
- **maven-assembly-plugin**: nuovo, 3.8.0
- **maven-compiler-plugin**: 3.13.0 → 3.16.0
- **maven-surefire-plugin** / **maven-failsafe-plugin**: 3.5.5 → 3.6.1
- **maven-jar-plugin**: 3.4.2 → 3.5.1
- **maven-resources-plugin**: 3.3.1 → 3.5.0
- **maven-source-plugin**: 3.3.1 → 3.4.0
- **maven-clean-plugin**: 3.4.0 → 3.5.0
- **maven-install-plugin** / **maven-deploy-plugin**: 3.1.3 → 3.2.0
- **JaCoCo**: 0.8.14 → 0.8.16
- **jaxb2-maven-plugin**: 4.1.0 → 4.3.0
- **central-publishing-maven-plugin**: 0.11.0 → 0.12.0

Spring Boot 4.2, springdoc-openapi 3.2.1 e Swagger Core 3.0.0 restano fuori
dalla linea 2.0.x e sono previsti sulla linea 2.1.x (ramo `3.11.x`).

---

## Segnalazioni note non risolvibili

**HdrHistogram 2.2.2** — `CVE-2026-14683`, `CVE-2026-14686`: invariato
rispetto alla 2.0.4. La 2.2.2 resta l'ultima versione pubblicata; le
segnalazioni sono contestate dal vendor (CVSS 3.3 LOW, solo accesso locale) e
vanno gestite come falso positivo nei progetti che le segnalano.

---

## Upgrade da 2.0.4

Basta aggiornare la coordinata `<version>` a `2.0.5`. Punti da verificare nei
progetti a valle:

- **Maven 3.8.1 o successivo** — obbligatorio per l'enforcer; con Maven 3.6.x
  la build si ferma in fase di `validate`.
- **`jackson-datatype-jsr310`** — non è più gestito dal BOM: un progetto che
  lo dichiara senza versione non compila più. Con Jackson 3 va rimosso, il
  supporto `java.time` è già in `jackson-databind`.
- **Filtro delle risorse** — i file `application*.properties/yml/yaml` sono
  ora filtrati con `@...@`: un valore che contiene davvero `@nome@` verrebbe
  sostituito se `nome` è una proprietà Maven.
- **Logback 1.6** — passaggio di minor rispetto alla 1.5.x gestita da Spring
  Boot: conviene verificare l'avvio con la propria `logback-spring.xml`.

La build completa di govpay-fdr-batch (355 test) e govpay-console-api (1455
test, client rigenerati con OpenAPI Generator 7.28.0) passa senza errori.

## Coordinate Maven

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.gov4j.govpay</groupId>
            <artifactId>govpay-bom</artifactId>
            <version>2.0.5</version>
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
[RELEASE_NOTES-2.0.3.md](RELEASE_NOTES-2.0.3.md) e
[RELEASE_NOTES-2.0.4.md](RELEASE_NOTES-2.0.4.md).
