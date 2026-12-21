# snakemake-storage-plugin-http

Snakemake storage plugin for downloading input files from HTTP(s).

HTTP requests identify this plugin in the `User-Agent` header. To identify your
workflow and give dataset providers a contact URL, set
`--storage-http-user-agent 'MyWorkflow/1.0 (+https://example.org/contact)'`.
