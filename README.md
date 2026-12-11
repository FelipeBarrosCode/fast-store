# FastStore

This repository is a high-level technical explanation of how the FastStore API
works, written in plain language. It contains documentation only; the API source
code is not included.

## How it works

FastStore is the API that manages access to cloud storage for backups and
restores. When an app needs to save or restore something, FastStore checks the
account and gives it temporary access to the right storage location. The files
move directly to or from cloud storage without passing through the FastStore API.

## Powered by Shared Storage

**Shared Storage** is the main engine behind FastStore and is used by both
**QuickSave** and **No Land**. It does the backup and restore work: it packages
and encrypts the files being saved, keeps track of what was backed up, and
rebuilds the files when a backup is restored. FastStore manages who can access
the storage; Shared Storage handles the data.
