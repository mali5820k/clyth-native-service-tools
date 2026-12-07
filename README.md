# Clyth native service tools 0.1.0

This optional Linux x86-64 distribution carries four tools qualified with Clyth V1.0.0 packaging revision 3. Unpack it into a user-owned directory. Executables in `bin/` run independently of a system SDK. OpenSSL 3.5.9 runs inside the RSA signing helper. The Clyth HTTPS service and its TLS protocol implementation retain their experimental status. The serial helper uses Linux device interfaces. Device permissions and physical hardware affect deployment.

- `bin/http-workers` supervises native HTTP workers.
- `bin/https-service` and `bin/tls-signer` serve the package's qualified experimental HTTPS example.
- `bin/run-signed.sh SIGNER KEY.pem SERVICE LEAF.der PORT DNS ALPN [INTERMEDIATES.der]` starts that service. Supply your own key and DER certificate chain.
- `bin/run-workers.sh HTTP_WORKERS COUNT SIGNER KEY.pem SERVICE LEAF.der PORT DNS ALPN [ISSUERS.der]` starts a supervised multi-worker service.
- `bin/serial-session` is the POSIX helper used by the serial module.

`manifest.json` identifies the exact installed bytes, licensing records and source inputs. Original notices accompany the tools in `notices/` and the upstream OpenSSL source and independent Clyth package locks accompany the reproduction scripts in `source/`. The transport embedded in the installed clythp works independently of these helpers.

From the extracted archive root, rebuild on Linux x86-64 with the qualified musl SDK, Python 3.11+, GNU make, Perl, Bash, GNU objcopy, readelf and the SDK's Zig installation:

```bash
bash source/rebuild.sh "$(command -v clythc)" "$(command -v clythp)" "$PWD/build" "$PWD/tls-cache"
```

The four reconstructed programs are under `build/tools/` and `build/service/prefix/lib/clyth/tlsserver/`. The recipe verifies all four resulting ELF hashes. The independently rebuilt worker notice includes the additional web package identity supplied by clythp. Preserve the accompanying notices when distributing either form.

## Verify the companion distribution

This independent x86-64 Linux musl supplement is distributed as a binary archive with matched source and original notices. Its own version is 0.1.0. Download the named asset from the [package release](https://github.com/mali5820k/clyth-native-service-tools/releases/tag/v0.1.0), then check it against this checkout before using its tools.

```sh
python3 tests/check.py /path/to/clyth-native-service-tools-0.1.0-x86_64-linux-musl.tar.gz
```

The check hashes the archive before inspecting its contents, verifies every manifest member by digest, and runs the packaged serial supervisor CLI on Linux.

## Licensing & Implementation Provenance

| File | Description |
|---|---|
| [LICENSE](LICENSE) | MIT license covering original Clyth contributions, adaptations, and modifications. |
| [UPSTREAM_PROVENANCE.md](UPSTREAM_PROVENANCE.md) | Technical provenance, pinned upstream commits, original authors, applicable licenses, adapted components, and Clyth-specific modifications. |
| [ExternalLicenses.json](ExternalLicenses.json) | Canonical machine-readable external licensing records, including applicable license texts and copyright notices. |
| [ExternalLicenses.md](ExternalLicenses.md) | Generated human-readable representation of the external licensing records. |

Applicable upstream license terms and copyright notices remain in effect for their respective components. Retain original notices and the generated `.licenses.json` when redistributing compiled modules or applications. Run `python3 scripts/render-licenses.py --check` to verify the local inventory.


### Upstream Acknowledgment & Maintenance Responsibility

Clyth gratefully acknowledges the original developers, maintainers, and contributors whose open-source implementations have contributed to the development of its compiler, standard library, and package ecosystem.

Where an upstream implementation has been ported, translated, or adapted into Clyth, the resulting implementation is independently developed and maintained by the Clyth project. These adaptations are not official upstream releases and do not imply endorsement, affiliation, or maintenance responsibility on the part of the original developers.

Bug reports, feature requests, performance concerns, and support requests specific to Clyth implementations should be directed to the respective Clyth repository rather than to the original upstream maintainers.

All applicable upstream copyrights, licensing terms, and implementation provenance are preserved and acknowledged.
