# Mesures publiées

Chaque chiffre publié sur la Page LinkedIn et l'Instagram d'APIBrain, avec ses conditions et la commande pour le refaire. Les mesures sont faites avec le moteur du dépôt api-brain-officiel lancé en local, dans une copie de travail : rien n'est ajouté au dépôt du produit.

## 2026-12-15 · post 2 : 97 endpoints, 408 tests, 684 assertions, en moins de 0,2 s

- **Spécification** : description OpenAPI publique de l'API Web de Spotify, version communautaire de sonallux (`fixed-spotify-open-api.yml`, `info.version` 2026.5.31, 97 endpoints) : https://raw.githubusercontent.com/sonallux/spotify-web-api/main/fixed-spotify-open-api.yml
- **Mode** : génération sans IA (aucune consigne), le chemin local du produit.
- **Ce qui est chronométré** : `parseSwaggerFile`, puis `generateLocalCurlComponent` et `generateLocalTestComponent` pour chaque endpoint, puis `buildPostmanCollection`. Autrement dit, de la lecture du fichier à la collection Postman prête à exporter.
- **Où** : dépôt api-brain-officiel au commit e3a509e3, Node.js 22.23.5, Vitest 4.1.11 (environnement jsdom), conteneur Linux à 2 vCPU, le 13/12/2026.
- **Résultats** : 408 blocs `pm.test`, 684 `pm.expect`. Série de 40 passages : médiane 104 ms, passage le plus lent 133 ms. Trois séries de 10 passages faites avant : médianes de 110, 114 et 117 ms, et aucun passage au-delà de 157 ms.
- **Pour refaire** :

```bash
git clone https://github.com/illyece34/api-brain-officiel && cd api-brain-officiel && npm ci
mkdir -p specs && curl -sSo specs/spotify.yml https://raw.githubusercontent.com/sonallux/spotify-web-api/main/fixed-spotify-open-api.yml
curl -sSo specs/petstore3.yaml https://raw.githubusercontent.com/swagger-api/swagger-petstore/master/src/main/resources/openapi.yaml
curl -sSo specs/train-travel.yaml https://raw.githubusercontent.com/bump-sh-examples/train-travel-api/main/openapi.yaml
# copier le test ci-dessous dans src/mesures.test.ts, puis :
MESURE_SPECS_DIR=./specs MESURE_RUNS=40 npx vitest run src/mesures.test.ts
# résultats dans specs/../mesures.json
```

## 2026-12-16 · post 3 : 2, 4 puis 6 tests selon `required`

- **Spécification** : un endpoint `GET /orders/{orderId}` (OpenAPI 3.0.3) écrit pour la mesure, en trois variantes de sa réponse 200 :
  - A : sans schéma (une simple description) ;
  - B : un schéma objet avec `id` et `status` de type string et `total` de type number, sans `required` ;
  - C : le même schéma avec `required: [id, status, total]`.
- **Mode** : `generateLocalTestComponent`, sans IA, le 13/12/2026, même environnement que plus haut.
- **Résultats** : A, 2 tests (2 `pm.expect`) ; B, 4 tests (4) ; C, 6 tests (10). Le générateur ne vérifie la présence et le type d'un champ que s'il figure dans `required` (au plus 10 champs).
- **Pour refaire** : enregistrer les trois variantes sous `specs/mer/A-sans-schema.json`, `B-proprietes-typees.json` et `C-avec-required.json` (C est reproduite ci-dessous ; B est la même sans la ligne `required` ; A garde seulement `"200": { "description": "La commande" }`), copier le second test ci-dessous dans `src/mesures-mercredi.test.ts`, puis `MESURE_SPECS_DIR=./specs/mer npx vitest run src/mesures-mercredi.test.ts`.

### Variante C

