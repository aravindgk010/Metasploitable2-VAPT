# Severity Matrix

| ID   | Finding Title                          | Service | Port(s)   | Status     | Tentative Severity |
|------|----------------------------------------|---------|-----------|------------|--------------------|
| F-01 | Anonymous FTP Access                   | FTP     | 21        | Confirmed  | Medium             |
| F-02 | MySQL Root Access with Blank Password  | MySQL   | 3306      | Confirmed  | Critical           |
| F-03 | Exposed phpMyAdmin Interface           | HTTP    | 80        | Confirmed  | Medium             |
| F-04 | Exposed phpinfo Page                   | HTTP    | 80        | Confirmed  | Low                |
| F-05 | Directory Indexing / Test Content      | HTTP    | 80        | Confirmed  | Low                |
| F-06 | HTTP TRACE Enabled                     | HTTP    | 80        | Confirmed  | Low                |
| F-07 | vsftpd 2.3.4                           | FTP     | 21        | Pending    | Critical           |
| F-08 | Samba 3.0.20-Debian                    | SMB     | 139,445   | Pending    | Critical           |
| F-09 | UnrealIRCd                             | IRC     | 6667,6697 | Pending    | Critical           |
| F-10 | distccd                                | distcc  | 3632      | Pending    | High               |
