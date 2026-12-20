# MorphForge

Direct 3D outfit fitting for Windows x64. Fits clothing meshes (FBX, glTF, GLB, VRM) onto a rigged target avatar without needing the original source avatar or pair-specific conversion profiles.

- **Windows x64 binary (`v1.0.0`):** https://github.com/osukeaso/morph-forge/releases/tag/v1.0.0 (`MorphForge.exe`)
- **Buy Pro key (Card / Apple Pay, $24):** https://framepulse-8k.pages.dev/checkout?product=morph-forge&tier=pro
- **Instant offline Pro key (Base USDC):** https://polar-license-worker.x402-arbitrage-node.workers.dev/buy?product=morph-forge

![MorphForge synthetic comparison](comparison.gif)

## How it works

1. **Rest alignment**: Matches humanoid skeletons with a Hungarian cost matrix, 2-bone IK, and SVD/DQS rest-pose alignment (experimental Laplacian-diffusion axis estimate for unrigged meshes).
2. **Layered clearance**: Evaluates signed distance against a `parry3d-f64` BVH from inner to outer layers (`min` composition) and solves a cotangent-Laplacian + 3×3 SVD + log-barrier objective with sparse-Cholesky-preconditioned L-BFGS.
3. **24-pose skin-weight repair**: Transfers surface barycentric weights, runs LBS across 24 poses (arms down, sit, crouch, twists, reaches, bow), projects up to 4 bone weights onto the simplex, and fixes penetrations via constrained QP. Transports normals/tangents in SO(3) and bakes matching blendshape deltas.

## Usage

```powershell
.\MorphForge.exe demo --report demo-check.json --gif demo-compare.gif
.\MorphForge.exe fit Avatar.fbx Shirt.fbx Jacket.fbx --mm 1.5 --report check.json
.\MorphForge.exe fit Avatar.fbx Shirt.fbx Jacket.fbx --key .\license.key --out .\Fitted
.\MorphForge.exe gui
```

## Synthetic benchmark

2-layer outfit (336 vertices per layer, T-pose garment on 24-bone A-pose body) — full data in [`audit.json`](audit.json):

- Resting penetrations: `336 -> 0` (inner, 8.88 mm max depth), `336 -> 0` (outer, 8.90 mm max depth)
- 24-pose check (`16,128` vertex-pose pairs): `0` penetrations, `0.000000 mm` max intrusion, `0.752 mm` min clearance
- Faulty skinning injection test: `77 -> 0` dynamic penetrations

## Demo vs Pro

- **Free demo**: full fitting, 24-pose clearance check, blendshape preview, JSON report, and 5-second mannequin comparison GIF.
- **Pro ($24 / ¥2,800 one-time, offline Ed25519 key)**: binary FBX 7.4 export for outfits that pass validation. Try your actual files in the demo before purchasing.
