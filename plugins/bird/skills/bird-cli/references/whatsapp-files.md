# WhatsApp files

Upload a file once and send it by its ID from the number it was uploaded with. Use this for a private document or a file you send to several recipients, instead of hosting it at a public URL.

## Upload

`bird whatsapp files upload --from <e164> --file <path>` stores the file and hands it to WhatsApp for that number. `--file -` reads stdin. `--name` sets the display name and `--mime-type` the media type; send `--mime-type` for an Office document or AAC, AMR, M4A or 3GPP media, which detection cannot tell apart. The file is at most 100 MB, and each kind has WhatsApp's own limit: a JPEG or PNG image 5 MB, MP4 or 3GPP video 16 MB, audio 16 MB, a WebP sticker 500 KB, a document 100 MB.

**Done when** the command returns a file object with a `waf_` `id`, its `from` and `expires_at`. A `from` that is not a connected number exits with a validation error naming `from`. A WhatsApp outage or rate limit is retryable.

## Send it

Pass the `waf_` ID to the media flag in place of a URL, from the same number: `bird whatsapp send --to <e164> --from <same e164> --document waf_… --caption 'Your invoice'`. A document without `--filename` goes out under the uploaded name. For a template's media header, put `"header_file_id": "waf_…"` (or `header_file_id_1`, `header_file_id_2` for carousel cards) in `--parameters` in place of `header_url`, or `"file_id"` in place of `"url"` on the header parameter in `--components`. A Bird-managed template and a broadcast take no file.

A file from another number is refused (E15119), an unknown or expired one is not found (E15117), and a file within 24 hours of its expiry is refused (E15118): upload it again.

## Read it back

`bird whatsapp files get <file-id>` returns the file's number, name, media type, size and expiry. `bird whatsapp files download <file-id> --output <path>` writes the bytes; without `--output` they go to stdout. A file is kept 30 days after upload and is not found from then on (exit `3`).
