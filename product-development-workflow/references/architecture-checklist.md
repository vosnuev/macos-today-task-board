# Architecture checklist

Before implementation, confirm:

- The diagram uses the correct Archify type and a stable title.
- Primary components are semantic: frontend, backend, database, cloud, security, messagebus, or external.
- The main user/data path is obvious and has no unrelated crossings.
- External services and trust/security boundaries are visible when relevant.
- Every important connection says what crosses the boundary: action, protocol, event, or direction.
- Unknown infrastructure is marked as an assumption instead of being invented.
- The candidate passes `archify validate` with the requested quality profile.
- The final HTML is produced with `archify deliver`; run `visual-check` only when a visual artifact is being handed off.
- If the architecture changes during implementation, update and revalidate the diagram before claiming completion.
