# Peer Tutoring Exchange

Spring Boot / Lab 02 implementation. Base package: `edu.sst.peertutoringexchange`.

## Requirements

- JDK 17+
- Maven 3.8+ (or use the Maven wrapper/distribution installed in the environment)

## Database setup

The default configuration uses a persistent H2 file database at `./data/peer-tutoring-exchange`
and Hibernate `ddl-auto=update`. Records survive application restarts. Run:

```sh
mvn spring-boot:run
```

For PostgreSQL, create a database and user, then uncomment/set the PostgreSQL properties in
`src/main/resources/application.properties`. Keep the H2 properties and the PostgreSQL properties
from conflicting: remove or comment the H2 `spring.datasource.*` properties when enabling PostgreSQL.

The application listens on `http://localhost:8080` by default.

## DTO decisions

Create, replace, patch, and response DTOs are separate records for both entities. Replace requests
represent the full editable state. Patch fields are optional: omitted or explicit `null` fields are
not changed. An empty list in a patch clears tags. Explicit `null` cannot distinguish omitted JSON
fields in the record DTO design, so both are treated as "not supplied" and preserve the value.
Create/replace require nonblank text, nonblank tags, and an existing owner for listings.

## Endpoint examples

Create a profile:

```sh
curl -i -X POST http://localhost:8080/api/profiles \
  -H 'Content-Type: application/json' \
  -d '{"name":"Asha Rao","email":"asha@example.test","bio":"Teaches Java to beginners","subjectTags":["java"]}'
```

Create a listing (use the returned profile `id`):

```sh
curl -i -X POST http://localhost:8080/api/listings \
  -H 'Content-Type: application/json' \
  -d '{"title":"Java collections practice","description":"Beginner exercises on lists and maps","topicTags":["collections"],"ownerId":1}'
```

Common lookups:

```sh
curl http://localhost:8080/api/profiles/search?tag=JAVA
curl http://localhost:8080/api/listings/search?tag=Collections
curl http://localhost:8080/api/listings/by-owner/1
curl http://localhost:8080/api/profiles
curl http://localhost:8080/api/listings
```

Replace:

```sh
curl -i -X PUT http://localhost:8080/api/profiles/1 \
  -H 'Content-Type: application/json' \
  -d '{"name":"Asha Rao","email":"asha@example.test","bio":"Updated bio","subjectTags":["java","spring"]}'
```

Patch one field (other fields remain unchanged):

```sh
curl -i -X PATCH http://localhost:8080/api/profiles/1 \
  -H 'Content-Type: application/json' \
  -d '{"bio":"Patching only this field"}'
```

## Verification checklist

- [ ] Create profile and listing; both return `201`.
- [ ] `GET /api/profiles`, `/api/listings`, and record-by-ID return DTO JSON.
- [ ] Mixed-case tag searches match complete tags.
- [ ] Unknown tags and owner-with-no-listings return `[]`.
- [ ] Missing profile/offer/owner returns `404`.
- [ ] Invalid or blank input returns `400`.
- [ ] Duplicate case-insensitive contact email returns `409`.
- [ ] PUT replaces full state; PATCH preserves fields not supplied.
- [ ] Restart the application and verify H2 records remain.

A Postman-compatible collection is provided in `postman_collection.json`.
