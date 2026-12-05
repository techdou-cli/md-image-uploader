# md-image-uploader | Markdown 图床上传

<!-- techdou-show:begin -->

[简体中文](README.md)

![Markdown 图床上传 project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Upload local images referenced by Markdown or HTML and replace their paths with hosted URLs. By default, the skill writes a separate `.uploaded.md` or `.uploaded.html` copy and preserves the original. See [SKILL.md](SKILL.md) for the agent workflow.

## What it does

- Scans inline and reference-style Markdown images, HTML `img src` and `srcset`, and CSS `url()`. It skips examples inside fenced and inline code.
- Replaces links at their original positions while preserving the rest of the document. A content-hash manifest lets later runs reuse uploads.
- Continues after missing files or individual upload failures and preserves the affected local references. The link checker identifies those references before delivery.

The [original lecture](examples/sample_lecture.md), [rewritten lecture](examples/sample_lecture.uploaded.md), and [sample manifest](examples/manifest.sample.json) show the input, output, and record format. The rewritten sample uses example CDN addresses.

## Install as an Agent Skill

Install this [Anthropic Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) in a skills directory supported by your host.

```bash
git clone https://github.com/techdou-cli/md-image-uploader.git

# Claude Code / ZCode
cp -r md-image-uploader ~/.claude/skills/
# Or use a shared location
cp -r md-image-uploader ~/.agents/skills/
```

Use Python 3.10 or newer. Install dependencies from the repository root.

```bash
python -m pip install -r requirements.txt
```

S3-compatible providers use `boto3`. For the Qiniu adapter, also install `qiniu` with `python -m pip install qiniu`. The optional `beautifulsoup4` dependency provides more robust HTML parsing.

## Quick start

Preview the image count, total size, and missing files first. Confirm the destination, upload scope, and access settings before uploading. A real upload writes to the provider and may use its quota.

```bash
# Estimate or scan, without credentials
python scripts/estimate_upload.py path/to/lecture.md
python scripts/upload_images.py path/to/lecture.md --dry-run

# Configure R2 interactively, with secret input hidden
python scripts/config_provider.py --provider r2

# Upload and write lecture.uploaded.md
python scripts/upload_images.py path/to/lecture.md --provider r2

# Check for remaining local links
python scripts/check_links.py path/to/lecture.uploaded.md
```

Directory mode recursively processes Markdown and HTML files. By default, documents in the same directory share its `.upload-manifest.json` for deduplication. Set `--manifest path/to/shared.json` to reuse a specific manifest.

```bash
python scripts/estimate_upload.py path/to/docs/ --json
python scripts/upload_images.py path/to/docs/ --provider r2
python scripts/check_links.py path/to/lecture.uploaded.md --verify-urls --strict
```

`--verify-urls` makes network requests to hosted links. On upload, use `--include-ext .png,.jpg` to restrict file types, `--json` for a machine-readable report, and `--strict` to signal upload failures in the exit status. Pass `--in-place` when you intend to overwrite the original document.

## Supported providers

| Provider | `--provider` | Dependency |
| --- | --- | --- |
| Cloudflare R2 | `r2` | `boto3` |
| Alibaba Cloud OSS | `oss` | `boto3` |
| Tencent Cloud COS | `cos` | `boto3` |
| MinIO | `minio` | `boto3` |
| Backblaze B2 | `b2` | `boto3` |
| Qiniu | `qiniu` | `qiniu` |

The default configuration is `~/.md-image-uploader.json`. Use `--config` to select another file. S3-compatible providers share an adapter with provider-specific endpoint, region, bucket, and public URL settings. R2 can also read `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_ENDPOINT`, and `R2_PUBLIC_URL` from the environment. Keep secrets in protected local configuration or environment variables.

```bash
python scripts/config_provider.py --list
```

- The [provider guide](references/providers.md) and [CLI reference](references/parameters.md) cover adapters and flags.
- [Path replacement](references/path-replacement.md) and the [manifest format](references/manifest-format.md) describe scanning and deduplication.
- The [delivery checklist](references/quality-gate.md) and [troubleshooting guide](references/troubleshooting.md) cover failed uploads and remaining local paths.

## Testing

The smoke suite uses an in-memory fake uploader to exercise scanning, URL replacement, manifest deduplication, and end-to-end examples. It needs no network access or real credentials.

```bash
python tests/smoke_test.py
```

## Project structure

The [scripts](scripts/) directory contains `upload_images.py`, `estimate_upload.py`, `check_links.py`, `config_provider.py`, the scanner, the replacer, and the manifest logic. The [providers](providers/) directory contains adapters, [examples](examples/) contains sample documents and images, and [tests](tests/) contains the smoke suite. See the [changelog](CHANGELOG.md) for release history.

## License

[MIT](LICENSE)
