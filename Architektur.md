

## Dokumentation

---

### Cloud-Zugriff und Software-Architektur

### 1. **Technologie- und Plattformentscheidungen**

Technologien wie React, Tailwind, NodeJs, Prisma etc. ist bereits vorgegeben (brownfield development). Plattform sind lokal in einer Testumgebung auf einem omen Laptop aufgesetzt.
Auf Wunsche des Kunden switch das Projekt von ollama auf openWebUi als ollama Wrapper der für die Authentifizierung zuständig ist. 
Architektur sollte seperat in microservices (einzelne webpages) entwickelt werden. 

### 2. **Architekturdesign und Systemstruktur**

Schichtarchitektur wird auch von dem Projekt vorgegeben, Trennung mit seperaten Modulen für Frontend (typescript, html, tailwind) und einer datenbank Schnittstelle mit TRPC routern für Datenbank Änderungen. Prisma fetching innerhalb der .tsx mithilfe von getServerSideProps. Datenbank ist ein PostgreSQL Server mit Prisma-Client für Verwaltung und Interaktion.  

### 3. **Design-Entscheidungen und Patterns**

Das Projekt folgt keinem klar definierten design-pattern für web-development (3-Schicht Architektur ?). 
Naming Conventions:

- We use package-by-feature naming for libs and directories.(übernommen)

### 4. Datenbank Architektur und Frontend Daten

Frontend Daten im Adminbereich für Ollama Konfiguration werden von Enpoints gepullt und displayed. In der lokalen Datenbank werden nur relevante Credentials für die Zuweisung der Server und die autorisierten Ollama-Modelle gespeichert. 

```sql
model OllamaCredentials {
    id           String         @id @default(uuid())
    token        String
    endpointUrl  String         @unique
    ollamaModels OllamaModels[]
}

model OllamaModels {
    id                  String            @id @default(uuid())
		name				        String
    ollamaCredentialsId String
    ollamaCredentials   OllamaCredentials @relation(fields: [ollamaCredentialsId], references: [id])
}
```

Entscheidungen für Datenbank-Strukturen und Frontend werden iterativ getroffen um sich den Sprints anzupassen. 
Grobe übersicht über das handling der Datenbankstruktur innerhalb des projekts und auf einzelnen webpages über router (siehe UML)
![image.png](Architektur%201b2c2a1e5d44808daf7ec75526260bbf/image.png)

Datenbank zugriffe geschehen für einzelne Funktionalitäten an Router Schnittstellen, sie folgen dem naming scheme: ``routername.router.ts``. Router werden in der app.ts definiert und kriegen dort einen globalen nickname. Dieser kann dann public über trpc.routername.method aufgerufen werden.
Router definieren ausserdem ihre eigenen zod.schemas für die Datenübergabe mit ``z.object("zod objekt")``, diese Schemas bestimmen dann die Daten die übergeben werden oder die der Nutzer erhält.

## 5. Technical Debt und sustainability

Es ist zu erwarten dass bei einem Neueinstieg in ein bereits existierendes Projekt (brownfield) technical debt entsteht. Um mit technical debt umzugehen haben wir definitions of done erarbeitet die sowohl code quality als auch test coverage durch jest. 
Um generelle Conde-Quality zu gewährleisten wird im Pair-Programming gearbeitet und jeder Pull request von einem unabhängigen Entwickler reviewed und approved. 

## 6. Testing

Wir benutzen Jest für javascript/typescript testing und Jenkins für automatisiertes Testing auf git mit Fokus auf Schnelligkeit und Coverage.
Tests werden für einzelne Komponenten geschrieben und folgen dem Schema: ``component.spec.tsx``und testen nur Elemente/Funktionen innerhalb des Komponenten.
Tests werden durch ``describe``-Blöcke in grobe Komponenten unterteilt und dann innerhalb der describes in ``it``-Blöcken verfeinert.
Beispiel:
```
describe("ai-configuration Components", () => {
	describe("getUpdatedCredentials", () => {
		afterEach(() => {
			jest.clearAllMocks();
		});

		it("should update credentials with new models if available", async () => {
			//inhalt...
```

Wir erwarten eine gewisse Code-Coverage (Branch, func, line) die in der Definitions of Done festgehalten sind.