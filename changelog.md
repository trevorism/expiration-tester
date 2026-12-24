## 0.10.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.9.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1. Upgraded gson 2.15.0.

## 0.8.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 0.7.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 0.6.0

Certs expire, so adding a check for those. They should be automatically rotated.

## 0.5.0

Update to latest dependencies.

## 0.4.0

Upgrade to Micronaut 5, Java 25, Gradle latest, shadow plugin 9.4.1, reactor-core 3.8.5, gson 2.14.0, and micronaut-utility-beans 2.0.0.

## 0.3.0

Change expiration tester to test for all tenants. Update to java, micronaut, and gradle versions.

## 0.2.0

Fixed help text, added cucumber tests, and bumped app version.

## 0.1.0

Initial implementation
