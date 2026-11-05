# Changelog

All notable changes to this project are documented in this file.
Releases are tagged with the Keycloak version they are built against.

## [Unreleased]

### Changed
- The deployable JAR is now `target/l9g-conditional-ldap-mapper-keycloak.jar`.
  The main artifact `target/l9g-conditional-ldap-mapper.jar` stays unshaded
  (`shadedArtifactAttached`), which resolves the NetBeans "main artifact is
  processed through maven-shade-plugin" warning. Deploy scripts and README updated.
- maven-compiler-plugin 3.16.0, maven-shade-plugin 3.6.2, Lombok 1.18.48.

### Fixed
- Clean builds on JDK 23+ failed because Lombok was no longer run implicitly
  as an annotation processor. Lombok is now registered via
  `annotationProcessorPaths`.

## [26.8.1] - 2026-11-04
- Keycloak 26.8.1.

## [26.7.3] - 2026-09-06
### Fixed
- `jackson-core`, `jackson-databind` and `jackson-annotations` are no longer
  bundled into the shaded JAR. The older bundled copies shadowed Keycloak's own
  Jackson and broke e.g. WebAuthn (CBOR parsing, `NoSuchFieldError`).

### Changed
- Keycloak 26.7.3.

## [26.7.2] - 2026-08-20
- Keycloak 26.7.2.

## [26.6.4] - 2026-06-30
- Keycloak 26.6.4.

## [26.6.2] - 2026-05-29
- Keycloak 26.6.2.

## [26.6.1] - 2026-05-08
- Keycloak 26.6.1.

## [26.5.6] - 2026-03-27
- Keycloak 26.5.6.

## [26.5.5] - 2026-03-10
- Keycloak 26.5.5.

## [26.5.2] - 2026-02-03
- Keycloak 26.5.2.

## [26.4.7] - 2025-12-02
### Changed
- Realm roles created by the mapper now get a generated UUID as id instead of
  the role name.
- Build cleanup: explicit maven-compiler-plugin configuration (Java 21) and
  shade plugin configuration with resource transformers.
- Keycloak 26.4.7.

## [26.3.4] - 2025-09-19
- Keycloak 26.3.4.

## [26.3.3] - 2025-09-19
- Keycloak 26.3.3.

## [26.2.4] - 2025-05-12
- Keycloak 26.2.4.

## [26.2.3] - 2025-05-05
- Keycloak 26.2.3.

## [26.2.2] - 2025-04-30
### Changed
- `pom.xml` cleaned up (commented-out plugin blocks removed).
- Keycloak 26.2.2.

## [26.2.1] - 2025-04-25
- Keycloak 26.2.1.

## [26.0.7] - 2024-12-03
- Keycloak 26.0.7.

## [26.0.5] - 2024-11-11
- Keycloak 26 (project version `1.1.2-kc26`).

## 25.0.2 - 2024-08-02 (untagged)
- Keycloak 25.0.2 (project version `1.1.2-kc25`).

## [24.0.5] - 2024-06-05
- Keycloak 24.0.5 (project version `1.1.2-kc24`).

## [23.0.7] - 2024-06-05
### Added
- Optional `<updatedAt format="ASN.1">ldapAttribute</updatedAt>` config element:
  writes the LDAP timestamp to the `updatedAt` user attribute, converted to
  epoch seconds for ASN.1 generalized time.
- `getUserAttributes()` reports every `userAttribute` from the config (plus
  `updatedAt`) to Keycloak as LDAP-managed attributes.

### Changed
- Keycloak 23 (project version `1.1.2-kc23`).

## 1.0.1-kc22 - 2023-08-16 (untagged)
- Keycloak 22.0.1.

## Initial release - 2023-05-03 (untagged)
### Added
- Conditional LDAP mapper: grants realm roles and sets user attributes during
  LDAP import, based on nested `startsWith` / `endsWith` / `equals` conditions
  on LDAP attributes (including the DN). Missing roles are created automatically.
- Rules are loaded from an external `l9g-conditional-ldap-mapper-config.xml`.

[Unreleased]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.8.1...HEAD
[26.8.1]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.7.3...26.8.1
[26.7.3]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.7.2...26.7.3
[26.7.2]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.6.4...26.7.2
[26.6.4]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.6.2...26.6.4
[26.6.2]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.6.1...26.6.2
[26.6.1]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.5.6...26.6.1
[26.5.6]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.5.5...26.5.6
[26.5.5]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.5.2...26.5.5
[26.5.2]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.4.7...26.5.2
[26.4.7]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.3.4...26.4.7
[26.3.4]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.3.3...26.3.4
[26.3.3]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.2.4...26.3.3
[26.2.4]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.2.3...26.2.4
[26.2.3]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.2.2...26.2.3
[26.2.2]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.2.1...26.2.2
[26.2.1]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.0.7...26.2.1
[26.0.7]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/26.0.5...26.0.7
[26.0.5]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/24.0.5...26.0.5
[24.0.5]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/compare/23.0.7...24.0.5
[23.0.7]: https://github.com/thorsten-l/l9g-conditional-ldap-mapper/tree/23.0.7
