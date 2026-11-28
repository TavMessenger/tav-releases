# Download verification

For each future binary release, publish the exact filename, version, SHA-256 digest and code-signing status.

On Windows PowerShell, calculate the installer digest:

    Get-FileHash -Algorithm SHA256 .\TavMessengerSetup.exe

Compare the entire digest against the value published for that exact release. A matching digest checks integrity against the published value; it is not a substitute for publisher authentication.

To inspect Authenticode signing status:

    Get-AuthenticodeSignature .\TavMessengerSetup.exe

## Windows v5.0.1

- Filename: TavMessengerSetup.exe
- Size: 110521854 bytes
- SHA-256: `71ced9745bbfadfe8f49d4505e5ee994ed5f710db87f2f76cd6ae7b97d44b7e5`
- Signing status: unsigned
- NSIS archive integrity: passed
- PE checksum: warning reported

[Release and checksum file](https://github.com/TavMessenger/tav-releases/releases/tag/windows-v5.0.1). Runtime functionality has not been independently verified.
