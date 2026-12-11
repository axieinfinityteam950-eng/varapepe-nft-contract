VARA PEPE NFT Hub — batch-capable contract source release package

Target WASM SHA-256: 5c31b66075ce0ff84bd944cfed486d9fc780705004555f1ba26804c791940e3c
Target IDL SHA-256: 92a48998f65e1ffaeb2905354b1df1bcc5e98cbd9a149e91c8501f566c1c1fdc
Contains archived local source, Cargo locks, build scripts, interface, GPL text and third-party notices. Local license grant is effective on authorized publication by the rights holder. Existing third-party terms and exceptions remain applicable.

Two Windows-only archives (winapi-i686-pc-windows-gnu and winapi-x86_64-pc-windows-gnu, both 0.4.0) are not redistributed here because their notice provenance was unresolved; they were absent from the examined Apple Silicon and WASM target graphs. They remain in Cargo.lock. The staging script retrieves them directly from crates.io for local resolution, verifying the locked checksums. No other dependencies are fetched by the staging script.

Build: Python 3.11+; run python3 prepare-build.py to check archive integrity, then python3 prepare-build.py --stage /new/path and bash /new/path/build-local.sh on the recorded Apple Silicon toolchain. Staging needs network access for the two excluded packages. Exact binary reproduction from this package has not been demonstrated; the build script reports and rejects differences. No independent audit or legal clearance is asserted. The contract has admin-controlled financial activation; keep financial execution disabled during the mint-only launch. Sails upstream notice and manifest licensing declarations differ; retained notices do not constitute legal certification.

This package does not include artwork, private logs, website code, wallet credentials or the compiled WASM. Maintain a public source link alongside the deployed program identity and keep source available.
