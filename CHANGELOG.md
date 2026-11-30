# Changelog

## [1.6.0] - 2026-11-27
### Added
- Send `accessProtocol` to NFC Service
### Changed
- **Breaking:** the minimum supported iOS version is now 15.0 (previously 14.0)
- **Breaking:** removed `ReadingError.mandatoryFileMissing`; added `ReadingError.unrecoverable(reason:dataGroup:statusWord:cause:)` and the public `TerminalReason` enum. Replace `.mandatoryFileMissing` matches with `.unrecoverable` (check `reason == .mandatoryFileMissing` for the previous meaning); exhaustive switches over `ReadingError` must be updated
- An unreadable `EF.SOD` now aborts the session instead of ending as a retryable error: access denied aborts immediately, and a `EF.SOD` that cannot be parsed or read aborts after 3 consecutive attempts
- In remote mode the abort `detail` now names the reason: `SOD_FILE_MISSING` (previously `ABORTED`), `SOD_ACCESS_DENIED`, `SOD_UNPARSABLE`, `SOD_UNREADABLE` (`cause` stays `READER_ERROR`)
### Added
- Faster data-group reads with extended-length READ BINARY when the chip declares its buffer size in EF.ATR/INFO, with automatic fallback to short reads
### Fixed
- Secure messaging DO'97' encoding of Le values between 257 and 4095
- Read files larger than 32 KB with the odd INS READ BINARY (B1) past offset 0x7FFF
- Stop response chaining on 6100 instead of sending GET RESPONSE without Le
- Fail and recover instead of looping when a chip returns an empty READ BINARY chunk
- Accept 6282 (end of file) with data on READ BINARY and read files shorter than 8 bytes
- Verify and decrypt secure messaging responses that carry a warning or error status word instead of passing them through

## [1.5.3] - 2026-10-26
### Fixed
- Restore the correct eMRTD application selection order for BAC (the application is now selected before BAC authentication)

## [1.5.2] - 2026-10-16
### Changed
- Reduced the SDK binary size (size-optimized Swift compilation, link-time optimization, stripped non-public symbols and reflection metadata names)

## [1.5.1] - 2026-10-01
### Fixed
- Request an extended-length response for Active Authentication when the DG15 public key exceeds 231 bytes (passports with large keys, e.g. Mexican passports, previously failed)
- Strictly require the ISO 7816 status word 9000 for a successful read (a wrong status word could be mistaken for success)
- Propagate the underlying error as the cause of the Active Authentication challenge error

## [1.5.0] - 2026-09-23
### Added
- Haptic feedback when an NFC tag is detected
- Finer-grained error hierarchy (AuthenticationError, ReadingError, ISO7816 status-word mapping)
- Per-data-group read retry with a configurable maximum
### Changed
- Smoother NFC read progress bar with accurate intra-data-group progress

## [1.4.5] - 2026-08-28
### Added
- Support for PACE Integrated Mapping (IM) with DH and ECDH
- Support for the 3DES cipher with PACE Integrated Mapping
### Fixed
- Verify the secure messaging response MAC on AES (PACE) sessions
- Correct terminal nonce length for AES-192 in PACE Integrated Mapping
- Enforce a valid mapped generator for PACE Integrated Mapping with DH
- Prevent crashes on malformed chip responses during PACE

## [1.4.4] - 2026-07-30
### Fixed
- Errors handling

## [1.4.3] - 2026-07-23
### Added
- Adding timeout of 30s when no tag is detected

## [1.4.2] - 2026-06-29
### Added
- Fix reading errors
- Use KeyID for chip authentication

## [1.4.1] - 2026-06-25
### Added
- Update OpenSSL

## [1.4.0] - 2026-05-29
### Added
- Update deprecated OpenSSL functions
- Reading of romanian address
- Add abort session

## [1.3.2] - 2026-02-18
### Added
- Update NFCReader to read data groups from the SOD 
- Send the COM to the server

## [1.3.1] - 2026-01-29
### Added
- Update environment urls

## [1.3.0] - 2026-01-13
### Added
- Adding PollingOption option at the start of the SDK

## [1.2.2] - 2025-11-24
### Removed
- Remove sw1 and sw2 from active authentication challenge result sent to the server

## [1.2.1] - 2025-11-24
### Added
- Update remote integrity and authenticity results

## [1.2.0] - 2025-10-28
### Added
- Support of MRZ for PACE
- Read DG5 and DG7
- Logs
### Changed
- Result object returned by the SDK
- Errors handling
- Improved remote result view
### Fixed
- Fix reading on some documents

## [1.1.2] - 2025-10-03
### Added
- Adding percentage and progress to the NFC view
### Fixed
- Fix state blocked in case of some errors

## [1.1.1] - 2025-09-29
### Added
- QA and dev environments

## [1.1.0] - 2025-09-29
### Added
- Remote option

## [1.0.0] - 2025-08-06
### Added
- Initial release of the NFC Reader SDK