```json
{
 "openapi": "3.0.3",
 "info": {
  "title": "Boutique",
  "version": "1.0.0"
 },
 "servers": [
  {
   "url": "https://api.boutique.example/v1"
  }
 ],
 "paths": {
  "/orders/{orderId}": {
   "get": {
    "operationId": "getOrder",
    "summary": "Lire une commande",
    "parameters": [
     {
      "name": "orderId",
      "in": "path",
      "required": true,
      "schema": {
       "type": "string"
      }
     }
    ],
    "responses": {
     "200": {
      "description": "La commande",
      "content": {
       "application/json": {
        "schema": {
         "type": "object",
         "required": [
          "id",
          "status",
          "total"
         ],
         "properties": {
          "id": {
           "type": "string"
          },
          "status": {
           "type": "string"
          },
          "total": {
           "type": "number"
          }
         }
        }
       }
      }
     }
    }
   }
  }
 }
}
```

### src/mesures.test.ts

```ts
// Mesures pour les posts APIBrain — copie de travail, jamais dans le dépôt du produit.
// Lancer : npx vitest run src/mesures.test.ts
import { describe, it } from 'vitest';
import { readFileSync, writeFileSync } from 'node:fs';
import { performance } from 'node:perf_hooks';
import { parseSwaggerFile, extractServerUrl } from '@/features/swagger/services/swaggerParser';
import { generateLocalCurlComponent, generateLocalTestComponent } from '@/features/generation/services/localGenerators';
import { buildPostmanCollection, type ExportItem } from '@/features/export/collectionExport';
import { runDemoPipeline } from '@/features/demo/services/demoPipeline';
import type { Configuration } from '@/features/wizard/types';

const SPECS = process.env.MESURE_SPECS_DIR ?? './specs';
const RUNS = Number(process.env.MESURE_RUNS ?? 10);

function conf(baseUrl: string): Configuration {
  return { environment: { baseUrl, variables: {} }, auth: { type: 'bearer' }, headers: [], bodyTemplate: '', preRequest: '', tests: '', overrides: {} };
}

async function generer(raw: string, name: string) {
  const t0 = performance.now();
  const spec = await parseSwaggerFile(raw, name);
  const baseUrl = extractServerUrl(raw) ?? 'https://api.example.com';
  const configuration = conf(baseUrl);
  const items: ExportItem[] = [];
  let pmTests = 0;
  let pmExpect = 0;
  for (const endpoint of spec.endpoints) {
    const c = generateLocalCurlComponent(endpoint, configuration);
    const tests = generateLocalTestComponent(endpoint).testExec.join('\n');
    pmTests += (tests.match(/pm\.test\(/g) ?? []).length;
    pmExpect += (tests.match(/pm\.expect\(|pm\.response\.to\./g) ?? []).length;
    const m = c.requestModel;
    items.push({
      method: endpoint.method, path: endpoint.path, name: endpoint.summary || `${endpoint.method} ${endpoint.path}`,
      baseUrl, curl: c.curl ?? '', tests,
      body: m?.body != null ? JSON.stringify(m.body, null, 2) : undefined,
      bodyMode: m?.bodyMode, queryParams: m?.queryParams, headers: m?.headers, pathParams: m?.pathParams,
      auth: configuration.auth, operationId: endpoint.operationId,
    });
  }
  const collection = buildPostmanCollection(items, name);
  const ms = performance.now() - t0;
  return { ms, endpoints: spec.endpoints.length, pmTests, pmExpect, bytes: JSON.stringify(collection).length, sample: items[0]?.tests };
}

const median = (a: number[]) => { const s = [...a].sort((x, y) => x - y); return s[Math.floor(s.length / 2)]; };

describe('mesures', () => {
  it('génération sans IA', async () => {
    const out: Record<string, unknown> = {};
    for (const f of ['petstore3.yaml', 'train-travel.yaml', 'spotify.yml']) {
      const raw = readFileSync(`${SPECS}/${f}`, 'utf8');
      const runs = [];
      for (let i = 0; i < RUNS; i++) runs.push(await generer(raw, f));
      const r = runs[0];
      out[f] = { endpoints: r.endpoints, pmTests: r.pmTests, pmExpect: r.pmExpect, premierMs: Math.round(runs[0].ms), medianeMs: Math.round(median(runs.map((x) => x.ms))), maxMs: Math.round(Math.max(...runs.map((x) => x.ms))), octets: r.bytes };
      writeFileSync(`${SPECS}/../sample-${f}.js`, r.sample ?? '');
    }
    // Analyse d'impact de la démo (Nimbus Commerce v1 -> v2) : chaîne complète, chronométrée.
    const demoRuns = [];
    let demo;
    for (let i = 0; i < RUNS; i++) {
      const t0 = performance.now();
      demo = await runDemoPipeline('absent du nouveau contrat');
      demoRuns.push(performance.now() - t0);
    }
    const cs = demo!.changeSet as any;
    out.demo = {
      endpointsV1: demo!.specV1.endpoints.length, endpointsV2: demo!.specV2.endpoints.length,
      assertionTotal: demo!.assertionTotal,
      impactSummary: demo!.impactSummary,
      changeSetKeys: Object.keys(cs),
      summary: cs.summary ?? null,
      endpointChanges: (cs.endpointChanges ?? []).map((e: any) => ({ key: `${e.method} ${e.path}`, type: e.changeType ?? e.type, level: e.level ?? e.severity ?? null })),
      pipelineComplet: { premierMs: Math.round(demoRuns[0]), medianeMs: Math.round(median(demoRuns)), maxMs: Math.round(Math.max(...demoRuns)) },
    };
    writeFileSync(`${SPECS}/../mesures.json`, JSON.stringify(out, null, 2));
    console.log(JSON.stringify(out, null, 2));
  }, 120_000);
});

```

