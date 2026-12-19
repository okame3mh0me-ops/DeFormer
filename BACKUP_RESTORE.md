# DeFormer backup / model restoration
Snapshot: 2026-12-19. Upstream: https://github.com/facebookresearch/DeFormer
Source commit: `5adac7a7b51dab825457565a207fcfaae3d838cd`.

The `main` branch remains an unchanged upstream copy. The four released weights (v1.0.0) are not committed to Git; the separately retained model backup contains 23 binary parts, plus the license, README, checksums and `restore_models.py`. The cloud folder is private; its URL is intentionally not included in this public fork.

| Checkpoint | Bytes | Parts | SHA-256 |
|---|---:|---:|---|
| deformer_s.pt | 184163829 | 2 | b29e871046261030f0d8a589d7d5f6db57b5779897cd9c0c4ede0c9f18dd2718 |
| deformer_m.pt | 610106807 | 7 | 71e7349625f591af13ecfb2a6dee3411f80609be7066bb278826ef0952d6f7ae |
| deformer_paper.pt | 623316505 | 7 | 817259d48fdd71925e966dde29cfc5a0f018b7733fe054d60080de37d0ad8b81 |
| deformer_paper_adv.pt | 623319872 | 7 | 5e7c18ff9bf9c1b5e515fb752f804f79cd1b717744fa0323ab06a58f7609ae98 |

Each file is split into numbered `.part01`, `.part02` etc. of up to 100,000,000 bytes. Download all parts for the desired model along with the private backup's restoration script and checksum list, put them in the same directory and run:

```sh
python restore_models.py
```

It concatenates the parts and verifies the official SHA-256. Then follow the upstream README to install the environment and run inference. Model execution was not tested by this backup procedure.

Official weights: https://huggingface.co/facebook/DeFormer
License: CC BY-NC 4.0; preserve attribution and license notices and use non-commercially.
