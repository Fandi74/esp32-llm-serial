# Firmware Debug Report

Branch: `codex/debug-firmware-flow`

## Firmware Flow

1. `app_main()` initializes NVS, TCP/IP, and the default ESP event loop.
2. `wifi_manager_connect()` starts station mode, registers Wi-Fi/IP event handlers, and blocks until the device gets an IP address or reaches the retry limit.
3. When Wi-Fi is ready, `app_main()` starts `repl_task` pinned to core 0.
4. `repl_task` allocates prompt and response buffers, reads serial input from `stdin`, strips CR/LF, exits on `exit`, and calls `llm_chat()`.
5. `llm_chat()` builds an OpenRouter chat-completions JSON body with cJSON, posts it over HTTPS with `esp_http_client`, accumulates response chunks, parses `choices[0].message.content`, and returns the assistant text to the serial REPL.
6. On REPL exit, the task frees buffers, disconnects Wi-Fi, and deletes itself.

## Confirmed Debug Findings

- Fixed top-level CMake component registration. The previous `CMakeLists.txt` overwrote PlatformIO's `EXTRA_COMPONENT_DIRS`, which dropped the `src` component and caused the linker to fail with `undefined reference to app_main`.
- Fixed the cJSON component name for ESP-IDF 4.4. PlatformIO's bundled ESP-IDF exposes cJSON through the `json` component, not `cjson`.
- Fixed the missing certificate-bundle dependency. `llm_client.c` includes `esp_crt_bundle.h`, so `llm_client` must require `mbedtls`.
- Local workspace path warning: `pio run` fails from `C:\Users\ASUS\Documents\Embedded Firmware\...` because PlatformIO rejects whitespace in project paths. Build verification was done from a temporary no-space path.
- `include/api.h` is required but intentionally ignored by git. Build verification used a dummy copy made from `include/api.h.example`; real Wi-Fi/OpenRouter values are still needed for device runtime.

## Verification

- Command: `pio run`
- Verification path: temporary no-space copy under `%TEMP%`
- Credential header: dummy `include/api.h` copied from `include/api.h.example`
- Result: success
- Reported size: RAM 32,516 bytes of 327,680 bytes, flash 862,465 bytes of 1,048,576 bytes

## Potential Improvements

- Add setup notes that warn against spaces in the PlatformIO project path and instruct users to copy `include/api.h.example` to `include/api.h`.
- Move credentials to NVS or serial provisioning so Wi-Fi and API keys do not require rebuilding firmware.
- Add a failure cleanup path in `app_main()` when Wi-Fi connection fails, or make `wifi_manager_connect()` clean up its handlers/event group before returning failure.
- Make `wifi_manager_disconnect()` idempotent by nulling handler and event-group globals after unregister/delete.
- Replace `ESP_ERROR_CHECK`/`configASSERT` inside reusable library code with error returns where possible, so transient HTTP/header/client failures do not abort the whole firmware.
- Improve HTTP response buffering by allowing exact-fit chunks, returning a distinct truncation error, and optionally parsing API errors into the serial response.
- Add request configuration knobs for model, `max_tokens`, timeout, and response buffer size.
- Consider a streaming response path or smaller response buffer for constrained RAM builds.
- Fix mojibake in comments/log strings so serial output and source comments render cleanly as UTF-8 or plain ASCII.