### src/mesures-mercredi.test.ts

```ts
import { it } from 'vitest';
import { readFileSync, writeFileSync } from 'node:fs';
import { parseSwaggerFile } from '@/features/swagger/services/swaggerParser';
import { generateLocalTestComponent } from '@/features/generation/services/localGenerators';
const DIR = process.env.MESURE_SPECS_DIR ?? './specs/mer';
it('mercredi', async () => {
  const out: Record<string, unknown> = {};
  for (const v of ['A-sans-schema', 'B-proprietes-typees', 'C-avec-required']) {
    const raw = readFileSync(`${DIR}/${v}.json`, 'utf8');
    const spec = await parseSwaggerFile(raw, `${v}.json`);
    const tests = generateLocalTestComponent(spec.endpoints[0]).testExec.join('\n');
    writeFileSync(`${DIR}/${v}.tests.js`, tests);
    writeFileSync(`${DIR}/${v}.endpoint.json`, JSON.stringify(spec.endpoints[0], null, 1));
    out[v] = { pmTest: (tests.match(/pm\.test\(/g) ?? []).length, pmExpect: (tests.match(/pm\.expect\(/g) ?? []).length };
  }
  writeFileSync(`${DIR}/resultats.json`, JSON.stringify(out, null, 2));
});

```

## 2026-12-17 · post 4 bis : analyse d'impact de l'exemple de la démo en 1,1 ms

- **Spécification** : l'exemple de la démo, Nimbus Commerce (`src/features/demo/fixtures/ecommerceApi.ts`), 8 endpoints en v1 et 10 en v2. La collection est celle que la démo génère depuis la v1.
- **Mode** : analyse d'impact déterministe, sans IA. Ce qui est chronométré : `parseCollectionFile` (réimport de la collection), `diffCollectionVsSwagger` (comparaison à la v2), puis le croisement des assertions avec les réponses de la v2 (`computeAssertionImpactByKey`), avec le même câblage que `runDemoPipeline`.
- **Où** : même environnement que plus haut (commit e3a509e3, Node.js 22.23.5, Vitest 4.1.11, jsdom, 2 vCPU), le 13/12/2026, interface en français.
- **Résultats** : 2 changements cassants, 2 ajouts, 6 inchangés ; 5 assertions devenues fausses sur 4 endpoints, dont 4 sur des endpoints à la requête inchangée (GET /orders et GET /orders/{orderId} : total passe de number à string ; POST /products : sku retiré, 2 assertions ; POST /orders : 200 devient 201). Série de 40 passages : médiane 1,10 ms, passage le plus lent 3,89 ms.
- **Pour refaire** : copier le test ci-dessous dans `src/mesures-jeudi.test.ts`, puis `npx vitest run src/mesures-jeudi.test.ts` (résultats dans `jeudi.json`, journal des modifications compris).

