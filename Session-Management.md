This document attempts to capture our approach to session management, including the ability to provide for idle session tracking.
Our system employs stateless sessions and self-describing tokens (JWT) for user authentication, as opposed to traditional session IDs and opaque tokens. There is no server-side state maintained which implies that a session store is not consulted for every request, including, for inter-service communication.

Access tokens are not revoked but only expire at a preset time and can be used until they expire. After the access token expires, a new one can be generated using the refresh token.
Please note that refresh tokens are only issued upon login and can be revoked.

## Glossary of Terms
- Access Token:
A short-lived token used to access APIs. It is obtained by using the refresh token and making a request to the `/refresh` API with the refresh token.
- Refresh Token:
A long-lived token used to refresh the access token. It is obtained upon login as a secure, HTTP-only cookie.
- Session Store:
A storage mechanism used to store session data and tokens.
- Idle Time:
The time elapsed since the last API access.
- Idle Timeout:
The duration after which a user is considered inactive. In our current configuration, it is set to 20 minutes during the 3rd-party test.
- Max Session Time:
The maximum duration a user can remain logged in before being forced to log in again (a hard limit).

## Flow
![Flow](https://github.com/acquaa-org/acquaa/blob/gh-pages/images/session_mgmt.png)

### Details
1. Upon login, the client receives a refresh token via a secure, HTTP-only cookie.
2. The default validity for a refresh token is set to 4 hours (configurable, but we recommended a value that reflects an average user's work session).
3. The client makes requests to the `/refresh` API (with the refresh token as a cookie) to obtain the access token, which is stored in memory.
4. An access token's default validity is set to 20 mins (configurable).
5. When the access token expires, the client automatically calls the refresh API to obtain a new access token. This process is transparent to the user and managed by the application.
6. The access token can be renewed until the refresh token expires.
7. A token store is maintained to track revoked refresh tokens. This store will be used to revoke refresh tokens on logout or timeout.
8. Access tokens have short expiry and are therefore not checked for revocation.
9. To support idle user timeouts, a signed cookie (HTTP-only and secure) is set to record the last API access time. This will be checked on each request to determine if the user is idle.
10. If the last API access time is greater than the idle timeout, the user will be forced to log out, resulting in an HTTP 401 response.
11. The idle timeout and max session durations will be configurable to allow flexibility in adapting to different usage scenarios.

## Revisions
| Date | Author | Description | Version |
| ------------- | ------------- | ------------- | ------------- |
| Aug 09, 2023  | Rajiv Nair  | First Draft  | 0.1  |