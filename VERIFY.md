# Download verification

For each future binary release, publish the exact filename, version, SHA-256 digest and code-signing status.

On Windows PowerShell, calculate the installer digest:

    Get-FileHash -Algorithm SHA256 .\TavMessengerSetup.exe

Compare the entire digest against the value published for that exact release. A matching digest checks integrity against the published value; it is not a substitute for publisher authentication.

To inspect Authenticode signing status:

    Get-AuthenticodeSignature .\TavMessengerSetup.exe

No installer digest or signing claim is published until the actual binary is verified.
