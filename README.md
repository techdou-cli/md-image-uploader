# md-image-uploader | Markdown 图床上传

<!-- techdou-show:begin -->

[English](README.en.md)

![Markdown 图床上传 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

批量上传 Markdown 或 HTML 文档引用的本地图片，并把文档中的路径换成图床链接。默认生成 `.uploaded.md` 或 `.uploaded.html` 副本，原文保留。Agent 入口见 [SKILL.md](SKILL.md)。

<a id="what-it-does"></a>
## 功能

- 扫描 Markdown 行内图片、引用式图片、HTML 的 `img src` 和 `srcset`，以及 CSS 的 `url()`。代码围栏和行内代码里的示例会跳过。
- 按原文中的链接位置替换路径，保留其余文档内容。用内容哈希清单复用已上传的文件。
- 缺失图片或单张上传失败时继续处理其他文件，并保留受影响的本地引用。交付前用链接检查器找出这些残留项。

[原始讲义](examples/sample_lecture.md)、[改写后的讲义](examples/sample_lecture.uploaded.md)和[清单样例](examples/manifest.sample.json)展示了输入、输出和记录格式。改写样例使用示例 CDN 地址。

## 安装

这是一个 [Anthropic Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills)，可放入宿主支持的技能目录。

```bash
git clone https://github.com/techdou-cli/md-image-uploader.git

# Claude Code / ZCode
cp -r md-image-uploader ~/.claude/skills/
# 或使用共享目录
cp -r md-image-uploader ~/.agents/skills/
```

需要 Python 3.10 或更新版本。在仓库根目录安装依赖。

```bash
python -m pip install -r requirements.txt
```

S3 兼容服务使用 `boto3`。七牛适配器另需 `qiniu`（`python -m pip install qiniu`）。可选依赖 `beautifulsoup4` 用于更稳健的 HTML 解析。

<a id="quick-start"></a>
## 快速开始

先预览图片数量、总大小和缺失文件，再确认目标图床、上传范围和访问范围。正式上传会写入目标存储，可能占用服务配额。

```bash
# 预估或扫描，无需凭证
python scripts/estimate_upload.py path/to/lecture.md
python scripts/upload_images.py path/to/lecture.md --dry-run

# 交互式配置 R2，输入密钥时不回显
python scripts/config_provider.py --provider r2

# 上传并生成 lecture.uploaded.md
python scripts/upload_images.py path/to/lecture.md --provider r2

# 检查残留的本地链接
python scripts/check_links.py path/to/lecture.uploaded.md
```

目录模式会递归处理 Markdown 和 HTML 文件。默认在文档所在目录使用 `.upload-manifest.json` 去重，同目录文档会共用清单。通过 `--manifest path/to/shared.json` 可指定复用的清单。

```bash
python scripts/estimate_upload.py path/to/docs/ --json
python scripts/upload_images.py path/to/docs/ --provider r2
python scripts/check_links.py path/to/lecture.uploaded.md --verify-urls --strict
```

`--verify-urls` 会请求远端图床链接。上传时可用 `--include-ext .png,.jpg` 限定格式，用 `--json` 输出机器可读报告，用 `--strict` 将上传失败反映到退出状态。只有明确需要覆盖原文时才传 `--in-place`。

<a id="supported-providers"></a>
## 服务商配置

| 服务商 | `--provider` | 依赖 |
| --- | --- | --- |
| Cloudflare R2 | `r2` | `boto3` |
| 阿里云 OSS | `oss` | `boto3` |
| 腾讯云 COS | `cos` | `boto3` |
| MinIO | `minio` | `boto3` |
| Backblaze B2 | `b2` | `boto3` |
| 七牛云 | `qiniu` | `qiniu` |

默认配置文件为 `~/.md-image-uploader.json`，用 `--config` 可指定其他路径。S3 兼容服务共用一个适配器，按服务商配置 endpoint、region、bucket 和 public URL。R2 也可从环境变量读取 `R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`、`R2_BUCKET`、`R2_ENDPOINT` 和 `R2_PUBLIC_URL`。密钥应保留在受保护的本地配置或环境变量中。

```bash
python scripts/config_provider.py --list
```

- [服务商配置](references/providers.md)和 [CLI 参数](references/parameters.md)覆盖各适配器和开关。
- [路径替换](references/path-replacement.md)和[清单格式](references/manifest-format.md)说明扫描和去重规则。
- [验收清单](references/quality-gate.md)和[故障排查](references/troubleshooting.md)适用于上传失败或本地引用残留。

<a id="testing"></a>
## 测试

冒烟测试使用内存中的模拟上传器，覆盖扫描、链接替换、清单去重和端到端示例，无需真实凭证或网络。

```bash
python tests/smoke_test.py
```

## 项目结构

[脚本](scripts/)包含 `upload_images.py`、`estimate_upload.py`、`check_links.py`、`config_provider.py`、扫描器、替换器和清单逻辑。[providers/](providers/)保存服务商适配器，[examples/](examples/)保存样例文档和配图，[tests/](tests/)保存冒烟测试。版本记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可

[MIT](LICENSE)
