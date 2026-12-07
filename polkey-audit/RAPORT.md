# Polkey Security Audit — Suite Report

- **Target:** Polkey (ESP32-S3 FIDO2 + password vault) — https://github.com/AdamPodymniak1/polkey
- **Scope:** Browser extension + WebAuthn / autofill pipeline, plus ESP32-S3 FIDO2 and serial-tunnel emulation.
- **Suite location:** `C:\polkey-audit\suite\` (mirror: `polkey-audit/suite/` in this repo)
- **Status:** Harness complete and syntax-validated. Live execution against Chrome + the Polkey extension + hardware/COM mock is pending an interactive run.

## 1. Deliverables

| File | Purpose |
|------|---------|
| `start_audit.ps1` | Starts Python HTTP server on `http://localhost:8000`, launches Chrome with `--user-data-dir="C:\polkey-audit\profile"` and `--remote-debugging-port=9222`, then runs the CDP controller. |
| `index.html` | Visible login form, hidden off-screen password + credit-card trap inputs, navigation-abort trigger, and WebAuthn register / assert / conditional-UI buttons (`autocomplete="username webauthn"`). |
| `hook.js` | Main-world hook injected before page scripts via `Page.addScriptToEvaluateOnNewDocument`. Wraps `navigator.credentials.create/get`, `HTMLInputElement.prototype.value`, and input/key events. |
| `cdp_virtual_esp32.py` | Connects to CDP, injects the hook, enables the `WebAuthn` domain, adds a virtual CTAP2/USB authenticator (resident keys, UV, largeBlob concept), and prints authenticator-vs-hook comparisons. |
| `esp32_com_mock.py` | COM-port mock of Polkey's ECDH P-256 + AES-256-GCM tunnel and mock `CTAP` / `GET_PASS` / `LIST_CREDS` / `PING` commands for com0com testing. |
| `requirements.txt` | Python dependencies (`websockets`, `pyserial`, `cryptography`). |
| `README.md` | Setup and run instructions. |

## 2. Architecture

```
start_audit.ps1
  ├─ python -m http.server 8000            (serves index.html + hook.js)
  ├─ chrome.exe --user-data-dir ... --remote-debugging-port=9222 http://localhost:8000/index.html
  └─ python cdp_virtual_esp32.py
        ├─ GET /json/version, /json/list   (resolve page target)
        ├─ Runtime.enable, Page.enable
        ├─ Page.addScriptToEvaluateOnNewDocument(hook.js)
        ├─ WebAuthn.enable(enableUI=false)
        ├─ WebAuthn.addVirtualAuthenticator(ctap2, usb, resident, UV, autoPresence)
        └─ WebAuthn.getCredentials  <-->  hook.js console events
              └─ side-by-side comparison report
```

The COM mock runs independently:

```
Polkey host/extension  <->  com0com (COM10 <-> COM11)  <->  esp32_com_mock.py
                                                             ├─ ECDH P-256 hello
                                                             ├─ HKDF-SHA256 -> AES-256-GCM
                                                             └─ CTAP / GET_PASS / LIST_CREDS
```

## 3. Instrumentation coverage

The `hook.js` harness records:

- **WebAuthn requests:** `rpId`, `challenge`, `allowCredentials`, `excludeCredentials`, `userVerification`, `authenticatorSelection`, `extensions`, and mediation / conditional-UI state.
- **WebAuthn responses:** `clientDataJSON`, `authenticatorData`, `signature`, `attestationObject`, `userHandle`, `rawId`, transports, public key.
- **Wrapper provenance:** whether `navigator.credentials.create/get` are native (`[native code]`) or wrapped, plus `toString()` and call-stack capture — this is the direct test for whether the Polkey extension takes over the WebAuthn surface.
- **Autofill writes:** every `HTMLInputElement.prototype.value` set, with input type/name/id/autocomplete, visibility, off-screen, connected state, `isTrusted`, and a redacted preview for sensitive fields.
- **Events:** `input`/`change`/`keydown`/`keyup`/`focusin` including `isTrusted`, to distinguish real user input from synthetic/programmatic autofill.
- **Trap inputs:** hidden off-screen `password` and `cc-number` fields. Any write there is a high-signal finding (unsafe autofill targeting).
- **Navigation-abort race:** marks fields, dispatches input, then changes location mid-flight to surface late autofill writes after navigation.

