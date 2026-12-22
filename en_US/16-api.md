# 16 – API

The API is **another interface** to the backend – for programs, the command line, the
scheduler, custom tools and an LLM chat. It has no users and no permission model of its
own: the one logged in is always a user, and the rights of their user group
apply ([11](11-permissions.md)). What the API does shows up in the audit log as an
action of this user.

Classes: `Camindo\Core\Api\` (directory `Core/src/Api/`).

| Class | Purpose |
|---|---|
| `ApiSession` | log in, work along, resume, log out, information |
| `Api` | find, call and describe methods |
| `ApiContext` | interface and channel of the process, check per call, conversion of errors and languages |
| `ApiMethod` | attribute that makes a method callable |
| `ApiException` | error with a machine-readable code |
| `ApiValues` | field values in neutral format |
| `SystemApi` | `system.*` |
| `DatasetApi`, `DatasetWriter` | base for the configuration tables ([below](#configuration-datasets-datasetapi)) |

The other methods live in the modules (`RecordApi`, `AreaApi`, `AreaAdminApi`,
`FieldApi`, `DocsApi`, `AuditApi`, `TrashApi`, `TemplateApi`, `StatusApi`, `LanguageApi`,
`InstanceApi`, `ConverterApi`, `SchedulerApi`) and are registered like custom methods via
`settings.php['api']` ([below](#custom-api-methods)).

## Interfaces and channels

An ***interface*** is the way a user logs in: `backend`, `cli` (command line), `php`
(PHP API). Which of them a user group may use is set by the superuser in the user group
(`group.details.interfaces`, without it only `backend`). Every session belongs to exactly
one interface ([13](13-security-authentication.md#sessions-and-cookies)).

The ***channel*** says who is working through the session. It appears in the audit log
as the origin (`AuditLog::setContext()`); the user remains the actor.

| Channel | Who |
|---|---|
| `llm` | an LLM in the backend chat, in the user's session |
| `tool` | a custom tool running from a backend request |
| `scheduler` | a scheduler task |
| `cli`, `php` | the interface itself |

## Sessions

| Method | Interface | Session |
|---|---|---|
| `login($name, $password, $maxLifetime, 'php')` | `php` | its own; with a second factor first `ApiException` `second_factor` with `uid`, then `loginCode($uid, $code, …)` |
| `runAs($admin, $channel, $maxLifetime)` | `cli` | its own, **without a password** – only with `PHP_SAPI === 'cli'`: whoever has the server's command line is trusted anyway |
| `attach($channel)` | `backend` | no new one: works along in the loaded backend session (LLM chat, custom tool) |
| `resume($sessionId, $channel)` | `cli`, `php` | resumes an existing session in another process or request |
| `logout()` | – | own session: discard working copies, delete the row; after `attach()` only end working along |
| `whoami()` | – | user, user group, interface, channel, module rights, instances with languages (codes) and read/write permission |

Own sessions (`cli`, `php`) expire after `api.max_inactive_sec` of inactivity and at the
latest at the maximum lifetime (`$maxLifetime`, capped by `api.max_lifetime`). They have
no cookie and no login device. Renewing the password and setting up TOTP only work in the
backend – until then `login()` refuses. Passkeys cannot be confirmed via the API.

With `attach()` the API sees exactly what the user sees and leaves the user's traces.
Only then are there preview links – they depend on a backend session
([14](14-security-web.md#fixed-backend-domain)).

**Hiding protected fields:** `ApiContext::maskProtected(true)` – e.g. for a language
model that should not carry the content to a provider – outputs the content of protected
fields only as a placeholder: fields of type `encrypted` as
`ApiContext::ENCRYPTED_PLACEHOLDER` (`[encrypted]`), fields with `details.personal`
(“Contains personal data”, `Field::isPersonal()`; thumbnails inherit the flag of their
upload field) as `ApiContext::PERSONAL_PLACEHOLDER` (`[personal data]`). Of a file only
the file name is replaced, size and type stay. `ApiContext::isMasked($colDef)` decides
per field, `maskedFields($areaId)` returns the protected fields of an area (name →
placeholder) for places that only know the field name. Masked are `ApiValues`
(`record.info`, results of `DatasetApi`), list columns and labels of `record.search`,
record labels (head of `record.info`, `recordRef()`, `audit.search`, `audit.history`,
`trash.list`), the full text (as soon as a protected field is in the area) and
before/after of `record.info` (tab `history`) and `audit.history`
(`AuditDiff::plainChanges()`). Only the output is masked – reading and saving work
internally with the real values, working copies stay untouched. If a placeholder comes
back as a value, `record.update`/`create`/`copy` leave the field unchanged (warning) and
`DatasetWriter` skips it as unchanged. Searching by the value of an encrypted field
(comparison via the HMAC) remains possible. `end()` switches the mask off; the assistant
of the module Ai sets it on every `attach()` – switched off only with `ai.decrypt = true`
and a local provider. `maskEncrypted()` / `masksEncrypted()` are the former names
(aliases).

## Calling

```php
use Camindo\Core\Api\{Api, ApiSession};

