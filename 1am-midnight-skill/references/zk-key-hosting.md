# ZK Key Hosting

## Structure

Compile your Compact contract, then host the generated keys on any CDN:

```
your-cdn.com/contract/compiled/your-contract/
  keys/
    circuitName.prover      (2-10 MB each)
    circuitName.verifier    (2 KB each)
  zkir/
    circuitName.bzkir       (1-3 KB each)
```

## FetchZkConfigProvider URLs

The SDK fetches keys on demand:
- `{baseURL}/keys/{circuitId}.prover`
- `{baseURL}/keys/{circuitId}.verifier`
- `{baseURL}/zkir/{circuitId}.bzkir`

## Requirements

- CORS: `Access-Control-Allow-Origin: *`
- Content-Type: `application/octet-stream`
- HTTPS required
- Total size typically 10-50 MB per contract

## Hosting Options

1. **Vercel** — add keys to `public/` directory
2. **Cloudflare Pages** — static site with keys
3. **S3 + CloudFront** — for production scale
4. **GitHub Pages** — for open source projects

## Compiling Contracts

```bash
# Install Compact compiler
compact compile +0.28.0 src/your-contract.compact src/managed/your-contract

# Keys are generated in the managed output directory
```

Use `CompiledContract.withCompiledFileAssets('your-contract')` to reference them.
