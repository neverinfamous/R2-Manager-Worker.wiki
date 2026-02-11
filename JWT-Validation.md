# JWT Validation

Deep dive into how JWT validation works in R2-Manager-Worker.

## What is JWT?

JWT (JSON Web Token) is a standard for securely transmitting information between parties.

### JWT Structure

A JWT has three parts separated by dots:

```
eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.
eyJzdWIiOiIxMjM0NTY3ODkwIn0.
TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

**Parts:**

1. **Header** - Token type and signing algorithm (Base64 encoded JSON)
2. **Payload** - Token claims/data (Base64 encoded JSON)
3. **Signature** - HMAC or RSA signature (Base64 encoded)

## JWT Validation Flow

### Step 1: Extract Token

```typescript
const token = request.headers.get("cf-access-jwt-assertion");
```

The JWT comes from the `cf-access-jwt-assertion` header (set by Cloudflare Access).

### Step 2: Get Public Keys

```typescript
const JWKS = createRemoteJWKSet(
  new URL(`${env.TEAM_DOMAIN}/cdn-cgi/access/certs`),
);
```

The public keys are fetched from Cloudflare's JWKS (JSON Web Key Set) endpoint:

```
https://yourteam.cloudflareaccess.com/cdn-cgi/access/certs
```

**Why fetch keys?**

- Keys change periodically for security
- Always fetch latest keys to verify signatures
- JWKS endpoint is cached for performance

### Step 3: Verify Signature

```typescript
const { payload } = await jwtVerify(token, JWKS, {
  issuer: env.TEAM_DOMAIN,
  audience: env.POLICY_AUD,
});
```

The `jwtVerify` function from the `jose` library:

1. **Decodes** the token parts
2. **Looks up** the public key by `kid` (Key ID) from header
3. **Verifies** the signature using RS256 algorithm
4. **Validates** the issuer claim
5. **Validates** the audience claim
6. **Checks** token expiration

### Step 4: Extract User Email

```typescript
const email = payload.email as string;
```

The user's email is extracted from the JWT payload and returned.

## JWT Payload Structure

### Cloudflare Access JWT

```json
{
  "aud": ["abc123def456ghi789jkl012mno345pq"],
  "email": "user@example.com",
  "exp": 1640000000,
  "iat": 1639999000,
  "nbf": 1639999000,
  "iss": "https://yourteam.cloudflareaccess.com",
  "type": "app",
  "identity_nonce": "abc123xyz789",
  "sub": "abc123|user@example.com",
  "country": "US"
}
```

### Key Fields

| Field   | Description                                                      |
| ------- | ---------------------------------------------------------------- |
| `aud`   | Array of Application Audience (AUD) Tags this token is valid for |
| `email` | User's email address                                             |
| `exp`   | Expiration time (Unix timestamp)                                 |
| `iat`   | Issued at time (Unix timestamp)                                  |
| `nbf`   | Not before time (Unix timestamp)                                 |
| `iss`   | Issuer - must match your team domain                             |
| `type`  | Token type (usually "app")                                       |
| `sub`   | Subject - unique user identifier                                 |

## Validation Checks

### 1. Signature Verification

```typescript
// Automatically done by jwtVerify
// - Decodes token
// - Fetches public key using kid
// - Verifies RS256 signature
// - Throws error if invalid
```

**What it prevents:**

- ❌ Forged tokens
- ❌ Tampered payload
- ❌ Tokens from other issuers

### 2. Issuer Validation

```typescript
jwtVerify(token, JWKS, {
  issuer: env.TEAM_DOMAIN, // Must match 'iss' in token
});
```

The token's `iss` claim must match your team domain:

```
Expected: https://yourteam.cloudflareaccess.com
Token:    https://yourteam.cloudflareaccess.com
Result:   ✅ PASS
```

**What it prevents:**

- ❌ Tokens from other teams/orgs
- ❌ Tokens from other identity providers

### 3. Audience Validation

```typescript
jwtVerify(token, JWKS, {
  audience: env.POLICY_AUD, // Must match 'aud' in token
});
```

The token's `aud` claim must include your Application Audience Tag:

```
Expected: abc123def456ghi789jkl012mno345pq
Token:    ['abc123def456ghi789jkl012mno345pq']
Result:   ✅ PASS
```

**What it prevents:**

- ❌ Tokens for other applications
- ❌ Tokens with wrong audience
- ❌ Lateral movement between apps

### 4. Expiration Validation

```typescript
// Automatically checked by jwtVerify
// Compares current time with 'exp' claim
// Rejects if: current_time > exp
```

Tokens expire automatically:

```
Current:   2024-01-01 10:05:00
Token exp: 2024-01-01 10:00:00 (5 minutes ago)
Result:    ❌ EXPIRED
```

**Note:** Expiration is typically 24 hours but can be customized in Access policies.

### 5. Not-Before Validation

```typescript
// Automatically checked by jwtVerify
// Compares current time with 'nbf' claim
// Rejects if: current_time < nbf
```

Ensures token isn't used before issued:

```
Current:   2024-01-01 10:00:00
Token nbf: 2024-01-01 10:05:00 (5 minutes in future)
Result:    ❌ NOT YET VALID
```

**Why important:** Protects against clock skew attacks.

## JWT Validation Code

### Complete Validation Function

```typescript
import { jwtVerify, createRemoteJWKSet } from "jose";

