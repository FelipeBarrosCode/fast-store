# FastStore

This repository is a high-level technical explanation of how the FastStore API
works, written in plain language. It contains documentation only; the API source
code is not included.

## Signing in and getting access

The app opens a browser for FastStore sign-in. Once the user signs in, the
app can ask FastStore for access to their backup storage. FastStore checks
who is signed in and whether that account is allowed to use the requested
storage. It then grants short-lived access limited to that storage location
and the actions the transfer needs.

In No Land, the desktop app keeps the sign-in session. The rented machine
gets only the temporary storage access it needs to move files. If a long
transfer needs more time, the desktop app can request fresh access while the
session is still authorized.

## Powered by Shared Storage

**Shared Storage** is the main engine behind FastStore and is used by both
**QuickSave** and **No Land**. FastStore manages access; Shared Storage does
the backup and restore work.

1. **Back up.** Shared Storage packages and encrypts the selected files
   before uploading them. It records what was saved so the app can show the
   backups available later.
2. **Move the data.** The machine doing the backup or restore talks directly
   to cloud storage. FastStore authorizes the transfer, but the file contents
   never pass through the API.
3. **Restore.** Shared Storage uses the backup's record to find the right
   files, downloads the encrypted data, and reconstructs the files at the
   destination.
