# Community Authentik fork

This branch contains Coupon Roller's deliberately small Community-edition Authentik customization. It is based on OpenProject **v17.9.8** (`3f94937cd2d24d053167c5fee25ff84934ea8ff2`).

## Scope and licensing decision

The upstream Community build filters native OmniAuth/OIDC providers unless the `sso_auth_providers` Enterprise feature is active. This branch changes that filter for **one provider name only: `authentik`**. Other providers and all unrelated Enterprise features retain upstream behavior.

This is an explicit fork-specific licensing and maintenance decision, not an upstream-supported way to enable Enterprise SSO. Do not generalize the exception to other provider names, remove the Enterprise token model, or use this branch as a general Enterprise unlock. The change must be reviewed and tested whenever the branch is rebased.

## Authentik configuration

Create an Authentik OAuth2/OpenID provider with:

- Redirect URI: `https://openproject.lookouts.world/auth/authentik/callback`
- Scopes: `openid`, `email`, `profile`
- Authorization-code grant only
- Authentik MFA and the `openproject-pilot` application-access group

The OpenProject provider is seeded from the environment, not created through the Enterprise-only admin mutation UI.

```bash
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_DISPLAY__NAME=CouponRoller
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_IDENTIFIER=<authentik-client-id>
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_SECRET=<authentik-client-secret>
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_ISSUER=https://auth.lookouts.world/application/o/openproject/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_AUTHORIZATION__ENDPOINT=https://auth.lookouts.world/application/o/openproject/authorize/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_TOKEN__ENDPOINT=https://auth.lookouts.world/application/o/openproject/token/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_USERINFO__ENDPOINT=https://auth.lookouts.world/application/o/openproject/userinfo/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_END__SESSION__ENDPOINT=https://auth.lookouts.world/application/o/openproject/end-session/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_JWKS__URI=https://auth.lookouts.world/application/o/openproject/jwks/
OPENPROJECT_OPENID__CONNECT_AUTHENTIK_LIMIT__SELF__REGISTRATION=true
```

Keep self-registration disabled at the OpenProject instance level and provision pilot users explicitly. Authentik's standard `email` claim maps to the OpenProject login by default. Do not enable group synchronization or administrator-claim mapping during the pilot.

Apply or refresh the provider record with:

```bash
docker compose exec web bundle exec rake db:seed
```

## Mobile OAuth

The mobile app does not authenticate directly to Authentik. It uses OpenProject's built-in OAuth server:

1. Enable API v3 and built-in OAuth applications in OpenProject administration.
2. The app opens `/oauth/authorize` in a browser modal.
3. Authentik completes the human login and must return to the original `/oauth/authorize` request.
4. OpenProject issues the app's OAuth code and API tokens.

Do not place an interactive forward-auth rule in front of `/oauth/token` or authenticated `/api/v3` requests. Use a valid public certificate with the complete chain. Test both iOS and Android, including token refresh and offboarding.

## Validation required before use

- `bundle exec rspec modules/auth_plugins/spec/requests/auth_plugins_spec.rb`
- `GET /login/omniauth/authentik` redirects to Authentik; another provider remains unavailable.
- Existing users map correctly; nonexistent and locked users fail safely; self-registration is disabled.
- Session switching, logout, token refresh, and offboarding behave as intended.
- Browser and stock mobile-app login resume the original destination after the OIDC callback.
- A clean database + configuration + attachment restore succeeds.
- Rebase and upgrade tests preserve this one-provider exception.

## Rebase process

1. Fetch upstream and create a new branch from the reviewed stable tag.
2. Cherry-pick the Authentik-only commit; do not merge unrelated local changes.
3. Review `modules/auth_plugins/lib/open_project/plugins/auth_plugin.rb` for upstream changes.
4. Run the focused spec and the runtime checks above.
5. Build a new image, back up and restore-test, then deploy with a rollback image available.