async function validateAccessJWT(
  request: Request,
  env: Env,
): Promise<string | null> {
  // 1. Extract token from header
  const token = request.headers.get("cf-access-jwt-assertion");
  if (!token) {
    console.log("[Auth] No JWT token found in request headers");
    return null;
  }

  try {
    // 2. Create JWKS from remote URL
    const JWKS = createRemoteJWKSet(
      new URL(`${env.TEAM_DOMAIN}/cdn-cgi/access/certs`),
    );

    // 3. Verify token with all validations
    const { payload } = await jwtVerify(token, JWKS, {
      issuer: env.TEAM_DOMAIN,
      audience: env.POLICY_AUD,
    });

    // 4. Extract email from payload
    const email = payload.email as string;
    if (!email) {
      console.log("[Auth] JWT payload missing email");
      return null;
    }

    console.log("[Auth] JWT validated for user:", email);
    return email;
  } catch (error) {
    // JWT validation failed
    console.error(
      "[Auth] JWT validation failed:",
      error instanceof Error ? error.message : String(error),
    );
    return null;
  }
}
```

## Error Scenarios

### No Token

```
Symptom: "No JWT token found"
Reason:  Cookie not set by Cloudflare Access
Fix:     Re-authenticate via GitHub OAuth
```

### Expired Token

```
Symptom: "Token is expired"
Reason:  More than 24 hours since authentication
Fix:     Re-authenticate (new token will be issued)
```

### Invalid Signature

```
Symptom: "Token signature verification failed"
Reason:  Token was forged or tampered with
Fix:     Check for security breach, re-authenticate
```

### Wrong Issuer

```
Symptom: "Invalid token issuer"
Reason:  TEAM_DOMAIN secret is incorrect
Fix:     Verify TEAM_DOMAIN includes "https://" and full domain
```

### Wrong Audience

```
Symptom: "Invalid token audience"
Reason:  POLICY_AUD secret is incorrect or doesn't match
Fix:     Get correct Application Audience Tag from Access dashboard
```

## Troubleshooting JWT Issues

### Verify Token in Browser

1. Open DevTools (F12) → Application → Cookies
2. Find `cf-access-jwt-assertion` cookie
3. Copy the value (it's the JWT)
4. Go to [jwt.io](https://jwt.io/)
5. Paste token in "Encoded" section
6. Check payload details

### Debug JWT Validation

Add logging to Worker:

```typescript
console.log("[JWT Debug]", {
  tokenPresent: !!token,
  teamDomain: env.TEAM_DOMAIN,
  policyAud: env.POLICY_AUD,
  payload: payload,
});
```

View logs:

```bash
npx wrangler tail
```

### Check Secret Configuration

```bash
# Verify secrets are set
npx wrangler secret list

# Should show:
# TEAM_DOMAIN (set)
# POLICY_AUD (set)
```

## Security Best Practices

### ✅ DO

- ✅ Always validate signatures
- ✅ Check expiration times
- ✅ Validate issuer and audience
- ✅ Use HTTPS for all communication
- ✅ Keep team domain and AUD tag secret
- ✅ Log authentication events

### ❌ DON'T

- ❌ Skip signature verification
- ❌ Trust token claims without validation
- ❌ Store tokens in insecure storage
- ❌ Use HTTP for authentication
- ❌ Share team domain or AUD tag publicly
- ❌ Disable certificate verification

## Performance Considerations

### Public Key Caching

The JWKS endpoint's public keys are cached by:

- Browser cache headers (5 minutes typically)
- Cloudflare edge cache
- Jose library internal cache

**Result:** Minimal overhead after first request.

### Validation Speed

JWT validation is very fast:

- ~1-5ms per validation (local)
- Network time: ~50-200ms for key fetch (first time)
- Cached: ~1ms per validation (subsequent)

## Common Issues

### "Authentication fails on production"

**Issue:** Works locally but fails on production

**Causes:**

1. TEAM_DOMAIN doesn't include `https://`
2. POLICY_AUD doesn't match Application Audience Tag
3. Secrets not properly set in Wrangler

**Fix:**

```bash
# Check secrets
npx wrangler secret list

# Verify values in Zero Trust dashboard
# Re-set if needed:
npx wrangler secret put TEAM_DOMAIN
npx wrangler secret put POLICY_AUD
```

### "Tokens expire too quickly"

**Issue:** Users get logged out frequently

**Cause:** Session duration is very short (default: 24 hours)

**Fix:**

1. Go to Zero Trust → Access → Applications
2. Select your application
3. Edit session duration
4. Increase if desired (or keep at 24 hours)

### "Token validation hangs"

**Issue:** Requests take very long to respond

**Causes:**

1. JWKS endpoint unreachable
2. Network connectivity issues
3. Cloudflare service issues

**Fix:**

- Check network connectivity
- View Worker logs for errors
- Restart Worker: `npx wrangler deploy`

---

## Additional Resources

- [JWT.io - JWT Introduction](https://jwt.io/introduction)
- [Cloudflare Access JWT Validation](https://developers.cloudflare.com/cloudflare-one/identity/authorization-cookie/validating-json/)
- [Jose Library Documentation](https://github.com/panva/jose)
- [JSON Web Key Set (JWKS) Spec](https://tools.ietf.org/html/rfc7517)

---

**Next Steps:**

- Review [Authentication & Security](Authentication-&-Security)
- Check [Troubleshooting](Troubleshooting) for common issues
- Explore [API Reference](API-Reference) for endpoints
