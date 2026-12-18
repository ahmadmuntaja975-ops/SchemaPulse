# SchemaPulse

Infer a tabular schema and flag mixed types or missing fields.

## Usage

Python 3.11+ · Standard library only · Runs offline

```sh
python main.py
python main.py --test
python main.py --example > input.json
python main.py input.json
```

Use an array of JSON records. Explicit null values and absent fields both count as missing.

## Example input

```json
{
  "rows": [
    {
      "id": 1,
      "city": "Lahore"
    },
    {
      "id": "2"
    }
  ]
}
```

## Example result

```json
{
  "city": {
    "types": {
      "str": 1
    },
    "mixed": false,
    "missing": 1
  },
  "id": {
    "types": {
      "int": 1,
      "str": 1
    },
    "mixed": true,
    "missing": 0
  }
}
```

## Reference check

The built-in test evaluates `output["id"]["mixed"] and output["city"]["missing"] == 1` on the example result. Edit the input file to try your own data. Intended for small, well-formed inputs.

[Source and tests](main.py) · Developed with AI assistance.

## Offline report

[View the sample input and output](https://ahmadmuntaja975-ops.github.io/My-Portofolio/#work-SchemaPulse)

Run `python main.py --report report.html` for the built-in example or `python main.py input.json --report custom.html` for your data. Open the new file in a browser. Existing files are protected from overwrites.

**Missing values by field**. Bar length represents absolute magnitude. Negative values use orange. Expand the results panel to inspect the JSON. The report contains your results, so review it before sharing.
