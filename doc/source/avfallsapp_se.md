# Avfallsapp

This is a waste collection schedule integration for the Avfallsapp API. Avfallsapp is used in multiple municipalities in Sweden.

## Current supported service providers (Cities)
<!--Begin of service section-->
- `soderkoping`: Söderköping
- `motala`: Motala
- `vanersborg`: Vänersborg
- `upplands-bro`: Upplands-Bro
- `sigtuna`: Sigtuna (Sivab)
- `teknikivast`: Teknik i Väst (Arvika/Eda)
- `nodra`: Nodra (Norrköping)
- `tyreso`: Tyresö
<!--End of service section-->

## Current un-supported service providers (Cities)

Should be possible to add by some minor additions
<!--Begin of service section-->
`atvidaberg`: Åtvidaberg
`boras`: Borås
`finspang`: Finspång
`gullspang`: Gullspång
`habo`: Habo
`kil`: Kil
`kinda`: Kinda
`knivsta`: Knivsta
`kungsbacka`: Hungsbacka
`molndal`: Mölndal
`soderhamn`: Söderhamn
`ulricehamn`: Ulricehamn
`vallentuna`: Vallentuna
<!--End of service section-->

## Current un-supported generic service providers (Companies?)

Could be possible to add by some minor additions
<!--Begin of service section-->
`avfallsappen`: Avfallsappen
`munipal`: Munipal
`dalavatten`: Dalavatten
`june`: June
`nodava`: Nodava
`rambo`: Rambo
`sysav`: Sysav
`vafab`: Vafab
<!--End of service section-->

## Configuration via configuration.yaml

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        service_provider: SERVICE_PROVIDER
        api_key: API Key
```

### Configuration Variables

**service_provider**
*(string) (required)*

<!-- ***streeet_address***
*(string) (optional)* -->

**api_key**
*(string) (optional)*

**token**
*(string) (optional)*

Bearer token required by providers that use token-based authentication (e.g. Vänersborg). Obtain it by inspecting the mobile app's network requests.

## Examples

Support for Söderköping's municipality waste collection schedule.

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        api_key: <your api_key from app>
        service_provider: soderkoping
```

Support for Vänersborg's municipality waste collection schedule.

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        service_provider: vanersborg
        api_key: <your device ID from the app>
        token: <your bearer token from the app>
```

Support for Nodra's waste collection schedule in Norrköping.

Nodra does not support registering a new device from the integration, so the device ID has to be taken from the mobile app (see [Using the key from the mobile app](#using-the-key-from-the-mobile-app)).

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        service_provider: nodra
        api_key: <your device ID from the Nodra app>
```

Support for Tyresö's municipality waste collection schedule.

The `Authorization: Bearer` client token Tyresö requires is baked into the
source, so the integration can register a device for you. You do **not** need
to supply a `token`, and you can let it generate the device ID itself — just
give it a `street_address` (easiest via the UI, see
[Using configuration](#using-configuration)):

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        service_provider: tyreso
        street_address: <your street address>
```

Alternatively, reuse the device ID (Enhets-ID) from the mobile app as the
`api_key` (see [Using the key from the mobile app](#using-the-key-from-the-mobile-app))
to share the same registration as the app:

```yaml
waste_collection_schedule:
  sources:
    - name: avfallsapp_se
      args:
        service_provider: tyreso
        api_key: <your device ID (Enhets-ID) from the Tyresö app>
```

## Authentication patterns

Avfallsapp providers fall into three authentication groups. Which one applies
has been determined by reverse-engineering the municipal apps.

1. **Open registration** (e.g. Söderköping, Motala, Sigtuna, Upplands-Bro): the
   backend accepts a fresh device ID registered by the integration. Only an
   `X-App-Identifier` header is needed. `supports_registration: True`.
2. **User bearer token** (e.g. Vänersborg, Teknik i Väst): registration is
   closed, and each request must carry a per-install `Authorization: Bearer`
   token plus a pre-existing device ID. Both the `api_key` (device ID) and the
   `token` must be supplied by the user. `supports_registration: False`,
   `requires_token: True`.
3. **Baked-in app client token** (e.g. Nodra, Tyresö): the app ships a public,
   non-user-specific client token that must be present on every request. The
   token is stored in the source, not entered by the user.
   - **Nodra** sends this token in an `X-App-Token` header. Registration is
     closed, so the user supplies the device ID (`api_key`).
   - **Tyresö** sends it as `Authorization: Bearer <token>`. Because the token
     is present on every request, registration succeeds, so
     `supports_registration` is `True` — the integration can register a fresh
     device itself (the user gives a `street_address`) or reuse the app's
     device ID (`api_key`). The token (`app_bearer_token`) was recovered from
     `se.nova.Keys.Global.getAuthKey()` in the APK, where it is stored
     XOR-obfuscated against a salt and decoded at runtime. The app also pins the
     server certificate, but that is a client-side check and does not affect the
     integration's outbound requests.

## How to acquire a valid API_KEY

### Using configuration

You can enter an search address in the street address field and click continue. You will see an error at the api_key input filed. But you should be able to select a generated key from the dropdown and continue.

### Using the key from the mobile app

In your mobile phone app, navigate to "Om appen" in the options section and copy the "Enhets-ID"

> **NOTE**: By re-using the same key as in app, the changes you make in your app (adding/removing addresses) directly affects what is fetched by the integration. You could force a reset of key in app by completely re-registrating the app to portal, but then you can no longer access the settings of which addresses that are registered to that key and thereby the integration (unless you restart the integration registration with the new key).

## Disclaimer

This integration is by no means done i cooperation with avfallsapp.se or the cities that uses the portal. It has been reverse-engineered from what is provided by the API and take no responsibillity of miss-use or un-supported use of the API.