### src/mesures-jeudi.test.ts

```ts
import { it } from 'vitest';
import { writeFileSync } from 'node:fs';
import { performance } from 'node:perf_hooks';
import i18n from '@/i18n';
import { runDemoPipeline } from '@/features/demo/services/demoPipeline';
import { construireLeChangelog } from '@/features/maintenance/services/changelog';
import { parseCollectionFile } from '@/features/maintenance/services/collectionParser';
import { diffCollectionVsSwagger, makeEndpointKeyResolver, anciensEndpointsDuDiff } from '@/features/maintenance/services/collectionDiff';
import { computeAssertionImpactByKey, summarizeAssertionImpact, remapInstancesForImpact } from '@/features/maintenance/services/assertionImpact';
import { parseSwaggerFile, parseSwaggerContent } from '@/features/swagger/services/swaggerParser';
import { getSuccessResponseSchema, getDeclaredSuccessCodes } from '@/features/generation/services/localGenerators';
import { buildPostmanCollection } from '@/features/export/collectionExport';
import { ecommerceSpecV2Raw, DEMO_SPEC_V2_FILE } from '@/features/demo/fixtures/ecommerceApi';
const OUT = process.env.MESURE_SORTIE ?? './jeudi.json';
const median = (a: number[]) => { const s = [...a].sort((x, y) => x - y); return s[Math.floor(s.length / 2)]; };
it('jeudi', async () => {
  await i18n.changeLanguage('fr');
  const absent = i18n.t('maintenance.reconcile.absent') as string;
  const demo = await runDemoPipeline(absent);
  const collectionJson = JSON.stringify(buildPostmanCollection(demo.exportItems, 'Nimbus Commerce API'));
  // Analyse d'impact seule : réimport de la collection, comparaison à la v2, assertions × réponses v2.
  const runs: number[] = [];
  let summary: any, impact: any, cs: any;
  for (let i = 0; i < 40; i++) {
    const t0 = performance.now();
    const parsed = await parseCollectionFile('nimbus-collection.json', collectionJson);
    cs = diffCollectionVsSwagger(parsed.items, parseSwaggerContent(ecommerceSpecV2Raw));
    const specV2 = await parseSwaggerFile(ecommerceSpecV2Raw, DEMO_SPEC_V2_FILE);
    const rs: Record<string, any> = {}, rc: Record<string, number[]> = {};
    for (const e of specV2.endpoints) { const k = `${e.method.toUpperCase()} ${e.path}`; rs[k] = getSuccessResponseSchema(e); rc[k] = getDeclaredSuccessCodes(e); }
    const resolve = makeEndpointKeyResolver(specV2.endpoints, parsed.items, anciensEndpointsDuDiff(cs));
    const inst: Record<string, any[]> = {};
    for (const it of parsed.items) { const k = resolve(it.method, it.path, it.operationId); (inst[k] ??= []).push(it); }
    impact = computeAssertionImpactByKey(remapInstancesForImpact(inst, cs.endpointChanges), rs, rc, absent);
    summary = summarizeAssertionImpact(impact);
    runs.push(performance.now() - t0);
  }
  const changelog = construireLeChangelog(cs.endpointChanges, (c, o) => i18n.t(c, o) as string, true);
  const unchanged = new Set((cs.unchangedEndpoints ?? []).map((u: any) => typeof u === 'string' ? u : `${u.method} ${u.path}`));
  writeFileSync(OUT, JSON.stringify({
    summary: cs.summary, impactSummary: summary,
    impactDetail: impact,
    unchangedEndpoints: cs.unchangedEndpoints,
    medianeMs: median(runs), maxMs: Math.max(...runs), premierMs: runs[0],
    changelog,
  }, null, 1));
});

```

