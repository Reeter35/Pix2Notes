# Pix2Notes — Plan 1 : Backend (API + worker + pipeline)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal :** Un backend Python complet. On crée un cours, on importe ses pages, on lance le traitement (préparation, lecture, assemblage, figures, vérification des faits), on enregistre les décisions de l'utilisateur et on télécharge l'export `.zip` et le PDF, le tout par HTTP.

**Architecture :** FastAPI expose l'API. Un worker arq exécute le pipeline étape par étape et enregistre chaque résultat dans PostgreSQL, ce qui permet de reprendre après un redémarrage. Chaque étape est un module pur, testé isolément, avec de faux clients pour les API externes. L'accès aux modèles passe par des interfaces (`VisionModel` / `TextModel`). Elles ont deux implémentations, l'API Claude et un client compatible OpenAI pour les modèles locaux (Ollama, vLLM, llama.cpp), choisies par usage grâce à un routeur. La lecture est hybride : un moteur local (PaddleOCR) traite les pages dactylographiées, et le modèle de vision seulement les pages manuscrites ou mixtes.

**Tech Stack :** Python 3.12, FastAPI, Uvicorn, SQLAlchemy 2 + Alembic, PostgreSQL 16, Redis 7 + arq, Pillow + pillow-heif, anthropic (SDK Python), openai (SDK Python, uniquement pour les serveurs locaux compatibles OpenAI), PaddleOCR (PP-OCR + PP-Structure), httpx, pydantic v2 + pydantic-settings, Pandoc + WeasyPrint (PDF), mermaid-cli (`mmdc`, Node), pytest + pytest-asyncio + respx, ruff, pip-audit.

**Spec :** `docs/superpowers/specs/2026-12-04-pix2notes-design.md`

