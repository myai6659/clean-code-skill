# Config: nothing hard-coded

## What goes in config

Anything that could change without the logic changing: limits, timeouts, retry counts, page sizes, URLs, feature flags, model names, prices, thresholds, paths, schedules, user-facing copy.

What stays in code: real constants (math, protocol values), enum members, type definitions.

## Formats

YAML, JSON, or `.env` are all fine. Use what the stack already uses.

- Do not force YAML, and do not add a YAML parser to a project that has no dependencies.
- Load once at startup, validate against a schema, fail fast on missing or wrong values.
- Secrets never go in committed config. Reference them as environment variables. Commit `.env.example` with placeholders only.
- `VITE_*` and `NEXT_PUBLIC_*` values are shipped to the browser; they are not secrets.

## JSON (good default for frontend and Node)

```json
{
  "payments": {
    "retries": 3,
    "timeoutS": 10,
    "maxChargeCents": 500000,
    "providerUrl": "https://api.provider.example"
  },
  "search": {
    "pageSize": 20
  }
}
```

Keep the API key out of the file. Read it from `process.env.PAYMENTS_API_KEY` in the loader.

## .env (plus a schema)

```bash
# .env.example — commit this, never commit real secrets
PAYMENTS_RETRIES=3
PAYMENTS_TIMEOUT_S=10
PAYMENTS_PROVIDER_URL=https://api.provider.example
PAYMENTS_API_KEY=
```

The loader reads the environment (or a small JSON file of non-secrets plus env for secrets) and validates types and required keys.

## YAML (good default in Python)

```yaml
# config/base.yaml
payments:
  retries: 3            # attempts per charge before giving up
  timeout_s: 10         # provider request timeout, seconds
  max_charge_cents: 500000
  provider_url: https://api.provider.example
  api_key: ${PAYMENTS_API_KEY}   # secret: from the environment, never written here
search:
  page_size: 20
```

```yaml
# config/production.yaml (only the overrides)
payments:
  timeout_s: 5
```

## TypeScript loader (zod, if the project already uses it)

```ts
const PaymentsConfig = z.object({
  retries: z.number().int().min(0),
  timeoutS: z.number().positive(),
  providerUrl: z.string().url(),
  apiKey: z.string().min(1),
}).strict();

/** Loads and validates config once at startup. */
export function loadConfig(): AppConfig {
  const data = readAndMergeConfig(); // JSON or YAML, plus env for secrets
  return AppConfig.parse(data);
}
```

If the project has no dependencies, write a small function that checks required keys and types and throws at startup. Do not add zod only to satisfy this rule.

## Python loader (pydantic)

```python
class PaymentsConfig(BaseModel):
    """Payment settings from config."""

    model_config = ConfigDict(frozen=True, extra="forbid")

    retries: int = Field(ge=0)
    timeout_s: float = Field(gt=0)
    max_charge_cents: int = Field(gt=0)
    provider_url: HttpUrl
    api_key: SecretStr


class AppConfig(BaseModel):
    """The whole validated config."""

    model_config = ConfigDict(frozen=True, extra="forbid")

    payments: PaymentsConfig


class ConfigLoader:
    """Loads base config plus the environment's overrides, expands ${VAR}, validates once."""

    def load(self) -> AppConfig:
        data = self._merge(self._read("base"), self._read(self._environment))
        return AppConfig.model_validate(self._expand(data))
```

Load it once at startup and pass `config.payments` into the modules that need it. Nothing else reads `os.environ` or the config files.

## Other languages

- Go: YAML or JSON into a struct, `go-playground/validator` tags, or `koanf` for layering.
- Rust: `serde` into structs, `figment` or `config` crate for layering, `validator`.
- Java / Kotlin: Spring Boot `application.yaml` with `@ConfigurationProperties` + `@Validated`; Hoplite for Kotlin.
- C#: `appsettings.json` (or YAML), bound with the Options pattern + validation.

## Finding hard-coded values

Search logic files (not tests, not config) for literals: URLs (`https?://`), numbers other than 0, 1 and -1, model names, quoted file paths, durations (`sleep(`, `timeout=`), and repeated string literals. Ruff's `PLR2004` (magic values) and ESLint's `no-magic-numbers` find many of them. Run those tools only at a pinned version already in the project, or add them as a pinned devDependency first.
