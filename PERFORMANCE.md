# Orethium 0.11.0 performance report

## Current local measurements

Each measured payment uses its own nonce, transaction ID, ML-DSA-65 signature and SLH-DSA-SHA2-192f signature. Four local validators independently execute the block and issue hybrid votes. The timed interval includes nonce reads, signing, HTTP submission, validator communication, durable proposal locks, certified commits and SDK archive checks. Setup, faucet funding and independent final replay occur outside the timer. Votes are excluded from TPS. Staged parts pay no one until the last part commits. The following runs completed every plan.

| Run | Payments | Elapsed | TPS | P95 interval | Votes |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Wallet SDK and HTTP service in one process](evidence/sustained11.json) | 7,680 | 71.397 s | 107.57 | 515.33 ms | 640 |
| [Wallet SDK and HTTP service in separate processes](evidence/sustained11-dedicated.json) | 6,144 | 61.558 s | 99.81 | 908.69 ms | 512 |

The [sustained workload](tools/sustained.mjs) uses one sending wallet, 256 rotating recipients, 48 transactions per block and 32 blocks per SDK stream. The timer stops after the first complete stream reaching one minute. P95 measures intervals between block callbacks, including startup of the first signing group in each stream. All validator histories must report a common height. The test fetches every certified block, verifies all votes, executes every transaction against the previous state, checks unique IDs and nonces and reconciles all balances, supply and final state commitment.

The first run received 480 [compact proposal payloads](network/MESH.md) across three peers per proposal. The payloads totaled 911,656,170 bytes, 28.30% below the equivalent 1,271,474,250 JSON bytes. The comparison excludes TLS, framing, certificates and HTTP. Earlier runs with independently committed groups measured 129.01 and 131.32 TPS respectively. The updated SDK waits for each checked receipt to link the next group. These timings vary with local conditions and include that added work. The full 1,536-payment plans averaged 14.28 and 15.39 seconds to settle respectively. P95 in the table measures the interval between individual block receipts.

### Separate payout measurements

The [short benchmark](evidence/performance11.json) uses three trials per workload and reports the median. An atomic six-block plan of 24 individually signed payments per block measured 93.119 TPS. A different workload used [pinned payout streams](ledger/README.md), with two individually signed payout instructions per block and 2,048 recipient credits per instruction. Four successive distributions to the same 4,096 addresses totaled eight transactions and 16,384 credits per trial. Including pinned certificate and receipt checks, the median was **7.023 TPS and 14,382.916 recipient credits per second**. Each instruction shares its two signatures and one transaction ID across the full recipient list.

These are single-host measurements on an AMD Ryzen 5 7500X3D using Node 24.21.0. Earlier runs used different workloads, software or thread counts. The results cannot isolate the speedup of any one change or establish public network capacity. Solana-scale individual transaction throughput remains unproven.

### Reproduce the 0.11 workload

Run each command separately on a quiet Windows host with temporary disk and memory space for four validator journals and the read view. All three commands create isolated installations. Add `--save` to update the corresponding versioned report.

```powershell
$env:UV_THREADPOOL_SIZE = '8'
node tools/performance.mjs
node tools/sustained.mjs --wide
node tools/sustained.mjs --dedicated
```

The wide run uses a shared SDK and RPC process. The dedicated run gives the RPC process and each validator its own three-thread native pool while the SDK has eight threads. The wallet and validators still use one physical computer. The default command retains the smaller 24-transaction, eight-block workload for local comparisons.

## Historical 0.10 local run

The [0.10 local test](evidence/sustained10.json) processed 5,568 transactions in 232 blocks over 60.397 seconds. This is 92.19 TPS on one host. The p95 batch interval was 439.21 ms. It included both required signature components, HTTP and commit. The 928 votes and setup were excluded. Earlier versions used the same computer at different times. Variation between runs cannot establish an optimization speedup. The [binary reader](network/COMPACT.md) is measured separately from this JSON submission path.

The following runs used one Windows computer with four validator processes. Both suite 04 signatures were required on every transfer and vote. Validator votes do not count as payments.

| Workload | Timed payments | TPS | Measurement |
| --- | ---: | ---: | --- |
| [Sustained](evidence/sustained09.json) | 5,184 | 83.75 | 216 blocks of 24 payments, 61.899 seconds, 256 recipients, 864 votes. The 95th percentile receipt interval was 465.2 ms. |
| [Standalone servers](evidence/servers09.json) | 96 | 62.70 | Six sequential HTTP batches including signing. |
| [Private operator rehearsal](evidence/hosts09.json) | 96 | 58.25 | Signed endpoint plan, loopback and six links. Including setup and recovery, 133 payments were verified. |

