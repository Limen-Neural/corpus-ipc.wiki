# Validation and Wire Compatibility

Ingress is fail-closed: payloads must pass wire-version classification and `Validate` / `ProtocolLimits` before use. Modules: [`src/validation/`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/validation/), [`src/compatibility.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/compatibility.rs), [`src/canonical_ser.rs`](https://github.com/Limen-Neural/corpus-ipc/blob/main/src/canonical_ser.rs).

## Child pages

- [5.1 Validation Framework and ProtocolLimits](5.1-Validation-Framework-and-ProtocolLimits)
- [5.2 ValidationError and ValidationKind](5.2-ValidationError-and-ValidationKind)
- [5.3 WireCompatibility and Envelope Decoding](5.3-WireCompatibility-and-Envelope-Decoding)
- [5.4 Canonical Wire-v1 Encoding](5.4-Canonical-Wire-v1-Encoding) *(new since last wiki refresh)*

## Ingress overview

```mermaid
flowchart TB
  Raw["Raw JSON bytes"] --> Decode["decode_ipc_message_json"]
  Decode --> Classify["classify / accept wire_version"]
  Classify -->|TooOld / TooNew| Reject1["EnvelopeError / CompatibilityError"]
  Classify -->|Supported or legacy unversioned as v1| Payload["Deserialize IpcMessage"]
  Payload --> Val["Validate::validate ProtocolLimits::DEFAULT"]
  Val -->|ValidationError| Reject2["Fail-closed"]
  Val -->|Ok| Ready["Ready for consumers"]
  Ready --> Canon["encode_canonical_ipc_message optional"]
```

`WireCompatibility::CURRENT` and `MIN_SUPPORTED` are both `1`. Unversioned pre-envelope JSON is accepted as `LEGACY_UNVERSIONED` (`1`). Unknown struct fields are ignored; unknown `IpcMessage` variants never default.