$app->get(ApiSession::class)->resume($sessionId);
$result = $app->get(Api::class)->call('system.whoami');

// ['ok' => true,  'data' => [...], 'warnings' => []]
// ['ok' => false, 'error' => 'invalid_param', 'message' => '…', 'errors' => [...], 'warnings' => []]
```

Before each call, `call()` checks session, loaded rights and interface
(`ApiContext::require()`) – without them `Access` would be unloaded and deny nothing.
Parameters are those of the PHP method in snake_case (`$areaId` → `area_id`); unknown,
missing or wrongly typed parameters are an error. Values are only converted without loss
(`"12"` → `12` for `int`, `"true"` → `true` for `bool`). Unexpected errors go to
`var/log/{date}_api-errors.log`; the response then only says `internal`. A transaction
left open is rolled back.

| Error code | Meaning |
|---|---|
| `not_logged_in` | no valid session, or the user group may not (or no longer) use the interface |
| `second_factor` | login still needs the code |
| `access_denied` | the user group's rights are not sufficient |
| `not_found` | object not found |
| `locked` | another user is editing the record |
| `open_in_backend` | the user still has the record open in an edit form |
| `validation` | validation failed – details in `errors` |
| `invalid_param` | unknown method or parameter |
| `personal_data` | the content is protected (encrypted or personal, `ApiContext::maskProtected()`) |
| `internal` | unexpected error |

`errors` is a list of `field`, `language` (code), `label` and `message`
(`ApiContext::errorsFromCms()` builds it from `Cms::$errors`; keys `field.{language_id}`
become field and language code).

`system.describe` returns a **JSON schema** of the parameters for each method, with
descriptions – usable as a tool definition for an LLM. The texts appear in the user's
language; `Api::describe($method, $lang)` returns them in another backend language (the
assistant uses `en_US`).

## Methods

`system.describe` returns all parameters of a method with their descriptions; this is
the overview.

| Method | Parameters (selection) | Result |
|---|---|---|
| `system.whoami` | – | user, user group, interface, channel, module rights, instances with languages |
| `system.methods`, `system.describe` | `method` | directory, JSON schema |
| `docs.search`, `docs.read` | `query`, `book`, `language`, `limit` or `page`, `anchor` | handbook sections by relevance (page, anchor, excerpt); a page or section as Markdown |
| `area.list` | `instance_id`, `types` | readable content areas with number of records and the user group's rights |
| `area.info` | `area_id` | instance, languages, default and sort field, tree, slug prefix, rights |
| `area.fields` | `area_id`, `with_meta` | input fields: type, multilingual, required, limits, options, target areas |
| `record.search` | `area_id` (one id or a list, 0 = global), `filter`, `filterop`, `filtermode`, `sort`, `order`, `skip`, `limit`, `url`, `language`, `relation` + `src_id`/`dest_id` | result list like the backend list: `columns`, `rows` (values as text), `filter_text`, `paging` (`total`, `next_skip`) |
| `record.info` | `record_id`, `tab` (`content`, `meta`, `history`, `fulltext`), `language` (code, `all`), `fields`, `truncate` | header (area, status, times, lock, `open_in_backend`, rights, languages) and the fields in neutral format; shortened texts with `truncated`, relations with `total`/`more`; `history` = the last 20 entries (more: `audit.history`) |
| `record.field_value` | `record_id`, `field`, `language`, `skip`, `limit` | full content of a field, relations page by page, embedded content (`link`) with its fields |
| `record.update` | `record_id`, `data`, `fields`, `relations`, `files`, `parent_id`, `previous_id`, `owner_id`, `unlock`, `simulate` | check out, change, check in in one step; `record_id`, `simulated`, `record` (header) |
| `record.create` | `area_id`, `data`, `relations`, `files`, `parent_id`, `previous_id`, `owner_id`, `simulate` | new record (not in dependent areas) |
| `record.copy` | `record_id`, `data`, `relations`, `files`, `simulate` | copy as in the form (files, embedded content, after the original), with changes |
| `record.move_options` | `record_id`, `target_area_id` | per source field: has content, matching target fields, preselection |
| `record.move` | `record_id`, `target_area_id`, `mapping`, `auto_map`, `unlock`, `simulate` | mapping used, `dropped` (fields whose content is discarded) |
| `record.delete` | `record_id`, `with_childs`, `unlock` | recycle bin (`deleted`) or background process (`background`) |
| `record.restore` | `record_id` | back from the recycle bin, as in the recycle bin module; unique values taken in the meantime (slug, `unique`) → validation error listing all conflicts, nothing is restored |
| `record.message` | `record_id`, `to` (id or name), `subject`, `body` | internal message, the record is linked |
| `record.preview_url` | `record_id`, `language`, `template` | preview address – only after `attach()`; with `template` (id or `area.name`) through another template, if the frontend allows it for the record (chosen on the record, default of the area or `override`) – otherwise a validation error instead of an address that answers 404 |
| `record.batch` | `area_id`, `mode` (`edit`, `move`, `delete`, `thumbnails` – only areas with a thumbnail field), scope: `ids` \| `filter`/`filterop`/`filtermode` \| `all`; `data`, `relations`, `files`, `parent_id`, `previous_id` (edit – tree fields: the records are appended to the parent record or placed after the predecessor in their current order), `target_area_id`, `mapping`, `auto_map` (move), `simulate`, `background` (`auto`, `yes`, `no`) | `total`, `done`, `failed`, `errors` per record – or `background.token`; extra right "batch processing" |
| `record.export_fields` | `area_id`, `type` (`csv`, `docx`), `mode` (DOCX: `translate`, `proofread`) | selectable field keys with preselection and subfields |
| `record.image` | `record_id`, `field` (upload or thumbnail field), `language`, `size` (100–1568) | image to look at: a fitting thumbnail (at least ¾ of the wanted size) or rendered from the original (GD, otherwise `Magick::renderPreview()`), always re-encoded without metadata as JPEG into `paths.tmp_dir` – `path`, `media_type`, `width`, `height`, `source`; never the original. With `maskProtected()` error `personal_data` for protected fields |
| `record.image_edit` | `record_id`, `field` (upload field), `language`, `rotate`, `gamma`, `crop` ({x, y, w, h} as fractions), `width`, `height`, `unlock`, `simulate` | image editing as on the info page (`ImageEditService`, the same code as the backend): from the original, thumbnails anew; locked like the edit form for the time of the call only; trial run with `after` (size) and `preview_path` (small preview in `paths.tmp_dir`); protected fields: `personal_data` |
| `record.thumbnail_crop` | `record_id`, `field` (thumbnail field), `language`, `crop` (empty = automatic), `unlock`, `simulate` | section of a thumbnail like “Define section” – only with a Magick converter with a target size |
| `record.import_prepare` | `area_id` (0 = global, superusers), `handover` (token of `RecordImport::handover()`) or `serverfile` (var/upload) | import file into an import directory: `token`, `files` – without a source the files in var/upload |
| `record.import_analyze` | `token`, `file`, `area_id`, `settings` (CSV) | without example values: CSV columns with suggestion, `rows`, `targets`; XML header, areas, records; DOCX |
| `record.import_sample` | `token`, `file`, `area_id`, `mapping` (column → target field), `rows` (at most 20) | sample rows after the mapping; with `maskProtected()` columns with a protected target field as placeholder, without target field as `[not imported]` |
| `record.import` | `token`, `file`, `area_id`, `mode`, `mapping`, `settings`, `header`, `skip`, `limit`, `source_area_id` (XML), `parent_id`, `previous_id`, `force`, `simulate`, `background` | import via `RecordImport::run()` (trial run: `analyze()`, without value checks); labels and messages masked; origin in the audit log `{channel}-import`; the import directory is removed afterwards |
| `record.import_global` | `token`, `file`, `areas`, `folder_id`, `instance_id`, `converters`, `simulate`, `background` | XML with structures like the global form – superusers |
| `record.export` | `area_id`, `type` (`csv`, `docx`, `xml`), scope `ids` or `filter` (otherwise all), `fields`, `languages` (CSV: codes; DOCX: [from, to], for proofreading the languages of the texts – empty = all), `options` (`header`, `bom`, `separator`, `enclosure`, `eol`; XML: `files`; DOCX: `mode` = `translate` (default) or `proofread` (all text fields, re-import per field and language), `split` = one record per file, `thumbnail` = name of a thumbnail field whose image identifies each record – ignored by the import), `background` | `zip`, `path`, `size`, `records`, `valid_until` – or `background.token`; rights as in the form |
| `record.exports` | – | existing export files |
| `system.processes`, `system.process`, `system.process_abort` | `token` | own background processes: `status` (`running`, `finished`, `timeout`, `failed`), `progress`, `message` |
| `area.settings`, `area.update` | `area_id`, `with_schema` or `data`, `previous_id`, `simulate` | read and change all settings of an area or folder (`values`, `schema`) – module `Area` |
| `area.create`, `area.copy`, `area.blueprints` | `data`, `blueprint`, `previous_id`, `simulate` or `area_id`, `data` or `type` | create (also from a blueprint, with its fields), copy (settings, rights, fields), blueprints of a type |
| `area.access`, `area.access_update` | `area_id`, `access` (group_id => rights), `simulate` | read and set area rights per user group |
| `field.types`, `field.info`, `field.create`, `field.update`, `field.convert` | `area_id`, `type`, `data`, `source_fields`, `remove_links`, `to_type`, `to_multilingual`, `simulate`, `name` | field types with display types and flags; read, create, change a field (like the form), convert type or multilingualism (`lossy`, `drops_counter_field`) |
| `language.*`, `status.*`, `instance.*` | `id`, `data`, `with_schema`, `simulate` | languages (list, info, create, update), status (list, create, update), instances (list, info, update) |
| `converter.*` | `processor`, `id`, `data`, `simulate` | processors (compact list, settings per processor via `processor_info`); list converters (compact: label, processor, target size), read, create, change |
| `scheduler.*` | `type`, `id`, `data`, `simulate` | read, create, change tasks (without password); `scheduler.run` starts a run (`token`) |
| `template.*` | `area_id`, `id`, `data`, `simulate` | template areas; read templates (with code and assignments `access`), create, change – trial run with `compile_errors`; `template.delete` to the trash, the trial run names the usages (`usage`: areas with role, instances, scheduled tasks, records – `Template::usage()`); `template.access` (`areas`: `area_id` → `default`/`selectable`/`override`, `standalone`, `type`) via `Template::saveAccess()`, areas not named stay |
| `audit.search` | `action`, `object_type`, `object_id`, `area_id`, `admin_id`, `origin`, `from`, `to` (Y-m-d or Y-m-d H:i, time zone of the user; `to` inclusive), `search`, `field`, `oldest_first`, `skip`, `limit` | entries without values (`fields` = changed fields), `total`, `next_skip`; for records and areas the current `state` (`active`, `trash`, `purged`) |
| `audit.history` | `object_id`, `object_type` (default `record`), `oldest_first` (default true), `skip`, `limit`, `truncate`, `verify` | complete history with before/after (`AuditDiff::plainChanges()`), also of deleted and purged records; `object.state` with `deleted_at`, `expires_at`, `restorable`, `area_in_trash`; `verify` checks the hash chain (superusers) |
| `trash.list` | `all` (superusers), `search`, `area_id`, `limit` | recycle bin like the module (roots of each delete operation): label, area, `deleted_at`, `deleted_by`, `children`, `expires_at`; deleted templates (`templates`); superusers also get deleted areas and input fields (`fields`: `field_id`, `name`, `type`, `area`, `counter_field`, `thumbnails`) |
| `trash.restore` | `table` (`record`, `template`, `area`, `field`), `id` | back from the recycle bin via `Trash::restore()` – the same path as the module, only what `trash.list` shows to the user; name and value conflicts → validation error |

**Audit log and recycle bin:** for superusers `audit.*` (module Audit, `AuditApi`)
checks the same script as the interface (`Access::script('Audit', 'index.php')`) and shows
everything including IP addresses. Everyone else sees – as in the "Changes" tab – only
entries about records in readable areas; what counts is the `area_id` of the audit row
(`AuditLog::search()` with the restrictions `object_types`/`area_ids`), so the check still
applies after deletion. `audit.history` does not load the record but reads the log
(`AuditLog::historyPage()`, only the pages of the file it needs). `trash.list`
(`TrashApi`) lists like `Trash::records()`: without superuser rights only one's own
deletions from readable areas.

The parameters of `record.search` are those of `Cms::select()` ([04](04-select-and-filter.md));
there is no `sql`, `request` or `debug`. The list returns the values in the short form of
the backend list (text in the user's locale, shortened) – `record.info` provides the
complete values in neutral format. Without `language`, the backend's language applies
(the user's preferred language version, otherwise the primary language).

Large amounts run as a ***background process*** as in the backend – from
`admin.mass_delete_threshold` (batch) or `admin.export_background_threshold` (export),
or with `background: yes`. The response then contains `background.token`;
`system.process` returns the state, and the result also arrives as an internal message.
In the audit log, a batch run carries the channel along (`llm-batch`, `scheduler-batch` …).

### Severity

Every method carries a ***severity*** (`ApiMethod::LEVEL_*`, returned as `level` by
`system.methods` and `system.describe`): how easily its effect can be undone. The
[assistant](#assistant-add-on-module-camindomodule-ai) uses it to decide whether to ask before acting.

| Level | Constant | Methods |
|---|---|---|
| 0 | `LEVEL_READ` | read, create, copy, export – all not listed |
| 1 | `LEVEL_CHANGE` | `record.update`, `record.restore`, `trash.restore`, `record.image_edit`, `record.thumbnail_crop`, `record.message`, `system.process_abort`, `scheduler.run` |
| 2 | `LEVEL_DELETE` | `record.delete`, `template.delete` (trash) |
| 3 | `LEVEL_MOVE` | `record.move` – can only be undone via a detour |
| 4 | `LEVEL_MASS` | `record.batch`, `record.import` |
| 5 | `LEVEL_ADMIN` | creating and changing in administration: `area.create/update/copy/access_update`, `field.create/update/convert`, `language.create/update`, `status.create/update`, `instance.update`, `converter.create/update`, `scheduler.create/update`, `template.create/update/access`, `record.import_global` |

### Writing

Writing methods take the same path as the edit form (`RecordService`): user group rights,
another user's edit lock (`locked`, can be overridden with `unlock` as in the form), the
user's own still open form (`open_in_backend` – the API does not discard that working
copy), validation against the field definitions, check-in in one transaction. With
`simulate`, only the checks run.

```json
{
  "record_id": 5508,
  "data":      {"title": {"en_US": "Summer sale", "de_DE": "Sommerschlussverkauf"},
                "online_at": "2026-10-01T10:00:00+02:00", "price": "19.90"},
  "relations": {"tags": {"add": [3014], "remove": [3056]}, "categories": [2681]},
  "files":     {"image": {"serverfile": "fotos/sale.jpg"},
                "pdf":   {"content": "<base64>", "filename": "flyer.pdf"},
                "old":   null}
}
```

* `data`: values in neutral format (`ApiValues::input()`), multilingual as
  `{code: value}` – only languages with write permission; a single value applies to the
  primary language. Points in time with or without offset (without: the user's time
  zone), wall time without offset, decimal point, amounts as `"19.90"`.
* `relations`: a list replaces all relations; `set`, `add`, `remove`, `order` (only
  fields with manual sorting) can be combined.
* `files`: `serverfile` (below `var/upload`), `content` (base64, at most
  `api.base64_max_bytes`), `tmpfile` (below `var/tmp`), `null` removes; multilingual
  `{code: …}`. The API deliberately does not fetch files from a URL.
* Tree and order via `parent_id` and `previous_id`, the owner via `owner_id` (right
  "change owner"). Embedded content (`link`) is changed via its own `record_id`.

## From templates and custom tools

```php
$result = $cms->api('record.search', ['area_id' => 8, 'filter' => ['status_id' => 1]]);
if ($result['ok']) foreach ($result['data']['rows'] as $row) { … }
```

`Cms::api()` uses the running API session if there is one (scheduler, CLI, PHP API).
Otherwise the call works along in the loaded backend session – channel `tool`, detached
again afterwards: a trigger template running on save in the backend thus acts as the
user who saves. Without a user session (frontend), the API answers `not_logged_in`. A
scheduler script (type `php`) takes the session from `CAMINDO_API_SESSION`
([07](07-media-processing.md#scheduler-module-scheduler)).

## Command line

```bash
php Core/cron/camindo.php api login --admin=NAME [--lifetime=SEC]    # prints session_id
export CAMINDO_API_SESSION=…                                         # or --session=…
php Core/cron/camindo.php api whoami
php Core/cron/camindo.php api methods
php Core/cron/camindo.php api describe system.describe
php Core/cron/camindo.php api call system.describe '{"method": "system.whoami"}'
php Core/cron/camindo.php api call METHOD --params-file=params.json
php Core/cron/camindo.php api logout
```

Output is JSON; the exit code is 1 if the API reports an error. The user group of the user needs
the interface "command line".

## Custom API methods

A module lists its API classes in `install/settings.php` (relative to the module
namespace) and marks the callable methods with the attribute:

```php
// Modules/Blog/install/settings.php
'api' => ['BlogApi'],
```

```php
namespace Camindo\Modules\Blog;

