# Reproducing The QRMI And QDMI Comparison

This document says how the comparison in
[`qrmi-qdmi-analysis.md`](./qrmi-qdmi-analysis.md) is run: what is needed, the
order of the steps, and how an observation becomes an entry on an axis. It
describes the procedure. The observations are in the analysis, and what follows
from them is in [`qrmi-qdmi-resolution.md`](./qrmi-qdmi-resolution.md).

What the procedure produces is specific to the library versions, the device,
and the network path between them. Record all three with every run.

## What Is Needed

- A QFw installation (`openQSE/QFw`) that includes the shim QPM,
  `services/svc_lib_qpm`, and both libraries: QRMI, and QDMI through MQT Core
  with the QDMI device library for the target. `openQSE/QFw-SLURM-Cluster`
  provides one in containers.
- One device that both interfaces can reach. It is described once, in QFw's
  device-access file, with its provider, its endpoint, and both libraries
  listed for it. `examples/qfw_shim_device_access.yaml` in QFw is a template.
- A credential for that device, given to QFw through its credential file and
  never on a command line.
- QPU time for step 4. The other steps submit no circuit.

The analysis used the 20-qubit IQM device at ORNL. Access to it is described
in `IQM-ACCESS.md` in `openQSE/QFw-SLURM-Cluster`. That document is specific to
one site.

## The Steps

1. **Pin the versions and write them down.** Every observation is recorded
   against the versions in the analysis's "Versions Under Comparison" table. A
   finding with no version cannot be rechecked.

2. **Check that both paths describe the same device.** In the cluster, submit
   `shared-dir/shim-smoke.sbatch` as an ordinary user, with the device's URL
   and token in `QFW_QC_URL` and `QFW_API_KEY`. It runs introspection through
   each library and compares the normalized records. For the ORNL device a
   passing run ends with:

   ```
   [shim-smoke] live qdmi -> qhw-device-v1 (20 qubits) + qhw-coupling-v1 (30 edges)
   [shim-smoke] live qrmi -> qhw-device-v1 (20 qubits) + qhw-coupling-v1 (30 edges)
   [shim-smoke] cross-library: QDMI and QRMI agree on qhw shape (20 qubits, 30 edges)
   ```

   Agreement here is not a finding. It shows that both paths work, so that a
   difference seen later is not the artifact of a broken path.

3. **Measure introspection, cold and repeated.** From an activated QFw
   installation:

   ```bash
   source "${QFW_INSTALL_PREFIX}/bin/qfw-activate" --venv "${QFW_VENV}"
   cd "${QFW_SHARE_DIR}/examples"
   python -u measure_shim_introspection.py --repeat 5 --warm-iterations 10 --count-connections
   ```

   By default it measures three paths: QRMI, QDMI, and QFw's own IQM client,
   which calls the vendor's client directly. The third is a control. It shows
   what the provider makes available before an interface decides what to keep.
   Each cold sample runs in a fresh process, because both drivers cache. The
   script refuses to report a timing for a call that returned no qubits. For
   another device, name it with `--device-id` and the paths with
   `--libraries`.

4. **Run the canonical circuit and measure execution.** This uses QPU time:

   ```bash
   python -u measure_shim_execution.py --repeat 2 --count-connections
   ```

   The circuit is one qubit, an X gate and a measurement, at 10 shots. In the
   recorded runs every path returned `{'1': 10}`, in the same `qhw-result-v1`
   record. The script reports preparation, submit, wait, fetch and total for
   each path and, on Linux, the connections each opened. Read `wait` with
   care: it includes time in the provider's queue, which neither interface
   reports separately.

   Add `--json` to either script to keep the raw record. Records and the
   conditions they were taken under are kept in `examples/measurements/` in
   QFw.

5. **Record each observation on its axis.** Each axis in the analysis has
   three parts: how QRMI behaves, how QDMI behaves, and what the difference
   means for a portable caller. An observation is written down with the
   version it was seen against and with its kind of evidence: seen in a run,
   required by the integration, or read in the specification or source. Four
   rules came out of doing this:

   - Attribute a finding to an interface only when its specification or
     headers show the same behavior. Otherwise it is a property of one
     implementation, and the analysis says so.
   - Check a negative result against the interface definition before recording
     it. A silent fallback in the caller looks exactly like a missing
     capability. One finding against QDMI was traced to the shim's own driver
     this way and corrected.
   - Read source at the upstream tag that matches the installed version, not
     in a local checkout. The two can differ.
   - Cite source by symbol or function name, not by line number. Line numbers
     did not survive one release.

6. **Recheck when either library releases.** Read the whole changelog, not
   only the entries that look relevant. Repeat steps 2 to 4 where a measured
   path changed, and recheck every axis. Where a finding no longer holds, the
   axis says what changed and at which version. It does not present the new
   state as though it had always held. Then update the versions table.

## Where The Pieces Are

| Piece | Where |
|---|---|
| The shim, its drivers and its normalizers | `openQSE/QFw`, `services/svc_lib_qpm` |
| The introspection check through both libraries | `openQSE/QFw-SLURM-Cluster`, `shared-dir/shim-smoke.sbatch` |
| The two measurement scripts | `openQSE/QFw`, `examples/measure_shim_introspection.py` and `examples/measure_shim_execution.py` |
| The measurement records and their conditions | `openQSE/QFw`, `examples/measurements/` |
| The same checks through the QPM service | `openQSE/QFw`, `examples/qfw_shim_smoke.sh`, described in `examples/README.md` |
| Access to the ORNL IQM device | `openQSE/QFw-SLURM-Cluster`, `IQM-ACCESS.md` |

## Limits

- The steps are written as they were run for the IQM target in August and
  September 2026. The scripts and their options were checked against QFw at
  `0c6c7c4` (8 September 2026) and at `ab6e9f7` (9 December 2026). The steps
  were not run again for this document.
- The measurement scripts call the shim's drivers in the same process, so
  QFw's runtime is not in their timings. `qfw_shim_smoke.sh` exercises the
  same calls through the QPM service.
- The published timings were taken over a tunnel from outside the device's
  network. That enlarges every per-connection difference.
- One device from one provider. A second target would repeat steps 1 to 6
  with its own device entry.
