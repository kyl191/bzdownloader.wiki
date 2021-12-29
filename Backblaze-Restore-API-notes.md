# Restores
You can tell this was built earlier because it uses HTTP forms and XML instead of JSON like the auth part. /u/brianwski [has called out the age in the past, noting that the official downloader doesn't use byte ranges because the byte range RFC was only introduced 6 years _after_ the downloader was released](https://www.reddit.com/r/backblaze/comments/qti90m/why_is_the_restoring_process_so_bad/hkkyjh9/).

## Fetch the list of restores
For some reason it passes the authToken in both the Authorization header _and_ the `bz_v5_auth_token` form field.

Some of the sent fields aren't required, determined those by trial and error.

Most of the auth fields with `none` are still needed - there's a HTTP 500 error if you don't include them.

I'm a bit concerned about the implications of the `enc_pass_key` field in the response - is it being thrown into a shared store somewhere, eg Redis? Why would this be persisted beyond the restore file creation? Are the restore files themselves encrypted on disk?

Request:
```
POST https://ca001.backblaze.com/api/restoreinfo HTTP/1.1
Host:	ca001.backblaze.com
User-Agent:	backblaze_agent/8.0.1.567
Accept:	*/*
Authorization:	5_001-<long blob>
Content-Length:	1176
Content-Type:	multipart/form-data; boundary=------------------------c20abd2f9f4b9cac

--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="version"
8.0.1.567
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="hexemailaddr"
<email address converted to hex>
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="hexpassword"
none
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="twofactorverifycode"
none
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="hexsecondfactor"
none
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="bz_auth_token"
none
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="bz_v5_auth_token"
5_001-<long blob>
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="bzsanity"
7e33
--------------------------c20abd2f9f4b9cac
Content-Disposition: form-data; name="bzpostp"; filename="bzdatap.zip"
Content-Type: binary
dummy
--------------------------c20abd2f9f4b9cac--
```

Response:
```
<?xml version="1.0" encoding="UTF-8"?>
<content>
  <response result="true" reason="none"/>
  <restore date="<redacted>" missing_chunk="false" predicted_restore_time="-1" finished_date_hr="<redacted>" finished_date="<redacted>" rid="<redacted>" type="file" locale="en_US" dest="/bzrestore/restore-sac0-0004/16/<hguid>/<rid>" processed_time_sec="14" path="/bzapp/bzrestore/restore-sac0-0004/16/<hguid>/<rid>/<zipfile>" enc_pass_key="<redacted>" last_backup_time="now" host="<redacted>" serverhost="restore-sac0-0004" tracking_number="" state="available" hguid="<redacted>" num_of_files_copied="1" has_host_key="true" interrupt_reason="" file_transfer_time_sec="14" zipfile="<redacted>" method="zip" os="win32" is_mobile="false" submitted_by_group_admin_account_id="" num_of_files="1" display="true" zipsize="49495" is_save_to_b2="false" user_ip_addr="<redacted>" top_level_drive_name="Macintosh HD" baseURL="https://tree-sac0-0003.backblaze.com" carrier="" account_id="<redacted>" display_filename="<filename>.zip" selected_size="49317" size="49317" restore_in_progress="false" cluster_num="001" date_hr="<redacted>" utf8pathcount="0" last_update="<redacted>" bz_auth_token="1_<long blob>">
    <billing/>
    <shipping/>
  </restore>
</content>
```

## Fetch the content
Key things are the `request_firstbyteindex` and `request_numbytes` - this controls the chunking. It works with single bytes (`request_numbytes` = 1)

The host to use is determined from the `serverhost` field in the restore request, _not_ `baseURL`.

The value of `hexpassword` is just `null`, but encoded. More tech debt I'm assuming.

authToken is again provided as a header & a form field.

Request:
```
POST https://restore-sac0-0004.backblaze.com/api/restorezipdownloadex HTTP/1.1
Host:	restore-sac0-0004.backblaze.com
User-Agent:	backblaze_agent/8.0.1.567
Accept:	*/*
Authorization:	5_001-<long blob>
Content-Length:	1320
Content-Type:	multipart/form-data; boundary=------------------------b528e4191b9bd965
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="version"
8.0.1.567
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="hexemailaddr"
<email address converted to hex>
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="hexpassword"
4e554c4c
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="bz_v5_auth_token"
5_001-<long blob>
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="bzsanity"
7e33
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="hguid"
<redacted>
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="rid"
<redacted>
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="request_firstbyteindex"
0
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="request_numbytes"
49495
--------------------------b528e4191b9bd965
Content-Disposition: form-data; name="bzpostp"; filename="bzdatap.zip"
Content-Type: binary
dummy
--------------------------b528e4191b9bd965--
```

Response:
Binary blob with some metadata wrapping

# Chunk metadata
Every chunk seems to have 80 bytes of metadata included - even if it's just a request for a single byte.

There's a 24 byte header, and a 56 byte footer.

## Header
`bzftp001t_aaaaaabzftp002<chunk data commences>...`

I'm not sure what significance `t_aaaaaa` has, but it hasn't appeared to change even when there's more than one chunk in the file.

I'm going to go with "old tracking field that hasn't been removed".

`bzftp00n` just seem to be field names, possibly acting as sentinel values?

## Footer
`...<data ends>bzftpsha<40 character sha1sum>bzftpend`

Example: `...<data ends>bzftpsha41092ac06fea8e5f7b474e284b00c65bdec5ba72bzftpend`

I'm assuming the server calculates the sha1sum as it streams the content, and that's why it has to be on the end of the data instead of a header in the response.

`bzftpend` appears to be a sentinel value to indicate the end of the stream.
