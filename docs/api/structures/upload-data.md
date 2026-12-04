# UploadData Object

* `type` string - Can be `rawData`, `file`, `blob` or `stream`.
* `bytes` Buffer (optional) - Content being sent. Only present when `type` is `rawData`.
* `file` string (optional) - Path of file being uploaded. Only present when `type` is `file`.
* `filePath` string (optional) - Path of file being uploaded, as UTF-8. Only present when `type` is `file`.
* `offset` Integer (optional) - Offset in bytes into the file. Only present when `type` is `file`.
* `length` Integer (optional) - Number of bytes of the file to upload, `-1` for the rest of the file. Only present when `type` is `file`.
* `modificationTime` Double (optional) - Expected last modification time of the file, in seconds since the UNIX epoch. Only present when `type` is `file`.
* `blobUUID` string (optional) - UUID of blob data. Use [ses.getBlobData](../session.md#sesgetblobdataidentifier) method
  to retrieve the data. Only present when `type` is `blob`.
