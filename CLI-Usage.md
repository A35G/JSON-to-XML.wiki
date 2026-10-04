# CLI Usage

The package also ships a small command-line tool, `bin/json-to-xml`, for quick conversions without writing any PHP. *(Introduced in 1.1.0.)*

```bash
# JSON -> XML, reading from a file and writing to another file
vendor/bin/json-to-xml to-xml --input=data.json --output=data.xml --root=root --item=entry

# XML -> JSON, reading from STDIN and writing to STDOUT
cat data.xml | vendor/bin/json-to-xml to-json --force-array=Note
```

> If you installed the package as a dependency via Composer, the executable lives at `vendor/bin/json-to-xml`. Versions prior to **1.3.1** had a bug where this path failed to find Composer's autoloader outside of a direct repository checkout, failing with `Failed opening required .../vendor/autoload.php`. Make sure you're on 1.3.1 or later.

## Options

| Option | Applies to | Description |
| --- | --- | --- |
| `--input=FILE` | both | Read input from `FILE` instead of STDIN |
| `--output=FILE` | both | Write output to `FILE` instead of STDOUT |
| `--root=NAME` | `to-xml` | Root element name (default `data`) |
| `--item=NAME` | `to-xml` | Node name used for numeric/list items (default `item`) |
| `--no-cdata` | `to-xml` | Disable automatic CDATA wrapping |
| `--stylesheet=URL` | `to-xml` | Associate an XSLT or CSS stylesheet via an `<?xml-stylesheet?>` processing instruction *(since 1.2.0)* |
| `--stylesheet-type=TYPE` | `to-xml` | MIME type of the stylesheet (e.g. `text/xsl`, `text/css`), used together with `--stylesheet` *(since 1.2.0)* |
| `--force-array=Tag1,Tag2` | `to-json` | Tags always represented as JSON arrays |

Example using a stylesheet:

```bash
vendor/bin/json-to-xml to-xml --stylesheet=style.xsl --stylesheet-type=text/xsl --input=data.json
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Invalid usage / unknown command |
| `2` | I/O error |
| `3` | Invalid JSON/XML input |
| `4` | Internal conversion error |

These map to the same exception types used by the PHP API — see [[Security-and-Error-Handling]].

---
⬅️ Previous page: [[Basic-Usage]] · ➡️ Next page: [[Conventions]]
