# Session Management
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