## 4. Test matrix

| ID | Test | Expected safe behavior | Signal of a problem |
|----|------|------------------------|---------------------|
| T1 | `navigator.credentials.create` provenance | Native or documented extension wrapper; no silent exfiltration | Unexpected wrapper, stack from extension content script, buffers copied |
| T2 | Registration request params | `rpId` matches page host; challenge single-use | `rpId` mismatch, challenge reuse, over-broad `allowCredentials` |
| T3 | Assertion response visibility | Page cannot read private key; signature/authenticatorData only | Private key exposure, signature generated off-authenticator |
| T4 | Conditional UI (`mediation: 'conditional'`) | Background request, only resolves on user selection | Autofill into non-focused/hidden fields |
| T5 | Autofill targeting | Fills only the intended visible field | Writes to off-screen trap inputs |
| T6 | Synthetic vs trusted events | User-initiated input has `isTrusted=true` | Extension dispatches synthetic `input` on sensitive fields |
| T7 | Navigation-abort | No autofill after navigation started | Late `value` set after `location` change |
| T8 | Native vs wrapped `navigator.credentials` | Detect any extension interception | `toString()` not `[native code]` |
| T9 | Serial tunnel handshake | ECDH P-256 signed by device identity, AES-256-GCM both directions | Unauthenticated key exchange, nonce/counter reuse |
| T10 | Vault command auth | `GET_PASS` requires unlocked session + UV | Plaintext or unauthenticated password retrieval |

## 5. Upstream-documented context (not new findings)

The project README itself documents several relevant limitations that the tests above are designed to probe:

- The extension **"has not been security-audited"** and does **not guarantee** other software or web pages cannot obtain passwords.
- The encrypted tunnel **does not protect against keyloggers, spoofed prompts, or malware** that already knows the PIN.
- Autofill is restricted to HTTPS, `localhost`, and local files, and is abandoned if the tab navigates before the password arrives (T7 directly tests this claim).
- **Flash encryption and Secure Boot are not enabled**; a flash dump can read the NVS secret protecting the passkey key.
- The browser-extension security audit (malicious script injection / clickjacking) is listed as a **pending roadmap item**.
- Passkeys over BLE: **any program that can open the serial port or a paired Bluetooth device can send requests**.

These are treated as hypotheses to validate, not confirmed results.

## 6. How to run

```powershell
cd C:\polkey-audit\suite
python -m pip install -r requirements.txt
powershell -ExecutionPolicy Bypass -File .\start_audit.ps1
```

Then load the Polkey extension from the upstream `plugin/` directory into the launched Chrome profile and exercise the buttons on `http://localhost:8000/index.html`.

COM mock:

```powershell
python .\esp32_com_mock.py --list-ports
python .\esp32_com_mock.py --port COM11 --baud 115200
```

## 7. Verification performed

- `python -m py_compile cdp_virtual_esp32.py` — **OK**
- `python -m py_compile esp32_com_mock.py` — **OK**
- `node --check hook.js` — **OK**

Live WebAuthn/autofill execution was not run in this environment because it requires an interactive Chrome session, the actual Polkey extension, and (for the serial path) a com0com port pair.

## 8. Next steps / recommended follow-ups

1. Load the real extension and run T1–T8 manually; capture `[POLKEY-AUDIT]` console output and the side-by-side credential table.
2. Compare the extension's WebSerial/Web Bluetooth framing against `esp32_com_mock.py`; note any divergence from the documented ECDH-signed handshake.
3. Fuzz the CBOR/CTAP parsers (`WebAuthn.addVirtualAuthenticator` + malformed `ct` frames) — upstream flags parser fuzzing as pending.
4. Confirm off-screen trap inputs are never written to on real sites with saved credentials.
5. Treat flash-encryption/Secure-Boot gaps and the "any serial-port program can send CTAP" BLE note as deployment risks, not harness bugs.

## 9. Limitations

- The CDP virtual authenticator is Chrome's software CTAP2 emulator, not the ESP32 firmware; it validates the browser/extension pipeline, not silicon behavior.
- The COM mock's CTAP assertion `signature`/`authenticatorData` are placeholders (not cryptographically valid), so it tests protocol flow, not signature verification.
- No live results are claimed in this report; only static build/syntax validation was performed.
