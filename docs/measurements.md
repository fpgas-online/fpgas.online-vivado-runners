# Measurements

Taken on a desktop PC (Intel i7-8700, 12 threads, 31 GiB RAM) with Vivado 2025.2.

## Vivado peak memory

fpgas.online-test-designs at d945d88, 3 October 2026.

| Design | Part | Peak RSS (GiB) | Wall time |
|---|---|---|---|
| acorn-pcie cle-215+ | xc7a200t | 3.10 | 8 min 23 s |

Peak RSS is that of the largest single process. Slot memory: the peak and 4 GiB, rounded up to a multiple of 4, is
8 GiB. The default stays at 16 GiB, which leaves room for a larger design.

## Vivado disk size

`image/build_vivado_disk.py`, 3 October 2026.

| Contents | Size (GiB) | A bitstream builds from it |
|---|---|---|
| Full `/opt/Xilinx/2025.2` | 17.3 | not tested |
| Without `Vitis`, `data/xsim`, `data/simmodels` | not measured | not tested |

Default: full. `--exclude` is there for a smaller disk; nobody has yet shown that a design builds from one.

## uv without PyPI

fpgas.online-test-designs at 6fffe89 with uv 0.12.10, 8 October 2026. Each row is `uv sync --frozen --extra build`
through `tools/allowlist_proxy.py`, which lets GitHub through and refuses everything else.

| Run | Result | Hosts denied |
|---|---|---|
| Cache warmed with `--no-install-project`, same lock | failed: no `hatchling` to build the project with | pypi.org |
| Cache warmed with the whole sync, same lock | ok | none |
| The same cache with one git dependency's wheel (`litex`) removed | ok: rebuilt from the cached source | none |

Consequence: `image/provision.py` warms the cache with a sync that builds the project. Only a new or bumped PyPI
package, or a git dependency whose build backend is not in the cache, needs a new image.
