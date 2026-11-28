# Changelog

This document records the user-visible behavior of `vki2cfile` and emphasizes
EEPROM read/write validation and integrity checks.

## V1.1 - 2026-11-19

### Write behavior and verification

- Empty source files are now rejected before the EEPROM is modified. The
  command prints `Refusing to write an empty file.` and exits with a non-zero
  status.
- After writing, the command reads back the complete 32-byte metadata block and
  the declared number of content bytes.
- The metadata and content readbacks are compared byte-for-byte with the data
  supplied to the write operation. This verifies the stored CRC, size, reserved
  metadata bytes, and content.
- An I2C readback error or any data mismatch now prints
  `EEPROM write verification failed.` and exits with status 1.
- Existing source-file checks remain in place: the file must be readable and no
  larger than 8,160 bytes.

### Read behavior and verification

- No read behavior changed in this release.
- Reads continue to validate metadata decoding, content size, empty-content
  policy, I2C operations, and CRC-16/USB before writing the destination file.
- `--allow-empty` and `--ignore-crc` remain available as explicit overrides.

### Other changes

- Added a regression test for the established 32-byte metadata layout,
  little-endian CRC and size fields, serialization round-trip, and 8,160-byte
  content capacity.
- Documented pinhole factory usage, installation guidance, offline test
  execution, write verification, and the need for hardware validation.
- Preserved the V1.0 EEPROM format; existing stored content remains compatible.

### Known limitations

- Writes are not atomic. Metadata is written before content, so power loss or
  interruption can leave new metadata with incomplete or old content.
- Verification detects a failed write but does not retry, roll back, repair, or
  reinitialize the EEPROM.
- CRC-16 protects against likely accidental corruption; it is not an
  authenticity or cryptographic integrity mechanism.
- Bytes beyond the declared content length are neither cleared nor verified.
- Hardware behavior is not covered by the unit test and requires validation on
  the target EEPROM and I2C bus.
- The I2C device path (`/dev/i2c-3`) and EEPROM address (`0x50`) remain fixed in
  the program.

## V1.0 - 2024-07-22

Initial release of the command-line utility for storing one file in an
MK24C64-compatible 8 KiB EEPROM.

### Storage format

- Reserved EEPROM offsets 0 through 31 for metadata:
  - 28 reserved bytes, written as zeroes;
  - a CRC-16/USB checksum of the content;
  - the content size as a 16-bit value.
- Stored content from offset 32, allowing a maximum content size of 8,160
  bytes.
- Included compile-time and runtime checks that the metadata fits and serializes
  to the expected 32-byte area.

### Write behavior and checks

- Read the complete source file and reported filesystem open/read failures.
- Rejected files larger than 8,160 bytes.
- Calculated CRC-16/USB and stored it with the content size in metadata.
- Wrote metadata first, followed by content in 32-byte EEPROM pages.
- Added a 10 ms delay after metadata and each content-page write.
- Always issued a full 32-byte page write for the final content chunk as a
  device compatibility workaround; padding bytes were outside the declared
  content length and ignored by reads.
- Reported I2C errors returned while writing metadata or content.
- Empty files were accepted. Such a write stored zero-length metadata and no
  content pages.

### Read behavior and checks

- Read and deserialized the 32-byte metadata block, reporting I2C or decoding
  failures.
- Rejected a metadata content size greater than 8,160 bytes.
- Rejected zero-length content by default; `--allow-empty` permitted it.
- Read exactly the number of bytes declared by the metadata.
- Calculated CRC-16/USB over the retrieved content and compared it with the
  stored CRC. A mismatch was treated as missing or corrupted content.
- Allowed the CRC check to be bypassed explicitly with `--ignore-crc` for data
  recovery or inspection.
- Wrote the destination only after the enabled EEPROM checks passed and
  reported destination filesystem write failures.

### Known limitations

- A successful write meant only that the I2C write operations returned success;
  EEPROM contents were not read back or compared with the source.
- Empty writes were accepted even though normal reads rejected empty content
  unless `--allow-empty` was supplied.
- Writes were not atomic and had no recovery mechanism if interrupted between
  metadata and content writes.
- Metadata had no magic value, format version, or independent checksum. Most
  arbitrary 32-byte values could be structurally decoded and were then judged
  using the size and content CRC checks.
- CRC-16 detected likely accidental corruption but did not provide
  cryptographic integrity or authenticity.
- There were no retries for transient I2C failures and no hardware-level
  automated verification tests.
- The I2C device path and EEPROM address were fixed rather than configurable.
