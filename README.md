# Schema Mapper examples

[Sameagol Studios](https://sameagolstudios.com/schema-mapper) · [Setup guide](https://sameagolstudios.com/schema-mapper/docs) · [Sample run](https://sameagolstudios.com/schema-mapper/demo) · [Synthetic sample ZIP](https://mcp.sameagolstudios.com/schema-mapper/demo/demo.zip)

[Studio 1.0.2 prerelease](https://github.com/SameagolStudios/schema-mapper-examples/releases/tag/v1.0.2) includes local MCP and Gemini CLI packages for Apple Silicon macOS and x86-64 Linux. Keep your existing setup until you verify the new one.

[Install for MCP or Gemini CLI](CLIENTS.md) · [Download v1.0.1](https://github.com/SameagolStudios/schema-mapper-examples/releases/tag/v1.0.1) · [Agent skill](skills/review-schema-mapping/SKILL.md)

[Map a vendor CSV without losing leading zeros or decimal precision](docs/map-vendor-csv-exact-values.md). Compare the [input](demo/fixtures/vendor.csv), [reviewed decisions](demo/fixtures/decisions.json) and [expected rows](demo/fixtures/expected.jsonl).

The first row keeps the identifier `000401` and credit limit `123456789012.123456789`. Try the [next delivery](demo/fixtures/later.csv) and the [changed columns](demo/fixtures/drift.csv) to see when the saved mapping needs review.

See the [reference client](integrations/schema-mapper/reference_client.py), [additional examples](examples/schema-mapper) and [recorded output](demo/recorded/transformed.json).

## Which email should a CSV mapping use for an invoice?

A required field called `email` can accept either of two perfectly valid addresses. Open [the two-column example](examples/schema-mapper/ambiguous.csv) and [its target schema](examples/schema-mapper/ambiguous.schema.json). The schema requires one string. It says nothing about who should receive an invoice.

From the examples repository root, run this small preview with Python 3. It shows what each proposed choice would send to the destination field. It sends no mail.

```python
import csv, json
with open("examples/schema-mapper/ambiguous.csv", newline="") as f:
    row = next(csv.DictReader(f))
for column in ("billing_email", "shipping_email"):
    print(column, json.dumps({"email": row[column]}))
```

Schema Mapper returns `review_required` on the unresolved pair. For a fictional invoice export whose owner explicitly chose `billing_email`, the reviewed mapping produces `{"email": "billing@example.invalid"}`. Choosing `shipping_email` for a separate delivery workflow produces `{"email": "shipping@example.invalid"}`. Both outputs fit the schema.

Write down the destination’s purpose and the approved source column together. If nobody can confirm the recipient, leave the mapping unresolved. For a larger example, follow [the vendor sample](https://sameagolstudios.com/schema-mapper/demo) from a proposed mapping to a reviewed output.

## Run the example locally

Use Python 3.12 in a new virtual environment. Download the [free local wheel](https://schema.contentsweep.ai/runtime/download) and verify its SHA-256 before installing. Run the following from the example repository root on macOS or Linux.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
wheel="$(mktemp -d)/contentsweep_schema_mapper-2.0.0b2.post1-py3-none-any.whl"
curl --fail --silent --show-error --location 'https://schema.contentsweep.ai/runtime/download' -o "$wheel" &&
  printf '%s  %s\n' '4ea69f778ead38b543ac4df32f4b0b8726ff3d02d47d7bfc048011babb4bd5d8' "$wheel" | shasum -a 256 -c - &&
  python -m pip install "$wheel" 'mcp==2.3.0'
```

After the checksum and installation succeed, run the client.

```sh
python demo/run.py --mode local --command "$(command -v schema-map-mcp)" --output "$(mktemp -d)"
```

Use only the supplied synthetic data. The example needs no account, upload or paid call. You can also inspect the [recorded results](demo/expected.json) without installing anything.

[View the Studio sample](https://sameagolstudios.com/schema-mapper/demo) · [Apache 2.0 license](LICENSE)

## Does CSV-to-JSON preserve the digits in a high-precision amount?

A decimal identifier and a money-like value need different treatment. The [vendor sample](https://sameagolstudios.com/schema-mapper/demo) includes an account code with leading zeros and a credit limit with nine fractional digits. Inspect the output using Python 3 from the extracted sample.

```python
from decimal import Decimal
import json
from pathlib import Path

line = Path("fixtures", "expected.jsonl").read_text().splitlines()[0]
exact = json.loads(line, parse_float=Decimal)
ordinary = json.loads(line)
print(repr(exact["customer_id"]))
print(exact["credit_limit"])
print(ordinary["credit_limit"])
```

The first field is still `'000401'`. The decimal-aware parse reads `123456789012.123456789` from the JSONL. Python’s default binary float prints `123456789012.12346`. This is a reader-side change even though both readers opened the same bytes.

Keep IDs as strings and assess the destination’s numeric precision before approving the import. If exact decimal values need to survive, test a round trip with a decimal-aware reader or agree on a string or fixed-scale representation with the destination owner. Keep the original JSONL and compare the destination result before relying on it.

[Download the CSV, reviewed mapping decisions and expected JSONL](https://sameagolstudios.com/schema-mapper/demo).

## Can a second vendor reuse the first vendor’s CSV mapping approval?

Two vendor feeds can have the same headers and different business meanings. In the [Schema Mapper example](https://sameagolstudios.com/schema-mapper/demo), an approved mapping carries a user, vendor and domain. A matching source structure is useful evidence for reuse within that scope.

Run this Python 3 check beside the extracted `expected.json`. It compares the recorded scope with a hypothetical second vendor. It reads the receipt only.

```python
import json
from pathlib import Path

mapping = json.loads(Path("expected.json").read_text())["result"]["approved_mapping"]
scope = mapping["scope"]
for candidate in (scope, dict(scope, vendor="second-vendor")):
    print(candidate["vendor"], candidate == scope)
```

The reviewed vendor matches its own scope. The second vendor does not. In a local control with the exact same CSV and approval, the transform succeeds with the recorded scope and refuses a different vendor. Ask who has authority to decide the field meanings for the second supplier. Confirm those meanings and approve its own mapping before accepting output. A saved decision for one supplier can inform that review.

[See the sample mapping and its recorded approval](https://sameagolstudios.com/schema-mapper/demo).

## Does a changed customer name need a new CSV mapping approval?

An approved mapping can still be appropriate when a value changes. Compare the two deliveries in the [Schema Mapper vendor example](https://sameagolstudios.com/schema-mapper/demo). The later file updates a name under the same header. The account code stays the same.

Run Python 3 from the extracted sample next to `expected.json`. It checks the recorded results.

```python
import json
from pathlib import Path

cases = json.loads(Path("expected.json").read_text())["result"]
original = cases["transformed"]
for name, case in (("first", original), ("later", cases["reuse"])):
    row = case["records"][0]
    same = case["receipt"]["mapping_fingerprint"] == original["receipt"]["mapping_fingerprint"]
    print(name, row["customer_id"], row["first_name"], same)
```

Expect `first 000401 Ada True` and `later 000401 Ada Updated True`. The approved mapping is reused in the same scope, and the output takes the new name from the later file. Verify the expected output and check the original identifier before writing it downstream. A renamed source column is a different case: inspect the drift result and review a new mapping before transforming that delivery.

[Try the two CSVs and see the drift control](https://sameagolstudios.com/schema-mapper/demo).