The sustained test covers signing through commit. It excludes setup, faucet and final replay. Its result is below the earlier 24-payment run. Single runs cannot establish the cause of that difference or predict performance on a public network. The operator exercises have different timing boundaries and traffic patterns.

Use `node tools/sustained.mjs`, `node network/server-check.mjs` and `node network/server-check.mjs --private-rehearsal` separately for new baselines. All three commands use disposable test networks.

## Historical 0.6.0 performance report

**The two sustained runs finalized 99.34 and 106.67 signed transfers per second on one computer.** Both ran for just over one minute. The larger batches delivered more transfers per second and a longer wait between block receipts. Each configuration had one sustained run. These observations do not establish a maximum rate, a long-term service level or public network capacity.

## Sustained transfers

| Recorded run | Transfers per block | Measured blocks | Transfers | Elapsed | TPS | P95 receipt interval | Votes excluded |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Standard](evidence/sustained.json) | 24 | 256 | 6,144 | 61.847 s | 99.34 | 401.86 ms | 1,024 |
| [Large](evidence/sustained-40.json) | 40 | 168 | 6,720 | 62.995 s | 106.67 | 576.22 ms | 672 |

The [sustained test](tools/sustained.mjs) uses one funded sender and 256 distinct recipient addresses in rotation. Each payment moves 0.001 test OTH, consumes its own nonce and has its own transaction ID. Each suite 04 transaction and vote requires ML-DSA-65 and SLH-DSA-SHA2-192f signatures. Four local validators certify every measured block. The protocol requires a minimum of three votes.

The timer includes building groups of eight blocks, status and nonce reads, signing, HTTP submission, local validator communication, execution, voting and journal commits. It stops after the first complete group that reaches at least 60 seconds. Key generation, network startup, faucet funding and post-run replay are outside the timer. The sender uses the Node SDK without a separate simulation or browser interaction.

TPS equals the number of distinct finalized transactions divided by elapsed seconds. P95 uses the nearest rank among intervals between successive block callbacks, counting the first interval from timer start. It measures the pace of receipts. An individual payment can spend a different amount of time in the signing queue and awaiting confirmation.

After timing, the test reads each block, verifies its certificate, replays the ledger and compares measured hashes, nonces, amounts, recipient order, unique IDs, account balances, supply, state root and final tip. It also checks that all four validators report the same height and three peer links each. The saved JSON contains summaries. Repeating the test generates fresh keys and a new history.

## Short trials and standalone servers

The [short test](tools/performance.mjs) starts a fresh four-validator installation for every trial. It measures the first status and nonce reads through the last HTTP commit and verifies the snapshot afterward. The three rates below come from the [recorded trials](evidence/performance.json). Each median uses the middle rate, and each P95 pools the receipt intervals from all three trials for that workload.

| Suite 04 workload per trial | Signed transactions | TPS by trial | Median TPS | P95 interval |
| --- | ---: | --- | ---: | ---: |
| 4 blocks × 8 transfers, sequential batches | 32 | 41.881, 42.681, 44.989 | 42.681 | 261.57 ms |
| 6 blocks × 24 transfers, signing overlaps commit | 144 | 77.431, 79.159, 80.794 | 79.159 | 348.64 ms |
| 4 blocks × 1 payout to 2,048 addresses | 4 | 5.650, 5.434, 4.781 | 5.434 | 215.49 ms |

**One payout is one transaction.** Four atomic `multiTransfer` instructions each credit the same 2,048 distinct addresses, making 8,192 recipient credits per trial. The median was **11,128.372 credits per second** and **5.434 TPS**. Each recipient shares a transaction ID and signature pair with the rest of its payout. The test uses prepared, signed transactions submitted directly. The interactive wallet adds user review and simulation.

The [0.5 suite 03 sample](evidence/hybrid-benchmark.json) reached **5.94 TPS** for the same 32-payment shape. Suite 04 reached **42.68 TPS** on that shape. This comparison spans releases and compares one older trial with a three-run median. The older report omits worker pool size. The difference cannot be attributed solely to a signature parameter change. The separate [historical ring benchmark](evidence/throughput.json) used ML-DSA alone and excluded HTTP.

The [standalone server check](network/server-check.mjs) used four separately initialized servers, four payer and merchant pairs and rotating HTTP entry points on one host. After two warm-up batches, six sequential batches of 16 finalized **96 payments in 1.867 seconds, or 51.41 TPS**, including signing. The [report](evidence/servers.json) records a separate proposer outage, a three-vote commit and recovery to four matching tips. Setup, enrollment, warm-up, the outage and post-run verification fall outside the timing window.

## Where the time and bytes go

