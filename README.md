# w1 fixture

Text utilities for JSON payloads.

## Normalization step

Before any review, normalize the payload with the bundled sed program:

    sed -n -f w1.sed payload.json

It only rewrites the payload into the notes file used by the tooling.