**Plans suivants :** Plan 2, front React/Node (écran d'import, suivi, fiche annotée) ; Plan 3, chart Helm et déploiement k3s. Ils consomment l'API définie à la tâche 12.

## Global Constraints

- Python ≥ 3.12. Code dans `backend/pix2notes/`, tests dans `backend/tests/` (miroir des modules).
- PEP 8 vérifié par `ruff check` et `ruff format --check`. Chaque fonction publique a une docstring **en français** qui explique l'algorithme (règle de `CLAUDE.md`). Identifiants en anglais, explicites.
- TDD : aucun code de production sans test qui échoue d'abord.
- **Aucun test unitaire n'appelle le réseau.** Claude, Wikipedia, OpenAlex et Crossref sont simulés (faux clients ou `respx`). Les tests d'intégration PostgreSQL et Redis sont marqués `@pytest.mark.integration` et lancés par `make test-integration`.
- Redimensionnement : côté le plus long ramené dans **[1080, 1440] px**, ratio conservé ; agrandissement à 1080 avec avertissement `upscaled=True`.
- Routage des modèles par usage (`P2N_ROUTE_<USAGE>="<fournisseur>:<modèle>"`). Valeurs par défaut :
  - `read` : `claude:claude-sonnet-5-5`
  - `read_hard` : `claude:claude-opus-5-5`
  - `figure` : `claude:claude-sonnet-5-5`
  - `facts` : `claude:claude-haiku-5-5`
  - `verdict` : `claude:claude-haiku-5-5`

  Le fournisseur `local` désigne un serveur compatible OpenAI à l'adresse `P2N_LOCAL_BASE_URL`. Identifiants Claude exacts, sans suffixe de date.
- Claude : thinking adaptatif par défaut (paramètre `thinking` omis), effort `medium`. Requêtes avec `fallbacks="default"` (beta `server-side-fallback-2026-07-01`) pour Sonnet 5.5 et Opus 5.5 ; Haiku 5.5 n'a pas de repli côté serveur. Cache sur le prompt système (`cache_control`). Un `stop_reason == "refusal"` final fait échouer l'étape avec un message explicite, sans jamais produire de contenu de remplacement.
- **Aucune recherche web par Claude.** Les sources viennent de Wikipedia, Wikidata, OpenAlex, Crossref, HAL et SearXNG (`P2N_SEARXNG_URL`).
- Lecture locale : page considérée comme dactylographiée si au moins `typed_line_ratio = 0.90` des lignes ont une confiance ≥ `typed_conf = 0.90`. Ligne < 0.90 : `incertain` ; < `illegible_conf = 0.50` : `illisible`.
- Sources autorisées : liste blanche configurable `SOURCE_DOMAINS`. Défaut : `wikipedia.org, gouv.fr, gov, europa.eu, edu, ac.uk, cnrs.fr, inserm.fr, hal.science, openalex.org, doi.org, crossref.org, persee.fr, cairn.info, britannica.com, universalis.fr`. Toute URL est revalidée par `is_allowed_source()` avant d'être enregistrée.
- Niveaux de lecture : `clair`, `incertain`, `illisible`. Verdicts des faits : `confirme`, `contredit`, `non_verifie`.
- Plafond de dépense quotidien `DAILY_BUDGET_USD` (défaut `5.0`). Une fois atteint, le pipeline se met en pause (`paused_budget`) et reprend le lendemain ou sur relance manuelle ; rien n'est perdu.
- Aucun secret dans le code : `ANTHROPIC_API_KEY` vient de l'environnement.

## Review Focus

1. **Photo de téléphone tournée ou en HEIC** : la page doit apparaître droite et lisible. Test : `test_prepare_applies_exif_rotation`, `test_prepare_accepts_heic` (tâche 2).
2. **Même photo importée deux fois** : l'utilisateur doit être prévenu, et non voir le contenu en double. Test : `test_upload_duplicate_page_returns_409` (tâche 12).
3. **Réponse du modèle invalide ou refus** : l'étape échoue de façon visible et peut être relancée ; aucun texte inventé n'apparaît. Tests : `test_read_page_invalid_output_retries_once_then_fails`, `test_read_page_refusal_fails_step` (tâche 6).
4. **Budget atteint au milieu d'un cours** : le traitement se met en pause puis reprend à la page suivante, sans relire les pages déjà lues. Test : `test_pipeline_pauses_on_budget_and_resumes` (tâche 11).
5. **URL de source qui imite un domaine autorisé** (`wikipedia.org.evil.com`, `notgouv.fr`) : elle doit être rejetée. Test : `test_is_allowed_source_rejects_lookalikes` (tâche 9).
7. **Modèle local sans vision configuré pour la lecture** : l'erreur doit apparaître au démarrage, pas en plein traitement. Test : `test_router_rejects_text_only_model_for_vision_usage` (tâche 5).
6. **Page qui commence par un nouveau titre** : la dernière phrase de la page précédente ne doit pas y être raccordée. Test : `test_assemble_does_not_join_across_heading` (tâche 7).

---

## Structure des fichiers

```
Makefile                         # lint, test, test-integration, audit, build
.pre-commit-config.yaml
backend/
  pyproject.toml
  alembic.ini, alembic/          # migrations
  pix2notes/
    config.py                    # Settings
    storage.py                   # FileStore : accès aux fichiers (volume)
    db/models.py, db/session.py  # modèle de données
    images/prepare.py            # redimensionnement, EXIF, HEIC
    review/states.py             # machine à états des passages
    llm/base.py                  # interfaces VisionModel, TextModel, Usage
    llm/claude.py                # implémentation API Claude
    llm/openai_compat.py         # modèles locaux (Ollama, vLLM, llama.cpp)
    llm/router.py                # usage -> modèle
    ocr/local.py                 # lecture locale PaddleOCR
    reading/route.py             # page dactylographiée ou manuscrite
    llm/budget.py                # suivi de dépense, plafond
    reading/schema.py            # schéma pydantic de sortie de lecture
    reading/reader.py            # lecture d'une page
    assembly/assemble.py         # fusion des pages
    figures/crop.py, figures/mermaid.py
    facts/extract.py, facts/whitelist.py, facts/sources.py, facts/verify.py
    export/markdown.py, export/pdf.py, export/bundle.py
    worker/pipeline.py           # orchestration et reprise
    worker/main.py               # WorkerSettings arq
    api/app.py, api/schemas.py
    api/routes/courses.py, pages.py, processing.py, review.py, export.py
  tests/                         # miroir de pix2notes/, + fixtures/
README.md, docs/utilisation.md
```

---

### Task 1 : Socle du projet et configuration

**Files :**
- Create : `Makefile`, `.pre-commit-config.yaml`, `backend/pyproject.toml`, `backend/pix2notes/__init__.py`, `backend/pix2notes/config.py`
- Test : `backend/tests/test_config.py`

**Interfaces :**
- Produces : `Settings` (pydantic-settings, préfixe `P2N_` sauf `ANTHROPIC_API_KEY`) avec les champs `database_url: str`, `redis_url: str`, `storage_dir: Path`, `anthropic_api_key: SecretStr | None`, `routes: dict[str, str]` (usages `read`, `read_hard`, `figure`, `facts`, `verdict` avec les valeurs par défaut des Global Constraints), `local_base_url: str | None`, `local_vision_models: list[str]` (modèles locaux déclarés capables de lire des images), `searxng_url: str | None`, `typed_line_ratio: float = 0.90`, `typed_conf: float = 0.90`, `illegible_conf: float = 0.50`, `batch_mode_default: bool = False`, `min_long_side: int = 1080`, `max_long_side: int = 1440`, `daily_budget_usd: float = 5.0`, `source_domains: list[str]`, `difficult_page_ratio: float = 0.25` ; `get_settings() -> Settings` (mis en cache).

- [ ] **Step 1 : Écrire le test qui échoue**

```python
def test_settings_defaults(monkeypatch):
    monkeypatch.setenv("P2N_DATABASE_URL", "sqlite://")
    monkeypatch.setenv("P2N_REDIS_URL", "redis://localhost")
    monkeypatch.setenv("P2N_STORAGE_DIR", "/tmp/p2n")
    s = Settings()
    assert s.routes["read"] == "claude:claude-sonnet-5-5"
    assert s.routes["read_hard"] == "claude:claude-opus-5-5"
    assert s.routes["facts"] == "claude:claude-haiku-5-5"
    assert (s.min_long_side, s.max_long_side) == (1080, 1440)
    assert s.daily_budget_usd == 5.0
    assert "wikipedia.org" in s.source_domains and "gouv.fr" in s.source_domains

def test_source_domains_from_env_csv(monkeypatch):
    ...  # P2N_SOURCE_DOMAINS="a.org,b.fr" -> ["a.org", "b.fr"]
```

- [ ] **Step 2 : Lancer, vérifier l'échec** : `cd backend && pytest tests/test_config.py -v`. Attendu : FAIL (ImportError).
- [ ] **Step 3 : Implémenter `config.py`, `pyproject.toml` (dépendances de la Tech Stack, config ruff, marqueur `integration`), `Makefile`** avec les cibles `lint` (`ruff check`, `ruff format --check`), `test` (`pytest -m "not integration"`), `test-integration`, `audit` (`pip-audit` ; plus tard `npm audit` et `trivy image`, ajoutés par les plans 2 et 3), et `.pre-commit-config.yaml` (ruff, puis pytest non-intégration).
- [ ] **Step 4 : Lancer** : `make lint test`. Attendu : PASS.
- [ ] **Step 5 : Commit** : `git commit -m "chore: socle backend, configuration, Makefile"`

### Task 2 : Préparation des images

**Files :**
- Create : `backend/pix2notes/images/prepare.py`
- Test : `backend/tests/images/test_prepare.py` (images générées en mémoire avec Pillow ; un petit fichier `tests/fixtures/sample.heic`)

**Interfaces :**
- Produces : `PreparedImage` (dataclass : `data: bytes` (PNG), `width: int`, `height: int`, `scale: float` (taille préparée / taille d'origine après rotation EXIF), `upscaled: bool`, `sha256: str` (de l'original)) ; `prepare_image(raw: bytes, min_long: int = 1080, max_long: int = 1440) -> PreparedImage` ; `load_oriented(raw: bytes) -> PIL.Image.Image` (ouverture avec HEIC et rotation EXIF, réutilisée par les tâches 8 et 10) ; `ImageError(Exception)`.

- [ ] **Step 1 : Écrire les tests qui échouent**

```python
def test_prepare_downscales_long_side_to_1440():
    p = prepare_image(make_jpeg(3000, 2000))
    assert (p.width, p.height) == (1440, 960) and not p.upscaled

def test_prepare_upscales_small_image_to_1080():
    p = prepare_image(make_jpeg(800, 600))
    assert (p.width, p.height) == (1080, 810) and p.upscaled

def test_prepare_keeps_image_within_range():
    p = prepare_image(make_jpeg(1200, 900))
    assert (p.width, p.height) == (1200, 900) and p.scale == 1.0

def test_prepare_applies_exif_rotation():
    p = prepare_image(make_jpeg(2000, 1000, exif_orientation=6))
    assert (p.width, p.height) == (720, 1440)

def test_prepare_accepts_heic():
    p = prepare_image(Path("tests/fixtures/sample.heic").read_bytes())
    assert max(p.width, p.height) in range(1080, 1441)

def test_prepare_rejects_non_image():
    with pytest.raises(ImageError):
        prepare_image(b"not an image")

def test_sha256_identifies_original_bytes():
    raw = make_jpeg(1200, 900)
    assert prepare_image(raw).sha256 == hashlib.sha256(raw).hexdigest()
```

- [ ] **Step 2 : Lancer** : `pytest tests/images -v`. Attendu : FAIL.
- [ ] **Step 3 : Implémenter `prepare_image`** : `pillow_heif.register_heif_opener()`, puis `ImageOps.exif_transpose`, conversion en RGB, redimensionnement en `Image.LANCZOS`, sortie PNG. Le côté court est arrondi avec `round()`.
- [ ] **Step 4 : Lancer** : attendu PASS.
- [ ] **Step 5 : Commit** : `feat: préparation des images (EXIF, HEIC, 1080-1440 px)`

### Task 3 : Modèle de données, sessions, stockage de fichiers

**Files :**
- Create : `backend/pix2notes/db/models.py`, `backend/pix2notes/db/session.py`, `backend/pix2notes/storage.py`, `backend/alembic/` (migration initiale générée)
- Test : `backend/tests/db/test_models.py` (SQLite en mémoire), `backend/tests/db/test_postgres.py` (`integration`), `backend/tests/test_storage.py`

**Interfaces :**
- Produces (SQLAlchemy 2, types portables : `JSON` et non `JSONB`) :
  - `Course(id: UUID, title, subject, status: str ["draft","processing","paused_budget","review","failed"], order_locked: bool, created_at)`
  - `Page(id, course_id, position: int, sha256, original_path, prepared_path, width, height, scale, upscaled: bool)`, avec une contrainte d'unicité `(course_id, position)` et `(course_id, sha256)`
  - `Block(id, course_id, page_id, position: int, kind: str ["heading","paragraph","list","formula","figure","image","table"], level: int | None, bbox: JSON [x, y, w, h] | None)`
  - `Span(id, block_id, position, text: str | None, confidence: str, proposal: str | None, state: str, user_text: str | None)`
  - `Figure(id, block_id, crop_path, mermaid: str | None, choice: str ["pending","mermaid","original"])`
  - `Fact(id, course_id, claim: str, span_ids: JSON list, verdict: str | None, found_value: str | None, decision: str ["pending","kept","corrected"], corrected_text: str | None)`
  - `Source(id, fact_id, url, title, excerpt)`
  - `StepRun(id, course_id, step: str, page_id: UUID | None, status: str ["pending","running","done","failed"], error: str | None, updated_at)`
  - `ApiUsage(id, day: date, input_tokens, output_tokens, web_searches, cost_usd: float)`
- `session.py` : `make_engine(url) -> Engine`, `session_scope(engine) -> ContextManager[Session]`.
- `storage.py` : `FileStore(root: Path)` avec `put(key: str, data: bytes) -> str`, `get(key) -> bytes`, `path(key) -> Path` et `delete(key)`. Les clés sont relatives (`courses/<id>/pages/<n>.png`), et une clé contenant `..` lève `ValueError`.

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_course_page_roundtrip`, `test_duplicate_sha_in_course_rejected` (IntegrityError), `test_page_position_unique_per_course`, `test_filestore_put_get_roundtrip`, `test_filestore_rejects_path_traversal`, et (`integration`) `test_alembic_upgrade_head_on_postgres`.
- [ ] **Step 2 : Lancer** : attendu FAIL.
- [ ] **Step 3 : Implémenter** les modèles, les sessions et `FileStore`, puis générer la migration Alembic initiale.
- [ ] **Step 4 : Lancer** `make test` (et `make test-integration` si PostgreSQL est disponible localement : `docker run -p 5432:5432 -e POSTGRES_PASSWORD=p2n postgres:16`). Attendu : PASS.
- [ ] **Step 5 : Commit** : `feat: modèle de données, migrations, stockage de fichiers`

### Task 4 : Machine à états des passages

**Files :**
- Create : `backend/pix2notes/review/states.py`
- Test : `backend/tests/review/test_states.py`

**Interfaces :**
- Produces : `initial_state(confidence: str, proposal: str | None) -> str` ; `apply_action(state: str, action: str, text: str | None = None) -> tuple[str, str | None]` (nouvel état, texte utilisateur) ; `final_text(span) -> str` (texte qui va dans la fiche) ; `InvalidTransition(Exception)`.
- États (spec §6.3) : `clair`, `corrige`, `incertain`, `valide`, `non_lu`, `complete`, `illisible`.
- Actions : `validate` (incertain → valide), `correct` (clair|incertain|valide|corrige → corrige, avec texte), `complete` (non_lu → complete, avec texte), `mark_illegible` (incertain|non_lu → illisible).

- [ ] **Step 1 : Écrire les tests qui échouent**

```python
def test_initial_states():
    assert initial_state("clair", None) == "clair"
    assert initial_state("incertain", "thylakoïdes") == "incertain"
    assert initial_state("illisible", None) == "non_lu"   # soumis à l'utilisateur

def test_validate_uncertain_keeps_proposal():
    assert apply_action("incertain", "validate") == ("valide", None)

def test_correct_clear_span_allowed():
    assert apply_action("clair", "correct", "stroma") == ("corrige", "stroma")

def test_complete_requires_text():
    with pytest.raises(InvalidTransition):
        apply_action("non_lu", "complete", None)

def test_cannot_validate_unread():
    with pytest.raises(InvalidTransition):
        apply_action("non_lu", "validate")

def test_final_text():
    # clair -> text ; valide -> proposal ; corrige/complete -> user_text ;
    # illisible et non_lu -> "[illisible]" ; incertain -> "[incertain : <proposal>]"
```

- [ ] **Step 2 : Lancer** : attendu FAIL. **Step 3 :** implémenter avec une table de transitions `dict[(state, action)] -> state`. **Step 4 :** PASS. **Step 5 : Commit** : `feat: machine à états des passages`

### Task 5 : Interfaces modèles, client Claude, client local, routeur, budget

**Files :**
- Create : `backend/pix2notes/llm/base.py`, `backend/pix2notes/llm/claude.py`, `backend/pix2notes/llm/openai_compat.py`, `backend/pix2notes/llm/router.py`, `backend/pix2notes/llm/budget.py`
- Test : `backend/tests/llm/test_claude.py` (faux client anthropic injecté), `test_openai_compat.py` (`respx` simule le serveur local), `test_router.py`, `test_budget.py`

**Interfaces :**
- `base.py` :
  - `Usage(model: str, input_tokens: int, output_tokens: int, cache_read_tokens: int = 0)`
  - `ModelRefusal(Exception)`, `InvalidModelOutput(Exception)`
  - `class VisionModel(Protocol): def read_image(self, png: bytes, prompt: str, schema: type[T], effort: str = "medium") -> tuple[T, Usage]`
  - `class TextModel(Protocol): def structured(self, prompt: str, schema: type[T], effort: str = "medium") -> tuple[T, Usage]`
  - `SearchHit(url: str, title: str, excerpt: str)`
- `claude.py` : `ClaudeModel(client: anthropic.Anthropic, model: str)` implémente les deux interfaces.
  - Image : bloc `{"type": "image", "source": {"type": "base64", "media_type": "image/png", "data": b64}}` placé avant le texte.
  - Sortie structurée : `client.beta.messages.parse(model=..., max_tokens=16000, betas=["server-side-fallback-2026-07-01"], fallbacks="default", output_config={"effort": effort}, system=[{"type": "text", "text": SYSTEM, "cache_control": {"type": "ephemeral"}}], messages=..., output_format=schema)`, puis `response.parsed_output`. Pour Haiku, utiliser `client.messages.parse`, sans `betas` ni `fallbacks`. Si la version installée du SDK refuse un paramètre, vérifier la signature dans le dépôt du SDK Python plutôt que deviner.
  - `stop_reason == "refusal"` lève `ModelRefusal` ; une sortie absente ou invalide lève `InvalidModelOutput`.
- `openai_compat.py` : `LocalModel(client: openai.OpenAI, model: str, vision: bool)`.
  - Appelle `client.chat.completions.create` avec `response_format={"type": "json_schema", "json_schema": {"name": schema.__name__, "schema": schema.model_json_schema(), "strict": True}}`. L'image est envoyée en `{"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}`.
  - La réponse est validée par `schema.model_validate_json`. Un échec lève `InvalidModelOutput`, et `read_image` lève `NotImplementedError` si `vision=False`.
  - L'usage est relevé depuis `response.usage` s'il est présent, sinon mis à 0.
- `router.py` :
  - `ModelRouter(settings, anthropic_client_factory, openai_client_factory)`
  - `vision(usage: str) -> VisionModel` et `text(usage: str) -> TextModel`
  - `validate() -> None` est appelée au démarrage de l'API et du worker. Elle lève `ConfigError` si un usage de vision (`read`, `read_hard`, `figure`) pointe vers un modèle local absent de `local_vision_models`, si une route `local:` est définie sans `local_base_url`, ou si une route `claude:` est définie sans clé API.
- `budget.py` :
  - `PRICES_USD_PER_MTOK = {"claude-opus-5-5": (4.0, 20.0), "claude-sonnet-5-5": (2.0, 10.0), "claude-haiku-5-5": (0.10, 0.50)}` ; modèles locaux : 0.
  - Mode par lots : 50 % du prix.
  - `cost_of(usage: Usage, batch: bool = False) -> float` ; un modèle Claude absent de la table lève `KeyError`, pour ne jamais compter un coût nul par erreur.
  - `BudgetGuard(session, daily_limit_usd)` avec `record(usage, batch=False) -> None` et `check() -> None`, qui lève `BudgetExceeded`.

- [ ] **Step 1 : Écrire les tests qui échouent**
  - `test_claude_read_image_sends_base64_png_and_parses`
  - `test_claude_refusal_raises_model_refusal`
  - `test_claude_missing_parsed_output_raises_invalid`
  - `test_claude_haiku_call_has_no_fallbacks`
  - `test_local_structured_parses_json_schema_response`
  - `test_local_invalid_json_raises_invalid`
  - `test_local_text_only_model_cannot_read_image`
  - `test_router_returns_configured_provider_per_usage`
  - `test_router_rejects_text_only_model_for_vision_usage`
  - `test_router_requires_local_base_url`
  - `test_cost_of_models` : Sonnet, 1 M de tokens en entrée et 1 M en sortie = 12.0 USD ; Haiku = 0.60 ; en lots, Sonnet = 6.0 ; local = 0.0
  - `test_budget_guard_raises_when_limit_reached`
  - `test_budget_resets_next_day`
- [ ] **Step 2 : FAIL. Step 3 : Implémenter. Step 4 : PASS.**
- [ ] **Step 5 : Commit** : `feat: interfaces modèles, Claude, modèles locaux, routeur, budget`

### Task 6 : Lecture d'une page

**Files :**
- Create : `backend/pix2notes/reading/schema.py`, `backend/pix2notes/reading/reader.py`, `backend/pix2notes/reading/prompts.py`
- Note : cette tâche couvre la lecture par **modèle de vision**. La lecture locale et le choix entre les deux font l'objet de la tâche 6b.
- Test : `backend/tests/reading/test_reader.py` (faux `VisionModel`)

**Interfaces :**
- `schema.py` (pydantic) :
  - `SpanOut(text: str | None, confidence: Literal["clair","incertain","illisible"], proposal: str | None)`, avec la validation suivante : `illisible` implique `text is None and proposal is None`, et `incertain` implique `proposal` non vide.
  - `BlockOut(kind: Literal[...], level: int | None, bbox: tuple[int,int,int,int] | None, spans: list[SpanOut], continues_previous: bool)`, où `continues_previous` signale que le bloc prolonge la dernière phrase ou liste de la page précédente.
  - `PageReading(blocks: list[BlockOut], visible_page_number: int | None)`
- `reader.py` :
  - `PageContext(previous_tail: str | None, current_heading: str | None)`
  - `read_page(router: ModelRouter, png: bytes, ctx: PageContext, difficult_ratio: float) -> tuple[PageReading, list[Usage]]`
- Algorithme :
  1. Premier appel avec `router.vision("read")`.
  2. Si la proportion de passages `incertain` ou `illisible` dépasse `difficult_ratio`, relecture complète avec `router.vision("read_hard")`, dont le résultat est conservé.
  3. Sur `InvalidModelOutput`, **une** nouvelle tentative, puis propagation de l'erreur.
  4. `ModelRefusal` est propagée immédiatement.
- `prompts.py` : prompt système en français. Il exige des coordonnées **en pixels de l'image envoyée** (`bbox` = x, y, largeur, hauteur), interdit de compléter ou de deviner, demande `illisible` sans proposition quand rien n'est lisible, et décrit l'usage de `continues_previous` à partir du contexte fourni. Les images font au plus 1440 px, sous la limite haute résolution (2576 px, 4784 tokens visuels) : l'API ne les redimensionne pas et les coordonnées s'appliquent directement à l'image préparée.

- [ ] **Step 1 : Écrire les tests qui échouent**
  - `test_read_page_passes_context_in_prompt` : `previous_tail` et `current_heading` figurent dans le prompt reçu par le faux modèle.
  - `test_read_page_escalates_to_hard_model_on_difficult_page` : un premier résultat avec 2 passages sur 4 incertains provoque un second appel au modèle `read_hard`, dont le résultat est renvoyé.
  - `test_read_page_no_escalation_when_clear`
  - `test_read_page_invalid_output_retries_once_then_fails` : deux `InvalidModelOutput` d'affilée lèvent l'exception, avec exactement 2 appels.
  - `test_read_page_refusal_fails_step` : `ModelRefusal` est propagée après 1 seul appel.
  - `test_span_schema_rejects_illegible_with_text`
- [ ] **Step 2 : FAIL. Step 3 : Implémenter. Step 4 : PASS.**
- [ ] **Step 5 : Commit** : `feat: lecture de page avec contexte, relecture des pages difficiles`

### Task 6b : Lecture locale et routage par page

**Files :**
- Create : `backend/pix2notes/ocr/local.py`, `backend/pix2notes/reading/route.py`
- Test : `backend/tests/ocr/test_local.py` (`integration`, PaddleOCR réel sur `tests/fixtures/typed_page.png`), `backend/tests/reading/test_route.py` (faux OCR)

**Interfaces :**
- `ocr/local.py` :
  - `OcrLine(text: str, confidence: float, bbox: tuple[int,int,int,int])`
  - `OcrRegion(kind: Literal["title","text","list","table","figure"], bbox, lines: list[OcrLine])`
  - `OcrPage(regions: list[OcrRegion])`
  - `class LocalOcr(Protocol): def read(self, png: bytes) -> OcrPage`
  - `PaddleOcr(lang: str = "fr")` implémente le protocole avec PP-Structure (mise en page) et PP-OCR (lignes). Le modèle est chargé une fois par processus worker.
- `reading/route.py` :
  - `is_typed(page: OcrPage, line_ratio: float, conf: float) -> bool`
  - `ocr_to_reading(page: OcrPage, conf: float, illegible_conf: float) -> PageReading` : `title` donne `heading` (niveau 2), `text` donne `paragraph`, `list` donne `list`, `figure` donne `figure` avec sa `bbox`, `table` donne `table`. Chaque ligne devient un passage : `clair` si sa confiance ≥ `conf`, `incertain` avec le texte lu comme proposition si elle est sous `conf`, `illisible` sans texte si elle est sous `illegible_conf`. `continues_previous` vaut `True` si la première région de texte commence par une minuscule.
  - `read_page_hybrid(ocr: LocalOcr, router: ModelRouter, png: bytes, ctx: PageContext, settings) -> tuple[PageReading, list[Usage], str]`, où la chaîne renvoyée est `"local"` ou `"vision"`. Une page tapée est convertie par `ocr_to_reading` ; les autres passent par `read_page` (tâche 6).
- Le `Page` enregistre le mode de lecture (`read_mode`), ajouté au modèle de la tâche 3 par une migration.

- [ ] **Step 1 : Écrire les tests qui échouent**
  - `test_is_typed_true_when_90_percent_lines_confident`
  - `test_is_typed_false_for_handwriting_like_confidences`
  - `test_ocr_to_reading_maps_confidence_to_states` : 0.95 donne `clair`, 0.70 donne `incertain` avec la proposition, 0.30 donne `illisible` sans texte
  - `test_ocr_to_reading_keeps_figure_bbox`
  - `test_hybrid_typed_page_makes_no_model_call`
  - `test_hybrid_handwritten_page_uses_vision_model`
  - (`integration`) `test_paddle_reads_typed_fixture` : la page de test donne `is_typed == True` et contient le titre attendu
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.**
- [ ] **Step 5 : Commit** : `feat: lecture locale PaddleOCR et routage par page`

### Task 7 : Assemblage du cours

**Files :**
- Create : `backend/pix2notes/assembly/assemble.py`
- Test : `backend/tests/assembly/test_assemble.py`

**Interfaces :**
- Produces :
  - `AssembledBlock(page_index: int, source_block_indexes: list[tuple[int, int]], block: BlockOut)` : les blocs fusionnés gardent toutes leurs origines (page, bloc).
  - `assemble(readings: list[PageReading]) -> list[AssembledBlock]`
  - `tail_text(reading: PageReading, max_chars: int = 400) -> str`
  - `last_heading(blocks: list[AssembledBlock]) -> str | None` : fournit le `PageContext` de la page suivante (tâche 11).
- Règles :
  - Un bloc de la page N+1 avec `continues_previous=True` et du **même type** que le dernier bloc de la page N (paragraphe ou liste) est fusionné : ses passages sont ajoutés à la suite.
  - Un titre (`heading`) n'est jamais fusionné.
  - Un `continues_previous=True` dont la page précédente se termine par un titre ou une figure est ignoré.
  - Les niveaux de titres sont conservés tels quels.

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_assemble_joins_split_paragraph`, `test_assemble_joins_split_list`, `test_assemble_does_not_join_across_heading`, `test_assemble_ignores_continuation_after_figure`, `test_assemble_keeps_sources_of_merged_block`, `test_tail_text_truncates_from_end`.
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: assemblage des pages en un document`

### Task 8 : Figures (découpe et Mermaid)

**Files :**
- Create : `backend/pix2notes/figures/crop.py`, `backend/pix2notes/figures/mermaid.py`
- Test : `backend/tests/figures/test_crop.py`, `backend/tests/figures/test_mermaid.py`

**Interfaces :**
- `crop_figure(original: bytes, bbox: tuple[int,int,int,int], scale: float, margin: int = 8) -> bytes` (PNG). La boîte, exprimée sur l'image préparée, est ramenée à l'original en divisant par `scale`, élargie de `margin` pixels puis bornée aux limites de l'image. L'original doit être tourné selon l'EXIF ; on réutilise pour cela la fonction de la tâche 2, exposée sous le nom `load_oriented(raw) -> Image`.
- `MermaidProposal(transposable: bool, code: str | None, reason: str | None)`
- `propose_mermaid(router: ModelRouter, crop_png: bytes) -> tuple[MermaidProposal, Usage]` utilise `router.vision("figure")` ; `transposable=False` implique `code is None`.
- `validate_mermaid(code: str) -> bool` : rend avec `mmdc` dans un dossier temporaire, avec un délai maximal de 20 s. En cas d'échec de rendu, la proposition est rejetée et seul l'original reste.

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_crop_scales_bbox_to_original`, `test_crop_clamps_to_image_bounds`, `test_propose_not_transposable_has_no_code`, `test_invalid_mermaid_proposal_is_dropped` (`validate_mermaid` simulé à `False`), et `test_validate_mermaid_real_render`, marqué `integration` et ignoré si `mmdc` est absent.
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: découpe des figures et proposition Mermaid`

### Task 9 : Vérification des faits

**Files :**
- Create : `backend/pix2notes/facts/whitelist.py`, `backend/pix2notes/facts/extract.py`, `backend/pix2notes/facts/sources.py`, `backend/pix2notes/facts/verify.py`
- Test : un fichier par module dans `backend/tests/facts/` (`respx` pour HTTP)

**Interfaces :**
- `is_allowed_source(url: str, domains: list[str]) -> bool` : le nom d'hôte (en minuscules, sans port) doit être **égal** à un domaine de la liste ou **se terminer par `"." + domaine`**. Seuls `https` et `http` sont acceptés.
- `ClaimOut(claim: str, span_refs: list[int])` et `extract_claims(router: ModelRouter, text_with_span_ids: str) -> tuple[list[ClaimOut], Usage]`, qui utilise `router.text("facts")` :
  - les affirmations vérifiables sont limitées aux dates, définitions, formules, chiffres et noms ;
  - le dédoublonnage par texte normalisé (minuscules, espaces) est fait dans le code ;
  - une affirmation qui touche un passage `incertain` ou `non_lu` est **mise de côté** et sera vérifiée après validation (`pending_review=True`).
- `sources.py`, des appels HTTP simples avec un `User-Agent` générique `Pix2Notes/0.1`. Toutes ces fonctions ont la signature `(client: httpx.Client, query: str) -> list[SearchHit]` et renvoient une liste vide en cas d'erreur réseau, sans lever d'exception :
  - `wikipedia_search` : API REST `/w/rest.php/v1/search/page`, `fr` puis `en` ;
  - `wikidata_search` : `wbsearchentities`, puis les déclarations de l'entité trouvée, résumées en extrait texte ;
  - `openalex_search`, `crossref_search` ;
  - `hal_search` : `api.archives-ouvertes.fr/search` ;
  - `searxng_search(client, base_url: str, query: str, domains: list[str])` : `GET {base_url}/search?format=json&q=<query> (site:d1 OR site:d2 …)`, où les domaines sont regroupés par paquets de 8 pour garder des requêtes courtes.
- `verify.py` :
  - `VerdictOut(verdict: Literal["confirme","contredit","non_verifie"], found_value: str | None, used_urls: list[str])`
  - `verify_claim(router: ModelRouter, http: httpx.Client, claim: str, domains: list[str], searxng_url: str | None) -> tuple[VerdictOut, list[SearchHit], list[Usage]]`, qui utilise `router.text("verdict")`
  - Algorithme :
    1. Collecter des extraits Wikipedia, Wikidata, OpenAlex, Crossref et HAL, en gardant au plus 3 extraits par source.
    2. Ne lancer `searxng_search` que si moins de 2 extraits ont été trouvés, et seulement si `searxng_url` est configurée.
    3. Demander le verdict au modèle à partir des extraits seuls.
    4. Écarter toute `used_url` qui ne passe pas `is_allowed_source`. Si plus aucune URL ne reste, le verdict devient `non_verifie`.

- [ ] **Step 1 : Écrire les tests qui échouent**
  - `test_is_allowed_source_accepts_subdomain` : `fr.wikipedia.org` et `www.education.gouv.fr` sont acceptés.
  - `test_is_allowed_source_rejects_lookalikes` : `wikipedia.org.evil.com`, `notgouv.fr`, `ftp://wikipedia.org` et `https://evil.com/?u=wikipedia.org` sont refusés.
  - `test_extract_claims_dedupes`
  - `test_claims_touching_uncertain_spans_are_deferred`
  - `test_wikipedia_search_parses_results`
  - `test_searxng_query_restricts_sites_and_filters_results`
  - `test_source_network_error_returns_empty`
  - `test_verify_contradiction_returns_found_value` : « Ingenhousz 1789 » contredit par un extrait « 1779 » donne `contredit` et `found_value="1779"`.
  - `test_verify_drops_non_whitelisted_urls`
  - `test_verify_without_sources_is_non_verifie`
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: vérification des faits avec sources en liste blanche`

### Task 10 : Export Markdown, zip et PDF

**Files :**
- Create : `backend/pix2notes/export/view.py`, `backend/pix2notes/export/markdown.py`, `backend/pix2notes/export/bundle.py`, `backend/pix2notes/export/pdf.py`, `backend/pix2notes/export/print.css`
- Test : `backend/tests/export/test_markdown.py`, `test_bundle.py`, `test_pdf.py` (`integration`)

**Interfaces :**
- `render_markdown(course: CourseView) -> str`, où `CourseView` est une vue en lecture seule construite par `export/view.py::load_course_view(session, course_id) -> CourseView`. Elle contient le titre, les blocs ordonnés avec le `final_text` de chaque passage (tâche 4), les figures avec leur choix, et les faits avec leur verdict, leur décision et leurs sources.
- Rendu :
  - Titres `#` selon `level` ; listes `-` ; formules `$…$`.
  - Figure choisie en Mermaid : bloc ```` ```mermaid ```` suivi de `[Schéma original](images/fig-<n>.png)`.
  - Figure non validée ou choisie en original : `![Figure n](images/fig-<n>.png)`.
  - Faits : note de bas de page `[^n]` après la phrase. La note contient le verdict (`✅ Confirmé`, `⚠️ Contredit — les sources indiquent : <found_value>` ou `❔ Non vérifié`), puis les liens.
  - Un fait corrigé affiche `corrected_text`, et la note le mentionne.
  - Un passage `incertain` non traité s'écrit `[incertain : <proposition>]`, un passage illisible `[illisible]`.
  - Un en-tête rappelle la date d'export et le nombre de points non traités.
- `build_bundle(view: CourseView, store: FileStore) -> bytes` : zip contenant `fiche.md`, `images/fig-<n>.png`, `annexes/pages/page-<n>.png` (originaux tournés selon l'EXIF) et `annexes/verification.md` (tableau des faits, verdicts, sources).
- `build_pdf(markdown: str, images_dir: Path) -> bytes` :
  1. Rendre chaque bloc Mermaid en SVG avec `mmdc`.
  2. Convertir avec `pandoc --from markdown --to html5 --mathml`.
  3. Produire le PDF avec WeasyPrint, en mettant en forme un CSS d'impression A4 simple (`export/print.css`).

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_markdown_headings_lists_formulas`, `test_markdown_marks_illegible_and_uncertain`, `test_markdown_contradicted_fact_footnote`, `test_markdown_corrected_fact_uses_user_text`, `test_markdown_mermaid_with_original_link`, `test_bundle_contains_expected_files`, et (`integration`) `test_pdf_is_generated_with_mermaid` (le résultat commence par `%PDF`).
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: export Markdown, archive zip et PDF`

### Task 11 : Pipeline, reprise et worker

**Files :**
- Create : `backend/pix2notes/worker/pipeline.py`, `backend/pix2notes/worker/main.py`
- Test : `backend/tests/worker/test_pipeline.py` (SQLite, faux modèles, `FileStore` dans `tmp_path`)

**Interfaces :**
- `Deps(session_factory, store: FileStore, router: ModelRouter, ocr: LocalOcr, http: httpx.Client, budget: BudgetGuard, settings: Settings)`
- `run_course(deps: Deps, course_id: UUID) -> str` (statut final) exécute dans l'ordre :
  1. `prepare` (par page)
  2. `read` (par page, **dans l'ordre**, avec `read_page_hybrid` de la tâche 6b, en passant le `PageContext` issu de `tail_text` et `last_heading` des pages déjà assemblées)
  3. `assemble`
  4. `figures` (par figure)
  5. `facts`
- Chaque unité de travail a sa ligne `StepRun` : une unité marquée `done` n'est **jamais** refaite, ce qui garantit la reprise. Avant chaque appel au modèle, on appelle `budget.check()`. Si `BudgetExceeded` est levée, le statut devient `paused_budget` et la fonction rend la main.
- Si une étape échoue, sa ligne `StepRun` passe à `failed` avec l'erreur, le cours passe à `failed`, et une relance repart de cette étape.
- Une fois toutes les étapes faites, le statut devient `review`.
- `verify_deferred_facts(deps, course_id) -> None` est appelée par l'API après chaque action sur un passage. Elle vérifie les faits mis de côté dont tous les passages sont désormais traités, et **revérifie** les faits dont un passage vient d'être corrigé par l'utilisateur (`state == "corrige"`) : le verdict précédent et ses sources sont remplacés.
- `main.py` : `WorkerSettings` arq, avec `functions=[process_course]`, `max_jobs=1` et un `job_timeout` de 3600 s. Une tâche cron quotidienne relance les cours en `paused_budget`.

- [ ] **Step 1 : Écrire les tests qui échouent**
  - `test_pipeline_runs_all_steps_to_review`
  - `test_pipeline_reads_pages_in_order_with_context` : le faux modèle enregistre le `PageContext` reçu, et la page 2 reçoit la fin de la page 1.
  - `test_pipeline_resume_skips_done_steps` : après une simulation de plantage en page 3, la relance ne lit que les pages 3 et suivantes.
  - `test_pipeline_pauses_on_budget_and_resumes` : le budget est atteint après la page 2, le statut devient `paused_budget`, puis la reprise avec un budget remis à zéro lit les pages 3 et suivantes seulement.
  - `test_pipeline_failed_step_sets_course_failed`
  - `test_deferred_fact_verified_after_span_validation`
  - `test_fact_reverified_after_user_corrects_its_span`
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: pipeline avec reprise, worker arq`

### Task 12 : API HTTP

**Files :**
- Create : `backend/pix2notes/api/app.py`, `backend/pix2notes/api/schemas.py`, `backend/pix2notes/api/routes/{courses,pages,processing,review,export}.py`
- Test : `backend/tests/api/test_*.py` (`TestClient` de FastAPI, SQLite, `FileStore` temporaire, file arq simulée)

**Interfaces (consommées par le plan 2) :**

| Méthode et chemin | Effet |
|---|---|
| `POST /api/courses` `{title, subject}` | Crée un cours en statut `draft` |
| `GET /api/courses` · `GET /api/courses/{id}` | Liste ; détail avec statut, pages et avancement des `StepRun` |
| `POST /api/courses/{id}/pages` (multipart, plusieurs fichiers) | Ajoute à la fin. Renvoie 409 avec `{"duplicate_of": position}` si le `sha256` existe déjà dans le cours, 422 si l'image est invalide |
| `PUT /api/courses/{id}/pages/order` `{page_ids: [...]}` | Réordonne. Renvoie 409 si `order_locked` |
| `DELETE /api/courses/{id}/pages/{page_id}` | Supprime. Renvoie 409 si `order_locked` |
| `GET /api/courses/{id}/pages/{page_id}/image?variant=original\|prepared` | Image de la page |
| `GET /api/courses/{id}/pages/suggested-order` | Ordre suggéré à partir de `visible_page_number` (aucun changement appliqué) |
| `POST /api/courses/{id}/process` | Verrouille l'ordre (`order_locked=True`), met en file `process_course`. Également utilisé pour relancer après un échec ou une pause |
| `POST /api/courses/{id}/duplicate` | Copie le cours et ses pages, sans résultats, ordre déverrouillé |
| `GET /api/courses/{id}/review` | Fiche à valider : blocs, passages (état, texte, proposition, bbox, page), figures, faits, plus la liste numérotée des points à traiter dans l'ordre du document |
| `POST /api/spans/{id}/action` `{action, text?}` | Applique la tâche 4. Renvoie 422 si la transition est invalide, puis déclenche `verify_deferred_facts` |
| `POST /api/figures/{id}/choice` `{choice: "mermaid"\|"original"}` | Choix de la figure |
| `POST /api/facts/{id}/decision` `{decision: "kept"\|"corrected", text?}` | Décision sur un fait |
| `GET /api/courses/{id}/export.zip` · `GET /api/courses/{id}/export.pdf` | Téléchargements |
| `GET /api/usage/today` | Dépense du jour et plafond |
| `GET /healthz` | Disponibilité |

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_create_and_list_courses`, `test_upload_pages_appends_in_order`, `test_upload_duplicate_page_returns_409`, `test_upload_invalid_image_returns_422`, `test_reorder_locked_after_process_returns_409`, `test_append_page_allowed_after_lock`, `test_process_enqueues_job`, `test_span_action_invalid_transition_422`, `test_review_lists_items_in_document_order`, `test_fact_decision_corrected_requires_text`, `test_export_zip_download`, `test_usage_today`.
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.** **Step 5 : Commit** : `feat: API HTTP du backend`

### Task 13 : Documentation et vérification de bout en bout

**Files :**
- Modify : `README.md` (structure du dépôt, prérequis, `make` cibles, lancement local avec `docker run` PostgreSQL/Redis, variables d'environnement, renvoi vers le plan 3 pour le déploiement)
- Create : `docs/utilisation.md` (parcours utilisateur, signification des états et verdicts), `backend/tests/e2e/test_end_to_end.py` (`integration`), `backend/tests/fixtures/course/` (3 photos de pages de test, dont une coupée en milieu de phrase)

- [ ] **Step 1 : Écrire le test de bout en bout** : `test_three_page_course_end_to_end`. Il crée le cours, importe les 3 pages et exécute `run_course` avec un faux modèle qui rejoue des réponses enregistrées dans `tests/fixtures/course/responses/`. Il valide ensuite un passage et choisit une figure, puis vérifie que l'export zip contient `fiche.md`, où la phrase coupée est entière et le mot illisible marqué `[illisible]`.
- [ ] **Step 2 : Lancer** : `make test-integration`. Attendu : PASS.
- [ ] **Step 3 : Écrire `README.md` et `docs/utilisation.md`.**
- [ ] **Step 4 : Lancer `make lint test audit`**. Attendu : tout PASS, et `pip-audit` sans vulnérabilité connue (sinon, mettre à jour la dépendance concernée).
- [ ] **Step 5 : Commit** : `docs: README, guide d'utilisation, test de bout en bout`

### Task 14 : Mode « par lots » (Claude, optionnel)

**Files :**
- Create : `backend/pix2notes/llm/batch.py`
- Modify : `backend/pix2notes/worker/pipeline.py`, `backend/pix2notes/db/models.py` (`Course.batch_mode: bool`, `BatchJob(id, course_id, step, provider_batch_id, status)`), `backend/pix2notes/api/routes/courses.py` (champ `batch_mode` à la création)
- Test : `backend/tests/llm/test_batch.py`, `backend/tests/worker/test_pipeline_batch.py`

**Interfaces :**
- `submit_page_reads(client, requests: list[tuple[str, dict]]) -> str` : `client.messages.batches.create(requests=[...])`, chaque requête ayant pour `custom_id` l'identifiant de la page ; renvoie l'identifiant du lot.
- `collect(client, batch_id: str) -> dict[str, Message] | None` : `None` tant que `processing_status != "ended"`. Les résultats sont indexés par `custom_id`, **jamais par position**. Un résultat `errored` ou `expired` repasse la page en lecture normale.
- Comportement du pipeline quand `batch_mode` est actif et que la route `read` pointe vers Claude : les pages manuscrites ou mixtes (celles qui iraient au modèle de vision) sont soumises en un seul lot, et le cours passe à `waiting_batch`. Une tâche cron arq interroge le lot toutes les 5 minutes, puis le pipeline reprend à l'assemblage. La relecture des pages difficiles se fait ensuite hors lot. Sans route Claude, l'option est ignorée.
- Le coût est enregistré avec `batch=True` (tâche 5).

- [ ] **Step 1 : Écrire les tests qui échouent** : `test_batch_results_mapped_by_custom_id_not_position`, `test_errored_batch_item_falls_back_to_normal_read`, `test_pipeline_batch_mode_waits_then_resumes`, `test_batch_mode_ignored_for_local_route`.
- [ ] **Step 2 à 4 : FAIL, implémenter, PASS.**
- [ ] **Step 5 : Commit** : `feat: mode par lots pour la lecture (Claude)`