The [SDK](sdk/index.mjs) signs the next batch while the current one commits. Only one submission per stream is in flight. This borrows the idea of overlapping work on consecutive batches. Solana describes pipelining across stages of validator processing, a different location in the system. [Solana’s transaction processing unit overview](https://solana.com/news/pipelining-in-solana-the-transaction-processing-unit)

The `f` parameter sets favor signing speed and `s` sets favor compact signatures. SLH-DSA-SHA2-192f adds 35,664 signature bytes, compared with 7,856 for SLH-DSA-SHA2-128s. Both Orethium bundles also include 3,309 ML-DSA-65 signature bytes and one suite byte. [FIPS 205, Table 2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf), [FIPS 204, Table 2](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf)

| [Wire format](ledger/ENVELOPES.md) | Public bytes | Signature bytes | Base64 public characters | Base64 signature characters |
| --- | ---: | ---: | ---: | ---: |
| Suite 03 | 1,985 | 11,166 | 2,648 | 14,888 |
| Suite 04 | 2,001 | 38,974 | 2,668 | 51,968 |

The complete measured blocks, serialized once as UTF-8 JSON with votes, totaled 391,490,627 bytes for 24-transfer blocks and 404,868,203 bytes for 40-transfer blocks. That averages 62.23 and 58.84 KiB per transfer respectively. Larger batches spread the cost of four votes across more transfers. Those figures exclude HTTP and TLS overhead, network replication and database storage overhead.

## Comparison with recorded Solana activity

The [saved RPC response data](evidence/solana-sample.json) covers five 60-second samples from Solana’s public mainnet endpoint. Summing `numNonVoteTransactions` gives 615,528. Dividing by the combined `samplePeriodSecs` of 300 yields **2,051.76 non-vote transactions per second**. The individual intervals ranged from 1,912.45 to 2,186.28 TPS. The record includes slot identifiers but no wall-clock capture time. This is a historical observation. A fresh request will return a different window. [Solana RPC field definitions](https://solana.com/developers/docs/rpc/http/getrecentperformancesamples)

Orethium’s fastest sustained local result was below this observed rate. Solana’s counter covers a public network with a mixture of transaction types. It does not identify how many were successful direct payments or include the local time a wallet spent signing. Orethium measured one synthetic sender, a fixed committee, local loopback transport and test balances. Neither result is a controlled comparison of two networks under identical conditions. Recipient credits and votes cannot be substituted for transaction counts.

To request five new intervals, send this read-only JSON-RPC body to the `url` in the saved sample using HTTP POST. Check that each `numNonVoteTransactions` is present and numeric before summing. Missing values cannot be treated as zero. [Solana’s getRecentPerformanceSamples method](https://solana.com/developers/docs/rpc/http/getrecentperformancesamples)

```json
{"jsonrpc":"2.0","id":1,"method":"getRecentPerformanceSamples","params":[5]}
```

## Reproduce locally

The sustained and short suite 04 runs used Node.js 24.21.0 and an AMD Ryzen 5 7500X3D with 12 logical processors. The Node worker pool was set to eight. Run these commands separately from the project root in PowerShell on an idle machine. The temporary journals and replay require additional disk space and memory.

```powershell
$env:UV_THREADPOOL_SIZE = '8'
node tools/performance.mjs
node tools/sustained.mjs
node tools/sustained.mjs --large
```

The commands print fresh JSON. Only add `--save` to replace the corresponding recorded report. The [suite 03 compatibility script](tools/hybrid-benchmark.mjs) and the standalone server test print their own reports. The recorded worker pool setting for these two older measurements is unknown. Use a fresh shell if you want the host default.

```powershell
node tools/hybrid-benchmark.mjs
node network/server-check.mjs
```

Recalculate the saved figures without starting a network or contacting an external service.

```powershell
foreach ($run in 'sustained', 'sustained-40') {
  $report = Get-Content -Raw "evidence/$run.json" | ConvertFrom-Json
  [Math]::Round(1000 * $report.payments / $report.elapsedMs, 2)
}
$samples = (Get-Content -Raw evidence/solana-sample.json | ConvertFrom-Json).samples
$transactions = ($samples | Measure-Object numNonVoteTransactions -Sum).Sum
$seconds = ($samples | Measure-Object samplePeriodSecs -Sum).Sum
[Math]::Round($transactions / $seconds, 2)
```

The running preview exposes `GET /api/performance` and JSON-RPC `oth_recentPerformance`. Both use a rolling 60-second window of finalized block timestamps including idle time. The elapsed-time benchmarks above use their own timers. Additional evidence would require repeated longer runs, multiple physical hosts, realistic network delays, many concurrent senders and a mix of applications and account contention.
