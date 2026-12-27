This folder contains graphQL layer

**Each mutation must have its own error class.** Never reuse error classes between mutations.
Each mutation gets a dedicated error type so clients can handle errors specifically and new error codes can be added without affecting other mutations.

**Always tag new mutations and fields with `ADDED_IN_{VERSION}`.** Check the latest git tag to determine the current version.
Every new type, field, mutation, and input must include the version annotation in its description so the API changelog is generated correctly.

**Limit input list sizes to a maximum of 100 per call (unless specified otherwise).** Unbounded lists in mutation inputs can lead to OOM errors, timeouts, and expensive queries.
Apply the same limit pattern used in queries (max 100 items) and document the limit in the field description.

**Register query cost multipliers for limited/paginated fields.** When adding a new field with a `limit` argument, update `saleor/graphql/query_cost_map.py` so the `limit` value is used as a cost multiplier. This prevents expensive queries from bypassing rate limiting.


**Use `Meta.permissions` rather than manual permission checks in `perform_mutation`.** The `BaseMutation.mutate` method already calls `check_permissions` using the permissions declared in `Meta`.
Adding manual permission checks in `perform_mutation` is redundant and can diverge from the declared permissions.

**Return the created or mutated object from mutations.** Callers may need the created object's ID or fields immediately after the mutation. Always include the result object in the mutation response type.

**Use dataloader pattern when resolving fields**

```python
@staticmethod
def resolve_parent(root: models.Category, info):
    if root.parent_id:
        return CategoryByIdLoader(info.context).load(root.parent_id)
    return None
```

**Regenerate graphql schema** when graphql types changes, run `python manage.py graphql_schema --schema saleor/graphql/schema.graphql` to regenerate schema

**Ensure you use existing scalars**

**Write exhaustive GraphQL descriptions on fields, including limits and behavior**

**Do not rely on `default_value` for optional list inputs.** In the graphene version used here `default_value` is passed to the resolver as a literal, not a factory — `default_value=[]` shares one mutable list instance across all requests, and `default_value=list` passes the `list` class itself (not an empty list). Prefer `required=False` without a default and normalize the absent/`None` case in the resolver (e.g. `lines = data.pop("lines", None) or []`).

# Input validation

For complex input shapes prefer using Pydantic model. Ensure Pydantic errors are mapped to Django ValidationError using `pydantic_to_validation_error` from `saleor/graphql/error.py`:

```python
try:
    validated = MyValidatedInput(**input_data)
except PydanticValidationError as exc:
    raise pydantic_to_validation_error(
        exc, error_code=MyErrorCodeEnum.INVALID.value
    ) from exc
```

# Adding new filter

- Create new DB index on django model for each filtered field (add index concurrently)

Example migration:

```python
import django.contrib.postgres.indexes
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations
class Migration(migrations.Migration):
    atomic = False
    dependencies = [
        (“account”, “0095_repopulate_user_number_of_orders”),
    ]
    operations = [
        AddIndexConcurrently(
            model_name=“transactionitem”,
            index=django.contrib.postgres.indexes.BTreeIndex(
                fields=[“psp_reference”], name=“psp_reference_idx”
            ),
        ),
    ]
```

<!-- SYNEXIA-LDD-INHERIT-1 -->
## Log-Driven Scaffolding Development (LDD)

Apply the [repository LDD rule](../../AGENTS.md) to code, tests and documentation in this scope. Start with a chat request or TODO. Trace contracts, imports, callers and callees down to each atom. Log redacted observations on entry, return and failure. Use MOP, M3 and CPULLM on CPU to review gaps. Keep unfinished stubs isolated and preserve working behavior. Verify affected callers and each parent on the way up. A log or summary alone cannot pass a gate. Keep stricter local rules in force.

<!-- MOP-RDE-1 -->
## MOP-RDE-1 · Recursive design and verification

For each work item, including repairs, proposals, documentation and tests, apply these four steps at the smallest affected scope. Keep the record proportional to the change.

1. Discover the requirement, actor, nouns, verbs, constraints, source revision, open questions and acceptance conditions.
2. Structure the high-level design. Identify owners, services, interfaces, trust boundaries and affected callers.
3. Realize the detailed design. Check existing libraries, donors and recipes before adding code. Record the selected stack, middleware, algorithm, provenance, license and compatibility gaps. Preserve existing contracts.
4. Validate with positive and negative cases. Trace intent down to the changed unit and evidence back to its consumers. Record diff, lint, compile, tests and runtime results separately. Distinguish PASS, FAIL, HOLD, NOT_RUN and NOT_COVERED. Treat summaries and model suggestions as candidates.

Turn each unresolved, contradicted or withdrawn FAQ into a source-linked requirement for the next pass. Recheck affected dependents until no new questions arise. A stable list can still have open work. Respect stricter local rules, privacy, licensing and approval requirements. This guidance grants no access or release authority.
<!-- /MOP-RDE-1 -->