## 2026-12-22 · post 2 : 13 405 puis 99 703 assertions, avec le contrôle strict du contrat

- **Spécification** : description OpenAPI de l'API REST de GitHub diffusée par Octokit, paquet npm `@octokit/openapi` 24.0.0 (publié le 05/10/2026), fichier `generated/api.github.com.json` (OpenAPI 3.0.3, 1 234 endpoints).
- **Mode** : génération sans IA (aucune consigne), de `parseSwaggerFile` à `buildPostmanCollection`, une fois avec les réglages par défaut, une fois avec `{ strict: true }` (« Contrôle strict du contrat », lot 2). Les deux modes alternent à chaque passage.
- **Où** : dépôt api-brain-officiel au commit 745876e, Node.js 22.23.5, Vitest 4.1.11 (jsdom), conteneur Linux à 2 vCPU, le 20/12/2026.
- **Résultats** : par défaut, 5 858 `pm.test` et 13 405 `pm.expect` ; avec le contrôle strict, 10 537 `pm.test` et 99 703 `pm.expect`. Contrôle strict écrit sur 929 endpoints (305 sans schéma JSON de succès), plafond (30 tests, 400 assertions) atteint sur 71. Série de 10 passages : médiane 337 ms sans, 507 ms avec ; passage le plus lent 452 ms sans, 763 ms avec.
- **Pour refaire** :

```bash
npm pack @octokit/openapi@24.0.0 && tar -xzf octokit-openapi-24.0.0.tgz package/generated/api.github.com.json
# copier src/mesures-strict-mardi.test.ts (ci-dessous), puis :
MESURE_SPEC=./package/generated/api.github.com.json MESURE_RUNS=10 MESURE_SORTIE=./mardi.json npx vitest run src/mesures-strict-mardi.test.ts
```

### src/mesures-strict-mardi.test.ts

