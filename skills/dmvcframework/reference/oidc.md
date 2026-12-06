# DMVCFramework: OpenID Connect sign-in (`OIDCAuthenticationBundle`)

Browser sign-in through an OpenID Provider (Keycloak, Microsoft Entra ID, Google, Auth0, ...) with the
authorization code flow. The bundle owns three routes (login, callback, logout), keeps the session in a signed
HTTP-only cookie, and checks it on every routed request. Unit `MVCFramework.Filters.OIDC`.
Samples: `samples/middleware_oidc` (signature trusted to TLS), `samples/middleware_oidc_jwks` (signature verified).

```delphi
uses MVCFramework.Filters.OIDC, MVCFramework.OIDC.JWKS, MVCFramework.JWT;

lOIDC := TMVCOIDCOptions.Default;
lOIDC.Issuer := dotEnv.Env('OIDC_ISSUER', '');               // discovery: <issuer>/.well-known/openid-configuration
lOIDC.ClientId := dotEnv.Env('OIDC_CLIENT_ID', '');
lOIDC.ClientSecret := dotEnv.Env('OIDC_CLIENT_SECRET', '');
lOIDC.RedirectUri := dotEnv.Env('BASE_URL', '') + '/auth/callback';   // registered at the provider
lOIDC.JWTSecret := dotEnv.Env('JWT_SECRET', '');              // signs the session cookie: no fallback
lOIDC.BaseURL := dotEnv.Env('BASE_URL', '');                  // for the logout at the provider
lOIDC.OnUserAuthenticated :=
  procedure(const AContext: TWebContext; const AIDTokenClaims: TJsonObject; const AUserInfo: TJsonObject;
    const AUserRoles: TList<string>; const ASessionData: TDictionary<string, string>)
  begin
    ASessionData.AddOrSetValue('email', AIDTokenClaims.S['email']);
    AUserRoles.Add('user');                                  // roles: from your own rules or claims
  end;
lOIDC.JWKSProvider := TMVCJWKSClient.CreateFromIssuer(lOIDC.Issuer, 3600);   // verify the ID token signature
AEngine.Use(OIDCAuthenticationBundle(lOIDC));
```

What the defaults (`TMVCOIDCOptions.Default`) give you:

- Routes `/auth/login`, `/auth/callback`, `/auth/logout`; after login a redirect to `/`, after logout to
  `/auth/login`. Scopes `openid email profile`.
- `Flags = [ofFetchUserInfo, ofPKCE]`: PKCE (RFC 7636, S256) on every login, and the userinfo claims passed to
  `OnUserAuthenticated` as `AUserInfo`. Remove `ofPKCE` only for a provider that rejects it.
- Session cookie `dmvc_oidc_session`, HTTP-only, `Secure`, `SameSite=Lax` (the provider returns with a cross-site
  top-level redirect, so `Strict` would drop it), valid `JWTExpirationMinutes` = 480.
- `OnAuthRequired` nil: every routed action needs a signed-in user. Assign it to make some actions public (same
  shape as `OnRequest` of an authentication handler).
- `OnProviderError` nil: provider unreachable on login or callback gives a plain-text 503.

Rules:

- **JWKS is opt-in.** With `JWKSProvider` nil the ID token signature is not checked: the token arrives straight
  from the token endpoint over TLS, which OIDC Core allows, but a TLS-terminating proxy weakens that. Set it.
  `TMVCJWKSClient` needs TaurusTLS and the OpenSSL 3.x DLLs at run time (`reference/servers.md`, *HTTPS*). It
  fetches discovery lazily, so the server starts even when the provider is down.
- In an action, `Context.LoggedUser.UserName` is the OIDC `sub` unless `OnUserAuthenticated` stores another value
  under the session key `user_id`; other session keys are in `Context.LoggedUser.CustomData`.
- Roles are not read from the ID token for you: providers put them in different claims, or not in the ID token at
  all. Add them in `OnUserAuthenticated` (they travel in the session cookie and fill `Context.LoggedUser.Roles`),
  then gate with `RequireRoleEndpointFilter('admin')` registered after the bundle. `[MVCRequiresRole]` does nothing
  here: it needs a `TRoleBasedAuthHandler`, and this bundle takes no handler.
- The redirect URI must match, character for character, the one registered at the provider.