use Camindo\Core\Api\{ApiContext, ApiException, ApiMethod};

class BlogApi
{
    public function __construct(private Blog $blog, private ApiContext $context) {}

    /**
     * @param int $postId  id of the post
     */
    #[ApiMethod('blog.post', '#blog.api_post')]
    public function post(int $postId): array
    {
        $data = $this->blog->load($postId);
        if ($data === null) throw $this->context->exceptionFromCms(ApiException::NOT_FOUND);
        return ['post_id' => $postId, 'title' => $data['title'],
                'changed_at' => $this->context->isoTime($data['changed_at'])];
    }
}
```

The texts live in `Modules/Blog/backend/lang/{code}.ini`:

```ini
api_post     = "Read a post."
api__post_id = "Post (post_id)"
```

After changing `settings.php`: `camindo.php refresh`.

Rules:

* **No logic of its own next to the interface.** What backend and API both need belongs
  in a service class without request and output – for records `RecordService`
  ([05](05-backend-development.md#structure-of-a-module)). The API class checks
  parameters and translates results and errors.
* **Rights as in the backend** – via `Access` and the dataset classes; `Cms::select()`
  restricts queries to the user group's instances and areas anyway. Pass parameters on to
  `select()` only via a whitelist: never `sql`, `request` or `debug`.
* **Throw errors** (`ApiException`), don't return them; notes via `ApiContext::warn()`.
* **Neutral values:** integers without separators, decimals with a point, JSON as JSON,
  text as text. Points in time stored in UTC as ISO 8601 with offset in the user's time
  zone (`ApiContext::isoTime()`), wall time (`datetime`) without offset. Languages as
  codes (`de_DE`, `ApiContext::languageId()` / `languageCode()`).
* **Translatable descriptions:** the description in the attribute is a snippet
  (`'#blog.api_publish'`); the parameters are described by the snippets
  `blog.api_publish__{parameter}` or – shared by all methods of the component –
  `blog.api__{parameter}` (e.g. `api__record_id`), preferably in `backend/lang/`. If a
  snippet is missing, the `@param` line of the docblock applies; a plain text instead of
  a snippet in the attribute stays untranslated.
* **Declare the severity:** `#[ApiMethod('blog.publish', '…', write: true, level:
  ApiMethod::LEVEL_CHANGE)]`. Without it, `LEVEL_READ` applies – the assistant then runs
  the method without asking.
* **Offer a trial run:** a parameter `bool $simulate = false` (only check, change
  nothing) makes the assistant's confirmation more meaningful – it calls the method with
  `simulate` first and shows the result.
* **Respect open forms:** code that changes a record without a form checks with
  `RecordService::loadForChange()` – if the same user still has a form open (for
  example while chatting with an LLM), the API answers `open_in_backend` instead of
  discarding that working copy.

### Configuration datasets: `DatasetApi`

For tables such as language, status, instance, converter, scheduler or template there is
a base class: `Camindo\Core\Api\DatasetApi` provides list, detail, create and change
via `DatasetWriter` (a row in the trash, `deleted` = 1, counts as not found there); the
subclass defines dataset, scripts and fields and declares the
methods (the attribute carries the name):

```php
class StatusApi extends DatasetApi
{
    protected const MODULE  = 'Status';
    protected const SCRIPTS = ['list' => 'status_list.php', 'info' => 'status_info.php', 'edit' => 'status_edit.php'];
    protected const FIELDS  = ['label', 'icon', 'color_class', 'position'];