```ts
// Mesures pour les posts APIBrain — copie de travail, jamais dans le dépôt du produit.
// Génération sans IA, de la lecture du fichier à la collection Postman, avec et sans le
// contrôle strict du contrat (lot 2, `{ strict: true }`), sur la même spécification.
// Lancer : MESURE_SPEC=… MESURE_RUNS=10 MESURE_SORTIE=./mardi.json npx vitest run src/mesures-strict-mardi.test.ts
import { it } from 'vitest';
import { readFileSync, writeFileSync } from 'node:fs';
import { performance } from 'node:perf_hooks';
import { parseSwaggerFile, extractServerUrl } from '@/features/swagger/services/swaggerParser';
import { generateLocalCurlComponent, generateLocalTestComponent } from '@/features/generation/services/localGenerators';
import { controleStrict } from '@/features/generation/services/controleStrict';
import { buildPostmanCollection, type ExportItem } from '@/features/export/collectionExport';
import type { Configuration } from '@/features/wizard/types';
import type { VerificationsDeTests } from '@/features/generation/services/verifications';

const SPEC = process.env.MESURE_SPEC!;
const RUNS = Number(process.env.MESURE_RUNS ?? 10);
const OUT = process.env.MESURE_SORTIE ?? './mardi.json';
const median = (a: number[]) => { const s = [...a].sort((x, y) => x - y); return s[Math.floor(s.length / 2)]; };
const conf = (baseUrl: string): Configuration => ({ environment: { baseUrl, variables: {} }, auth: { type: 'bearer' }, headers: [], bodyTemplate: '', preRequest: '', tests: '', overrides: {} });

async function generer(raw: string, verifications: VerificationsDeTests | null) {
  const t0 = performance.now();
  const spec = await parseSwaggerFile(raw, 'spec.json');
  const baseUrl = extractServerUrl(raw) ?? 'https://api.example.com';
  const configuration = conf(baseUrl);
  const items: ExportItem[] = [];
  let pmTests = 0, pmExpect = 0;
  const parEndpoint: Record<string, { tests: number; expects: number }> = {};
  for (const endpoint of spec.endpoints) {
    const c = generateLocalCurlComponent(endpoint, configuration);
    const tests = generateLocalTestComponent(endpoint, verifications).testExec.join('\n');
    const t = (tests.match(/pm\.test\(/g) ?? []).length;
    const x = (tests.match(/pm\.expect\(/g) ?? []).length;
    pmTests += t; pmExpect += x;
    parEndpoint[`${endpoint.method.toUpperCase()} ${endpoint.path}`] = { tests: t, expects: x };
    const m = c.requestModel;
    items.push({
      method: endpoint.method, path: endpoint.path, name: endpoint.summary || `${endpoint.method} ${endpoint.path}`,
      baseUrl, curl: c.curl ?? '', tests,
      body: m?.body != null ? JSON.stringify(m.body, null, 2) : undefined,
      bodyMode: m?.bodyMode, queryParams: m?.queryParams, headers: m?.headers, pathParams: m?.pathParams,
      auth: configuration.auth, operationId: endpoint.operationId,
    });
  }
  const collection = buildPostmanCollection(items, 'spec');
  const ms = performance.now() - t0;
  return { ms, endpoints: spec.endpoints.length, pmTests, pmExpect, octets: JSON.stringify(collection).length, parEndpoint, spec };
}

it('mardi : avec et sans contrôle strict', async () => {
  const raw = readFileSync(SPEC, 'utf8');
  const sans: Awaited<ReturnType<typeof generer>>[] = [];
  const avec: Awaited<ReturnType<typeof generer>>[] = [];
  // Alterner les deux modes : aucun ne profite seul d'un moteur JavaScript déjà chaud.
  for (let i = 0; i < RUNS; i++) { sans.push(await generer(raw, null)); avec.push(await generer(raw, { strict: true })); }
  const s = sans[0], a = avec[0];
  let avecStrict = 0, tronques = 0, sansSchema = 0;
  for (const e of a.spec.endpoints) { const c = controleStrict(e, 'fr'); if (!c) sansSchema++; else { avecStrict++; if (c.tronque) tronques++; } }
  const resume = (r: typeof sans) => ({ premierMs: r[0].ms, medianeMs: median(r.map((x) => x.ms)), maxMs: Math.max(...r.map((x) => x.ms)), runs: r.map((x) => Math.round(x.ms)) });
  const exemples: Record<string, unknown> = {};
  for (const k of (process.env.MESURE_EXEMPLES ?? '').split(',').filter(Boolean)) {
    const e = a.spec.endpoints.find((x) => `${x.method.toUpperCase()} ${x.path}` === k);
    if (e) exemples[k] = { sans: s.parEndpoint[k], avec: a.parEndpoint[k], script: generateLocalTestComponent(e, { strict: true }).testExec.join('\n') };
  }
  writeFileSync(OUT, JSON.stringify({
    endpoints: s.endpoints,
    sans: { pmTests: s.pmTests, pmExpect: s.pmExpect, octets: s.octets, ...resume(sans) },
    avec: { pmTests: a.pmTests, pmExpect: a.pmExpect, octets: a.octets, ...resume(avec) },
    controleStrict: { endpointsAvec: avecStrict, sansSchemaJson: sansSchema, plafondAtteint: tronques },
    top: Object.entries(a.parEndpoint).sort((x, y) => y[1].expects - x[1].expects).slice(0, 5),
    exemples,
  }, null, 1));
}, 900_000);
```

