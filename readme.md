# Passbox API

Reverse-engineered documentation of Google Authenticator's cloud sync API.

Google Authenticator syncs OTP seeds through an internal gRPC service called **Passbox**. This service is not documented anywhere by Google. Everything here was figured out by decompiling the Authenticator APK with JADX and analyzing live gRPC traffic.

## Service

```
Endpoint: passbox-pa.googleapis.com:443
Protocol: gRPC over HTTP/2 with TLS
Service:  google.internal.identity.passbox.passbox.v1.PassboxExternalService
```

## Authentication

Passbox uses the OAuth scope `https://www.googleapis.com/auth/passbox.credential`, which is restricted to first-party Google apps. Standard OAuth consent flows won't grant it.

The workaround is to go through Google's EmbeddedSetup page and impersonate the Authenticator app during the token exchange:

```
1. Open https://accounts.google.com/EmbeddedSetup in a browser
2. Log in (2FA works fine)
3. Grab the oauth_token cookie (DevTools > Application > Cookies)
4. Exchange it for a master token via android.clients.google.com/auth
5. Exchange the master token for a Passbox token using the same endpoint
   with the Authenticator's package name and signing cert
6. Use the resulting token (ya29.*) as Bearer in gRPC calls
```

### Credentials used in token exchange

| Field | Value |
|---|---|
| Android package | `com.google.android.apps.authenticator2` |
| Cert SHA-1 | `38918a453d07199354f8b19af05ec6562ced5788` |
| OAuth scope | `https://www.googleapis.com/auth/passbox.credential` |
| Android ID | `4a5b6c7d8e9f0a1b` (any valid ID works) |

### Step 4: oauth_token -> master token

```
POST https://android.clients.google.com/auth

Token=<oauth_token cookie value>
accountType=HOSTED_OR_GOOGLE
has_permission=1
source=android
androidId=4a5b6c7d8e9f0a1b
app=com.google.android.gms
client_sig=38918a453d07199354f8b19af05ec6562ced5788
device_country=us
lang=en
sdk_version=28
service=ac2dm
```

Response contains `Token` (the master token), `Email`, and `accountId` (numeric Google user ID). All three are needed.

### Step 5: master token -> Passbox token

```
POST https://android.clients.google.com/auth

Email=<email from step 4>
EncryptedPasswd=<master token from step 4>
accountType=HOSTED_OR_GOOGLE
has_permission=1
source=android
androidId=4a5b6c7d8e9f0a1b
app=com.google.android.apps.authenticator2
client_sig=38918a453d07199354f8b19af05ec6562ced5788
device_country=us
lang=en
sdk_version=28
service=oauth2:https://www.googleapis.com/auth/passbox.credential
callerPkg=com.google.android.apps.authenticator2
```

Response contains `Auth` --- that's the Passbox Bearer token.

## Required gRPC headers

```
authorization: Bearer <passbox token>
x-android-package: com.google.android.apps.authenticator2
x-android-cert: 38918a453d07199354f8b19af05ec6562ced5788
user-agent: grpc-java-android/1.65.0
```

## Methods

| Method | Description |
|---|---|
| `ListCredentials` | Get all synced OTPs |
| `GetCredential` | Get a single credential |
| `CreateCredential` | Add a new OTP |
| `UpdateCredential` | Modify an existing OTP |
| `DeleteCredential` | Remove an OTP |
| `BatchUpdateCredentials` | Bulk update |
| `BatchDeleteCredentials` | Bulk delete |
| `GetCredentialCount` | Count stored credentials |
| `CheckExistCredential` | Check if a credential exists |

Full method path example:

```
/google.internal.identity.passbox.passbox.v1.PassboxExternalService/ListCredentials
```

## Resource name format

```
internalservices/GOOGLE_AUTHENTICATOR/owneridnamespaces/GOOGLE_USER_ID/ownerids/{numericGoogleUserId}
```

`GOOGLE_AUTHENTICATOR` and `GOOGLE_USER_ID` are literal strings. The numeric user ID is the `accountId` from the master token exchange.

Individual credentials extend this path:

```
internalservices/GOOGLE_AUTHENTICATOR/owneridnamespaces/GOOGLE_USER_ID/ownerids/{userId}/externalservices/{issuer}/credentials/{uuid}
```

## Protobuf schema

Decoded from live responses. No `.proto` files ship with the app --- encode/decode must be done by hand.

### ListCredentials

```protobuf
message ListCredentialsRequest {
  string parent = 1;       // resource name above
  // field 2: ordering options (submessage)
  // field 3: page_token (string)
  // field 5: unknown bool flag
}

message ListCredentialsResponse {
  repeated Credential credentials = 1;
  string next_page_token = 2;
}
```

### Credential

```protobuf
message Credential {
  string resource_name = 1;
  CredentialPayload payload = 2;
  CredentialMetadata metadata = 3;
}

message CredentialPayload {
  OtpData otp_data = 1;
}

message OtpData {
  bytes  secret    = 1;    // raw TOTP/HOTP secret key
  string account   = 2;    // "user@example.com"
  string issuer    = 3;    // "GitHub", "Discord", etc.
  int32  otp_type  = 4;    // 1 = TOTP, 2 = HOTP
  int32  algorithm = 5;    // 1 = SHA1, 2 = SHA256, 3 = SHA512
  int32  digits    = 6;    // 1 = 6 digits, 2 = 8 digits
  string unique_id = 8;    // UUID
}

message CredentialMetadata {
  // field 2: timestamps (not fully decoded)
  // field 3: version or counter
  // field 4: more timestamps
}
```

## How this was found

The Passbox service was discovered by decompiling Google Authenticator v7.0 with JADX. The class `ilu` implements the `hjq` interface (which defines gRPC service descriptors in Google's internal framework) and contains:

- The endpoint: `passbox-pa.googleapis.com`
- The full service name: `google.internal.identity.passbox.passbox.v1.PassboxExternalService`
- All nine RPC method names

The auth flow was traced by following how the app obtains tokens through Google Play Services OAuth (`gpsoauth` library replicates this).

The protobuf schema was reconstructed from live gRPC responses by manually parsing wire-format bytes. Field numbers, types, and nesting were determined empirically.

## Caveats

- The `passbox.credential` scope is restricted to Google first-party apps. The EmbeddedSetup cookie exchange is the only known way to obtain a valid token.
- Master tokens can expire or be revoked by Google. When that happens, the full login flow must be repeated.
- This is an internal Google API. It has no stability guarantees and can change or disappear without notice.
- The protobuf schema is incomplete --- only the fields relevant to OTP data have been fully decoded. Metadata fields are partially understood.
