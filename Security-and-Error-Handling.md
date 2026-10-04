# Security and Error Handling

## XXE and entity-expansion protection

When reading XML from untrusted sources (user uploads, external calls, etc.), the library is already protected on two levels:

- Parsing uses `LIBXML_NONET`, which prevents the parser from resolving external entities over the network.
- *(Since 1.3.0)* Documents that reference an entity declared in the DOCTYPE are rejected outright with an `InvalidArgumentException`, both in attribute values and in element content. This closes a resource-exhaustion vector (entity-expansion / "Billion Laughs"-style attacks) where expanding such a reference could previously take several seconds of CPU time on a crafted document of just a few hundred KB — `LIBXML_NONET` alone did not prevent this. Predefined entities (`&amp;`, `&lt;`, `&gt;`, `&apos;`, `&quot;`) and numeric character references are unaffected and continue to work normally.

No extra configuration is needed for either protection — they are always active.

## Error handling

Both classes throw clear exceptions instead of failing silently:

| Situation | Exception |
|---|---|
| Invalid or empty JSON | `InvalidArgumentException` |
| Invalid or empty XML | `InvalidArgumentException` |
| An attribute (`@key`) has an array as its value | `InvalidArgumentException` |
| A value contains characters not allowed in XML 1.0 (control characters other than tab, LF, CR) *(since 1.3.0)* | `InvalidArgumentException` |
| An XML document references an entity declared in its own DOCTYPE *(since 1.3.0)* | `InvalidArgumentException` |
| Failed file write | `RuntimeException` |
| Temp directory not writable at the time of use | `RuntimeException` |

Tip: always wrap calls in a `try/catch` when the incoming JSON or XML is not generated internally by your application.

```php
try {
    $xml = $converter->jsonToXmlString($externalJson);
} catch (\InvalidArgumentException $e) {
    // log it, or return a controlled error to the user
}
```

## "Difficult" tag names

JSON keys that aren't valid XML tag names are automatically sanitized, so you don't need to worry about it upstream:

- disallowed characters are replaced with `_`
- a tag cannot start with a digit, a dot, or a hyphen → an `n_` prefix is added
- a tag cannot start with `xml` (reserved) → a `_` prefix is added

Example: the key `"1field"` becomes the tag `<n_1field>`.

## Known limits

The library's threat model is deliberately scoped. It does **not**:

- enforce its own size or time limits beyond the entity-expansion protection described above — a very large (but otherwise well-formed) document is bounded only by PHP's and the bundled libxml2 version's own limits, not by anything this library adds on top;
- validate file paths passed to file-based methods (`jsonToXmlFile()`, `xmlFileToJsonFile()`, or the CLI's `--input`/`--output`) — sanitize these yourself if they can come from user input;
- preserve XML namespaces — see [[Round-Trip-and-Limitations]].

See `SECURITY.md` in the repository for the full, up-to-date security model and how to report a vulnerability.

---
⬅️ Previous page: [[Round-Trip-and-Limitations]] · ➡️ Next page: [[Checklist-and-Further-Reading]]
