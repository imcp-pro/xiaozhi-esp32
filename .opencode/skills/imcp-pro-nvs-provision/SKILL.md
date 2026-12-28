---
name: imcp-pro-nvs-provision
description: Port the imcp.pro NVS provisioning customization to an existing XiaoZhi (xiaozhi-esp32) firmware repository. Use when asked to add CONFIG_XIAOZHI_PROVISION_NVS, read the Serial Number and Device Key from the NVS provision namespace, or adapt this feature to a fork whose Ota/activation code has diverged. Guides conflict-aware implementation and validation instead of applying a blind patch.
---

# imcp.pro NVS provisioning port

## Objective

Apply the imcp.pro customization to the target XiaoZhi repository. The target may be based on a different upstream revision, so locate the equivalent code and reimplement the behavior there. Do not apply a patch by line number, and do not cherry-pick the reference commit blindly.

The feature lets the imcp.pro provisioning tool write a device's Serial Number and Device Key directly to the NVS partition. The firmware then uses those values during activation instead of reading them from eFuse.

## Required behavior

- Add an opt-in compile-time option `CONFIG_XIAOZHI_PROVISION_NVS`, default `n`. Put it next to the existing `OTA_URL` option in `main/Kconfig.projbuild` (or the target's equivalent Kconfig file).
- When enabled, read the Serial Number from NVS namespace `provision`, key `sn`, and the Device Key from `provision` / `key`.
- Use the NVS values only when `sn` is non-empty and `key` is a valid 64-character hex string (the reference requires at least 64 characters and validates the first 64; the key is 32 bytes).
- When NVS credentials are used, activation must follow the same path as an eFuse Serial Number:
  - `Activation-Version: 2` is used.
  - The `Serial-Number` header and the payload's `serial_number` field use the NVS SN.
  - The `hmac` field is a lower-case hex HMAC-SHA256 of the activation challenge, keyed with the 32-byte Device Key.
- If either NVS value is missing, or the key is invalid, log a warning and fall back to the target's existing eFuse activation path. Do not return an empty activation payload just because NVS provisioning data is incomplete.
- If the option is disabled, behavior must be identical to upstream: no NVS read and no extra retained state.
- Do not add a UART/USB listener, JSON provisioning commands, web handlers, or a host provisioning script. Provisioning happens by writing the NVS partition before boot.
- Treat `provision/sn` and `provision/key` as an external contract used by the imcp.pro tooling. Do not rename them silently.
- Do not log the Device Key. Avoid logging the Serial Number value as well; a message that NVS credentials are being used is enough.

## Inspect the target first

Search for the current activation and provisioning code before editing:

```bash
rg -n "class Ota|Ota::Ota|GetActivationPayload|esp_hmac_calculate|HMAC_KEY0|Serial-Number|serial_number_" main
rg -n "config .*PROVISION|OTA_URL" main/Kconfig* 2>/dev/null
rg -n "GetString\(|SetString\(|class Settings" main
rg -n "psa|mbedtls|PRIV_REQUIRES|REQUIRES" main/CMakeLists.txt main/idf_component.yml
```

Answer these questions before changing anything:

1. Where is the Serial Number read, and what member/variable makes activation use version 2?
2. Where is the activation HMAC computed? Is it hardware HMAC, mbedtls, PSA Crypto, or another abstraction?
3. How does this tree read NVS? `Settings` in `main`, native `nvs_open`/`nvs_get_str`, or something else?
4. Is there already a provisioning feature, an NVS mode, or a config option with a similar name?
5. Which build files require the crypto dependency when NVS mode is compiled in?

## Conflict handling

- If the target already implements part of this feature, merge at the behavior level. Reuse existing NVS helpers and activation plumbing; do not add a second source of truth for the Serial Number or Device Key.
- If `CONFIG_XIAOZHI_PROVISION_NVS` already exists with different semantics, stop and report the conflict before repurposing it. If a rename is needed, ask the user.
- If the activation code has moved or been refactored, implement the behavior in the new location. The code below is a reference shape, not a required class layout.
- Compute the software HMAC-SHA256 through the target's existing crypto layer. On ESP-IDF 6.x, XiaoZhi uses PSA Crypto (`psa/crypto.h`); the legacy `mbedtls_md_hmac_*` helpers are not available by default in Mbed TLS 4. Guard the crypto include behind the new config option.
- If the target's eFuse path has been removed or renamed, preserve its equivalent fallback path. If no fallback is possible, stop and explain what the user must decide.
- Do not change the NVS namespace names, key names, serial number format, or HMAC payload contract to make the code easier to port.
- Preserve unrelated worktree changes. Do not reformat files you did not need to change.
- Do not commit, push, or create branches unless the user explicitly asks.

## Reference implementation

These snippets show the behavior. Adapt member names, includes, NVS access, and file locations to the target.

### 1. Build option

```kconfig
config XIAOZHI_PROVISION_NVS
    bool "Read Serial Number and Device Key from NVS"
    default n
    help
        When enabled, the device reads the Serial Number and Device Key from the
        "provision" NVS namespace (keys "sn" and "key") and uses them for activation
        instead of the eFuse values. The values are written before boot by flashing
        the NVS partition. If either value is missing or the key is invalid, the
        device falls back to the eFuse activation path.
```

### 2. Conditional state

Keep new state guarded so the disabled build adds nothing:

```cpp
#ifdef CONFIG_XIAOZHI_PROVISION_NVS
    bool has_provision_nvs_ = false;
#endif
```

### 3. Hex helpers

Do not replace this with `sscanf("%02hhx")`. ESP-IDF's newlib-nano `scanf` does not handle the `hh` length modifier reliably; `%02hhx` has been observed parsing hex digits as decimal, which silently corrupts keys containing `a`-`f`.

```cpp
#ifdef CONFIG_XIAOZHI_PROVISION_NVS
static int HexNibble(char c) {
    if (c >= '0' && c <= '9') return c - '0';
    if (c >= 'a' && c <= 'f') return c - 'a' + 10;
    if (c >= 'A' && c <= 'F') return c - 'A' + 10;
    return -1;
}

static bool IsValidProvisionKey(const std::string& hex_key) {
    if (hex_key.size() < 64) {
        return false;
    }
    for (std::size_t i = 0; i < 64; ++i) {
        if (HexNibble(hex_key[i]) < 0) {
            return false;
        }
    }
    return true;
}
#endif
```

### 4. Read NVS before falling back to eFuse

```cpp
#ifdef CONFIG_XIAOZHI_PROVISION_NVS
    {
        Settings settings("provision", true);
        std::string sn = settings.GetString("sn");
        std::string hex_key = settings.GetString("key");
        if (!sn.empty() && IsValidProvisionKey(hex_key)) {
            serial_number_ = sn;
            has_serial_number_ = true;
            has_provision_nvs_ = true;
            ESP_LOGI(TAG, "Using Serial Number and Device Key from NVS");
        } else if (!sn.empty() || !hex_key.empty()) {
            ESP_LOGW(TAG, "Incomplete or invalid NVS provisioning data; falling back to eFuse");
        }
    }
    if (has_provision_nvs_) {
        return;
    }
#endif
// ... existing eFuse Serial Number reader follows
```

The target's equivalent of `serial_number_` / `has_serial_number_` must be set because other code uses those values to emit `Serial-Number` and select version 2.

### 5. Software HMAC path in the activation payload

Guard the PSA Crypto include with the feature option:

```cpp
#ifdef CONFIG_XIAOZHI_PROVISION_NVS
#include <psa/crypto.h>
#endif
```

Then select the software path at runtime within the compile-time guard:

```cpp
    std::string hmac_hex;
#ifdef CONFIG_XIAOZHI_PROVISION_NVS
    if (has_provision_nvs_) {
        Settings settings("provision", true);
        std::string hex_key = settings.GetString("key");
        if (!IsValidProvisionKey(hex_key)) {
            ESP_LOGE(TAG, "HMAC calculation failed: provisioning key is not valid hex");
            return "{}";
        }

        uint8_t key_bin[32] = {0};
        for (int i = 0; i < 32; i++) {
            int hi = HexNibble(hex_key[2 * i]);
            int lo = HexNibble(hex_key[2 * i + 1]);
            if (hi < 0 || lo < 0) {
                ESP_LOGE(TAG, "HMAC calculation failed: provisioning key is not valid hex");
                return "{}";
            }
            key_bin[i] = static_cast<uint8_t>((hi << 4) | lo);
        }

        uint8_t hmac_result[32];

        psa_status_t status = psa_crypto_init();
        if (status != PSA_SUCCESS) {
            ESP_LOGE(TAG, "HMAC calculation failed: PSA init %ld", static_cast<long>(status));
            return "{}";
        }

        psa_key_attributes_t attributes = PSA_KEY_ATTRIBUTES_INIT;
        psa_set_key_type(&attributes, PSA_KEY_TYPE_HMAC);
        psa_set_key_bits(&attributes, 256);
        psa_set_key_usage_flags(&attributes, PSA_KEY_USAGE_SIGN_MESSAGE);
        psa_set_key_algorithm(&attributes, PSA_ALG_HMAC(PSA_ALG_SHA_256));
        psa_key_id_t key_id = PSA_KEY_ID_NULL;
        status = psa_import_key(&attributes, key_bin, sizeof(key_bin), &key_id);
        psa_reset_key_attributes(&attributes);
        if (status != PSA_SUCCESS) {
            ESP_LOGE(TAG, "HMAC calculation failed: PSA key import %ld", static_cast<long>(status));
            return "{}";
        }

        size_t mac_length = 0;
        status = psa_mac_compute(
            key_id, PSA_ALG_HMAC(PSA_ALG_SHA_256),
            reinterpret_cast<const uint8_t*>(activation_challenge_.data()),
            activation_challenge_.size(), hmac_result, sizeof(hmac_result), &mac_length);
        psa_destroy_key(key_id);
        if (status != PSA_SUCCESS || mac_length != sizeof(hmac_result)) {
            ESP_LOGE(TAG, "HMAC calculation failed: PSA MAC %ld", static_cast<long>(status));
            return "{}";
        }

        for (size_t i = 0; i < sizeof(hmac_result); i++) {
            char buffer[3];
            sprintf(buffer, "%02x", hmac_result[i]);
            hmac_hex += buffer;
        }
    } else
#endif
    {
        // ... existing eFuse HMAC calculation path
    }
```

If the target already builds its activation payload differently, keep the existing payload assembly and only replace the HMAC source. The output contract stays `algorithm`, `serial_number`, `challenge`, and `hmac`.

## Validation

- Build with `CONFIG_XIAOZHI_PROVISION_NVS=y` and with it unset. Both builds must succeed. If the local SDK cannot build the whole project, compile the affected translation units and report exactly what was and was not verified.
- Run the repository's existing host tests.
- Review the diff to confirm unguarded code does not reference feature-only members or helpers.
- Check the important runtime cases:
  - complete NVS data: NVS SN and key are used, a `Using Serial Number and Device Key from NVS` log appears, and no eFuse read is required;
  - missing `sn`, missing `key`, or a key with invalid characters/length: warning is logged and the existing eFuse path is used;
  - a key containing `a`-`f`: the parsed bytes must be correct (this is what catches the `sscanf` bug);
  - config disabled: behavior is unchanged.
- Hardware/activation testing requires a device and server; state clearly if those were not performed.

## Provisioning example

The provisioning tool writes these NVS entries:

| Namespace | Key | Type | Value |
| --- | --- | --- | --- |
| `provision` | `sn` | string | Serial Number |
| `provision` | `key` | string | 64 hex characters (32 bytes) |

Example CSV:

```csv
key,type,encoding,value
provision,namespace,,
sn,data,string,SCDC-20241105-001
key,data,string,0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Generate and flash the NVS image using the partition offset and size from the target's partition table:

```bash
python3 $IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py generate nvs.csv nvs.bin <NVS_SIZE>
python3 -m esptool --chip <CHIP> --port <PORT> write_flash <NVS_OFFSET> nvs.bin
```

When updating firmware, prefer `idf.py app-flash` to leave the NVS partition intact.

## Stop and ask when

- the option name already exists with different behavior;
- the target has no activation/SN mechanism that can be adapted;
- the target stores SN/Device Key somewhere incompatible with the `provision/sn` and `provision/key` contract;
- the target's crypto dependency or build system cannot support the added HMAC path;
- the expected eFuse fallback is not present and the correct fallback is unclear.

## Final report

Report:

1. Files changed.
2. How the target maps Serial Number state and the activation HMAC.
3. Conflicts found and how they were resolved, or why the work stopped.
4. Validation commands and results.
5. Anything requiring physical hardware or a real server.
6. The provisioning format and how the user should write NVS.
