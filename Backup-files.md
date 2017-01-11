### Using backup files

To import/export backup files, open the blacklist or whitelist rules section in the app and press the import/export icon at the top-right. Backup files are written to the `NekoSMS` directory on your external storage (i.e. `/sdcard/NekoSMS`). To import a backup file, either open it directly from a file manager, or copy it to the `NekoSMS` directory and select it within the app.

### Backup file format

NekoSMS backup files are really just `.json` files. This means that you can open your exported `.nsbak` files with your favorite text editor, change some stuff, and import it back into NekoSMS, no problem! **Make sure to save your file with the `UTF-8` encoding.**

Here's an example backup file:

```JSON
{
    "version": 3,
    "filters": [
        {
            "action": "block",
            "sender": {
                "mode": "regex",
                "pattern": "your sender pattern here",
                "case_sensitive": false
            },
            "body": {
                "mode": "contains",
                "pattern": "your body pattern here",
                "case_sensitive": true
            }
        },
        {
            "action": "allow",
            "body": {
                "mode": "prefix",
                "pattern": "another body pattern here",
                "case_sensitive": true
            }
        }
    ]
}
```

- `version` must be set to `3`. This is the backup file format version.
- `action` must be either `block` or `allow`.
- `sender` and `body` objects must be omitted if they don't have any data.
- `mode` must be one of `regex`, `wildcard`, `contains`, `prefix`, `suffix`, `equals`.