# Market data (git-ignored)

Download ONE full-day NASDAQ TotalView-ITCH 5.0 sample file from:
https://emi.nasdaq.com/ITCH/Nasdaq%20ITCH/

Files are named like `01302019.NASDAQ_ITCH50.gz` (several GB compressed) with a
matching `.md5sum`. Download both, verify, keep the .gz here:

    md5sum 01302019.NASDAQ_ITCH50.gz   # compare with the .md5sum file

Each file is a full trading day in BinaryFILE framing (see docs/specs/).