## 2026-12-23 · post 3 : un chemin renommé, avec et sans operationId

- **Spécification** : un endpoint `GET /users/{id}` (OpenAPI 3.0.3) écrit pour la mesure, renommé `GET /customers/{id}` en v2 ; variante A sans `operationId`, variante B avec `operationId: getCustomer` dans les deux versions.
- **Mode** : `computeDiff(v1, v2)`, la comparaison de la Maintenance quand le contrat de référence est fourni, sans IA, le 20/12/2026, même environnement que plus haut.
- **Résultats** : A, 1 supprimé (rupture, « Remove associated tests and scripts ») et 1 ajouté ; journal : « Ajouts (1) » et « Hors périmètre (conservés) : GET /users/{id} — conservé (non maintenu) ». B, 1 renommage (impact moyen), 0 rupture ; journal : « Renommages (1) ».
- **Pour refaire** : enregistrer les quatre fichiers `A1-sans-operationId-v1.json`, `A2-sans-operationId-v2.json`, `B1-avec-operationId-v1.json`, `B2-avec-operationId-v2.json` (B2 ci-dessous ; B1 est le même avec `/users/{id}` ; A1 et A2 sans la ligne `operationId`), copier le test ci-dessous dans `src/mesures-mercredi.test.ts`, puis `MESURE_SPECS_DIR=./specs/mer npx vitest run src/mesures-mercredi.test.ts`.

### Variante B2

```json
{
 "openapi": "3.0.3",
 "info": {
  "title": "Boutique",
  "version": "1.0.0"
 },
 "servers": [
  {
   "url": "https://api.boutique.example/v1"
  }
 ],
 "paths": {
  "/customers/{id}": {
   "get": {
    "summary": "Lire un client",
    "parameters": [
     {
      "name": "id",
      "in": "path",
      "required": true,
      "schema": {
       "type": "string"
      }
     }
    ],
    "responses": {
     "200": {
      "description": "Le client",
      "content": {
       "application/json": {
        "schema": {
         "type": "object",
         "required": [
          "id",
          "email"
         ],
         "properties": {
          "id": {
           "type": "string"
          },
          "email": {
           "type": "string",
           "format": "email"
          }
         }
        }
       }
      }
     },
     "404": {
      "description": "Inconnu"
     }
    },
    "operationId": "getCustomer"
   }
  }
 }
}```

### src/mesures-mercredi.test.ts

```ts
// Mesure — copie de travail. Un chemin renommé, avec et sans operationId stable.
import { it } from 'vitest';
import { readFileSync, writeFileSync } from 'node:fs';
import i18n from '@/i18n';
import { parseSwaggerFile, parseSwaggerContent } from '@/features/swagger/services/swaggerParser';
import { computeDiff } from '@/features/maintenance/services/diffEngine';
import { construireLeChangelog } from '@/features/maintenance/services/changelog';
const DIR = process.env.MESURE_SPECS_DIR!;
it('mercredi', async () => {
  await i18n.changeLanguage('fr');
  const out: Record<string, unknown> = {};
  for (const v of ['A', 'B']) {
    const n = v === 'A' ? 'sans' : 'avec';
    const r1 = readFileSync(`${DIR}/${v}1-${n}-operationId-v1.json`, 'utf8');
    const r2 = readFileSync(`${DIR}/${v}2-${n}-operationId-v2.json`, 'utf8');
    const cs: any = computeDiff(parseSwaggerContent(r1), parseSwaggerContent(r2));
    out[v] = { summary: cs.summary, changes: cs.endpointChanges.map((e: any) => ({ k: e.endpointKey, type: e.changeType, impact: e.impact, reasons: e.reasons, actions: e.recommendedActions })),
      changelog: construireLeChangelog(cs.endpointChanges, (c, o) => i18n.t(c, o) as string, true) };
  }
  writeFileSync(`${DIR}/resultats.json`, JSON.stringify(out, null, 1));
});
```
