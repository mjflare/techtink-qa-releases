# Release & Distribution Policy

1. **Single Public Release Channel:**
   Official public binaries, checksums (`SHA256SUMS.txt`), documentation, and changelogs for **TechTink.ir RefurbQA** are published **only** in [`mjflare/techtink-qa-releases`](https://github.com/mjflare/techtink-qa-releases/releases).
2. **Private Source Repositories:**
   Application source code and web backend repositories remain private. Do not expect release downloads on any other repository.
3. **Integrity Verification:**
   Verify downloaded executables against the published `SHA256SUMS.txt` attached to each GitHub Release:
   ```powershell
   Get-FileHash .\TechTinkQA.exe -Algorithm SHA256
   ```
4. **Account Authentication:**
   Running the application requires signing in to **[qa.techtink.ir](https://qa.techtink.ir)**.
