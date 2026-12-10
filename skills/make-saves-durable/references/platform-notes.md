# Platform notes

These are the common rules. Check each against your platform's documentation before relying on it.

- **POSIX (Linux, BSD).** `rename(2)` within one filesystem replaces the target atomically. Syncing the file does not
  make the new directory entry durable: sync the containing directory too. Rename across filesystems is not atomic,
  so keep the temporary file beside the target.
- **macOS.** A plain `fsync` may not flush the drive's own cache. `fcntl(F_FULLFSYNC)` asks for that. Languages' sync
  calls differ in whether they use it.
- **Windows.** There is no directory sync call. Use the replace-file or move-file APIs with write-through, and keep
  the temporary file on the same volume. Antivirus and indexers can hold a file open, so a rename can fail
  transiently: retry with a short back-off and keep the old file meanwhile.
- **Network and synced folders.** Atomic rename and locking guarantees are weaker or different. Prefer a local
  temporary directory and a documented sync boundary.
- **Databases.** If you already have one, use a transaction instead of building the patterns above.

## Failure injection checklist

- Disk full on the temporary write, on the sync, and on the rename.
- Process killed between the temporary write and the rename; between the rename and cleanup.
- Two writers started within the same millisecond; the second one is stale.
- Read-only destination; destination path that does not exist; path with spaces and non-ASCII characters.
- A very large file, so the write takes long enough to interrupt on purpose.
