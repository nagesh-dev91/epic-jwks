# Epic JWKS

Public JSON Web Key Sets for my Epic **Backend Systems** app. These files contain **public keys only** and are safe to publish. Private keys are never stored here.

| Environment | JWK Set URL | Used by |
|---|---|---|
| Non-production | `https://<your-github-username>.github.io/epic-jwks/nonprod-jwks.json` | Epic on FHIR (fhir.epic.com) sandbox app |
| Production | _not set up_ | - |

Non-production key id (`kid`): `aduXGclbRgOzHgk_MF8FHtNcqGYVzunqPS5zFZo-gZc`

## Notes
- Requirements (Epic OAuth 2.0 Specification): HTTPS, publicly accessible, no authentication, stable URL, responsive.
- Production must use a **different** key pair and a **different** JWK Set URL.
- Key rotation: add the new key to `keys[]` next to the old one, switch signing to the new key, wait 5 minutes, then remove the old key.