# Sync

Encrypted library sync through the AWS, gcloud, or Azure CLI already installed on this Mac. **settings → sync**.

The snapshot is RSA-OAEP + AES-256-GCM. The private key lives in Keychain (`local` or iCloud), never in `settings.json`.

## What syncs

| Included | Not uploaded |
| --- | --- |
| Username and device roster | Secret commands, routines, variables |
| Public commands, routines, variables | Items scoped to this device only |
| Stats, if you turn that on and private mode is off | Lock PIN |

## Setup

1. Add a username under **settings → account**
2. Enable lock if you will keep secrets (optional)
3. **settings → sync**: provider, bucket, prefix
4. Sign in / create the object, then pull or push

Background pull/push does not require the PIN. Changing sync setup does.

On a pull, local secrets and this-device-only items are kept and merged back.