    public function __construct(Status $status, DatasetWriter $writer) { parent::__construct($status, $writer); }

    #[ApiMethod('status.create', '#status.api_create', write: true, level: ApiMethod::LEVEL_ADMIN)]
    public function create(array $data, bool $simulate = false): array { return $this->apiCreate($data, $simulate); }
}
```

* **Rights like the interface:** `DatasetWriter::requireScript()` checks the script that
  does the same task in the backend (`Access::script()`: module access, additional rights).
* **Values** in the neutral format; JSON subfields as an object (`{"details": {"width": 800}}`)
  or with a dot – they are merged with the stored JSON, an unknown subfield is rejected.
  So are fields outside `WRITABLE` – unless they carry the value they already have: the
  values from `x.info` may come back unchanged.
* **Read-only fields:** what `FIELDS` shows but cannot be written carries `readonly: true`
  in the `schema`; `CREATE_ONLY` (writable only when creating, e.g. the type of an area)
  gives `create_only: true`. `HINTS` (field => hint) explains in the error message where
  the value comes from (`field "type" is read-only here (derived from the processor) -
  omit it`); an unknown field reports `unknown field`.
* **Trial run:** `simulate` calls `Dataset::check()` ([03](03-dataset-api.md#checkarray-fields-array-data-bool)) –
  the same checks as `save()`, without writing and without `hookOnSaved()`.
* **More than `save()`:** whatever the interface does in addition belongs in a service
  both use – e.g. `AreaService` (create from blueprint, copy) or
  `SchedulerRunner::startNow()`. Answers: `items`/`values`, on request `schema` (label,
  type, required, limits, options – the instructions for an LLM).

## Assistant (add-on module `camindo/module-ai`)

The add-on module Ai is an LLM chat in the backend's side panel. The model works
through the API: every method is a ***tool*** – name with `__` instead of the dot
(`record__search`), schema and English descriptions from `Api::describe()` – called
after
`ApiSession::attach('llm')` in the user's backend session. So it sees only what the
user sees, and every change appears in the audit log under the user's name with the
origin `llm`. From level 1 on ([severity](#severity)), the assistant runs a method only
after the user has confirmed it; the confirmation shows the record (`record_id`),
before/after of the fields in `data` and – if the method has `simulate` – the result of
a trial run. If the trial run fails, the assistant does not ask: the model gets the
error as the result right away. Results of create and update calls (`id`, `simulated`,
`fields`, `values`) are passed on in short form – instead of `values` only
`stored_differently` with the values that were stored otherwise than sent. Outside the
API there are two UI tools: `ui__views` lists the
backend views the user may open (catalogs `install/views.php`,
[05](05-backend-development.md#view-catalog-installviewsphp)), `ui__open` opens one of
them – or directly a record's detail view, a filtered list or an edit form – as a layer;
the server builds the address from checked values. What cannot be done through the API
the assistant opens this way and guides the user; questions about using the system it
answers via `docs.search`/`docs.read`.

Only a basic set is loaded at the start (search, read and change records; areas and
fields; handbooks; user interface). All other methods appear with their name and the
***first sentence of their description*** in the catalog of the tool `tools__load`; the
model loads them when needed, the result refers to them (Anthropic: `defer_loading` and
`tool_reference` – the start of the request stays the same, the prompt cache holds).

For custom API methods this means: they are available to the assistant automatically –
with their (English) description as instructions. The first sentence alone must say what
the method is for; lists should be compact (like the list in the backend) and leave
details to a method of their own – every answer is sent to the model again with each
further request. A
missing or too low severity lets it act without asking. Providers, settings and
structure are described in the module's documentation.

## Limits

* Frontend requests do not load the backend snippets; messages from backend snippets
  appear there as keys.
* Without a session there is no API – not even in trigger templates triggered by a
  frontend user (`CMS:USER_INPUT`).
