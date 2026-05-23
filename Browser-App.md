# Browser App

ASN.1 Definition Sifter includes a standalone browser viewer for exercising the resolver without embedding it into another PkiStudio surface.

Hosted viewer:

```text
https://pkistudio.github.io/asn1defsifter/
```

Local viewer:

```sh
npm run dev -- --port 5173 --strictPort
```

Then open:

```text
http://localhost:5173/
```

## Layout

The app has four main work areas:

- Embedded editable PkiStudioJS viewer.
- Candidate tree pane.
- Selected candidate details pane.
- API log pane.

Splitters between the viewer and candidates pane, above selected details, and above the API log let users resize the workspace.

## Loading and Editing Input

Use the embedded PkiStudioJS viewer's `Load` menu to load data. The resolver watches the viewer document and refreshes candidates after load or edit actions.

Supported viewer workflows include:

- loading ASN.1 data from file or clipboard,
- editing nodes through the PkiStudioJS context menus,
- inserting, adding, or deleting supported nodes,
- sending selected DER to a standalone editable PkiStudioJS viewer tab.

When the viewer closes, the candidate tree and selected details are cleared.

## Candidate Tree

The candidate tree shows root and subtree candidate reports. Items expose:

- candidate type and module names,
- score and confidence,
- root or subtree context,
- hex-only entries for terminal byte values with no ASN.1 candidates.

Terminal `BIT STRING` or `OCTET STRING` values that do not have ASN.1 candidates remain inspectable as raw hex instead of being mislabeled.

## Selected Candidate Details

Selecting a candidate shows:

- score and confidence,
- evidence,
- diagnostics,
- ambiguities,
- matched paths,
- selected bytes.

The `Copy` action writes formatted JSON for the selected item, including candidates, evidence, diagnostics, matched paths, and selected bytes.

## API Log

The API log records high-level parse and report operations, viewer edit actions, and one line per root candidate.

Candidate log rows include type name, score, confidence, evidence counts, diagnostic counts, ambiguity counts, matched-path counts, and representative messages.

## Styling

The viewer follows the PkiStudio family style:

- translucent shell surfaces,
- light and dark themes,
- quiet embedded viewer and candidate frames,
- opaque node context menus for readability,
- compact selected-candidate sections that avoid wrapping non-byte content.