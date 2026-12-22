# nginx-anolisos-build

本项目通过 GitHub Actions 在 Anolis OS 容器中构建 nginx 二进制包，运行 nginx-tests 测试套件验证后发布。本地没有对应构建环境（如 ARM64 机器或完整编译工具链）时，编译在 GitHub 托管的 runner 上完成。产物为非官方、可重定位的 nginx 包，支持 Linux `x86_64` 与 `arm64`，普通用户权限即可运行。

## 工作方式

1. **工具链镜像**：`image.yml` 以 Anolis OS 官方镜像为基础安装编译依赖，构建 `anolisos-nginx-build-env` 并推送到 GHCR。
2. **测试环境镜像**：`testenv.yml` 构建 `anolisos-nginx-test-env`（tag 与工具链镜像一致），内置 Perl 测试栈、`openssl` 命令行工具、`python3` 与 nginx-tests 源码。
3. **构建与测试**：`build.yml` 在工具链镜像中编译 nginx 并打包；`test.yml` 在测试镜像中对每个产物运行 nginx-tests。
4. **发布**：`release.yml` 每日检测上游版本并自动构建、测试、发布正式版本；`rc.yml` 手动发布预发布版本。任一构建组合未通过测试门禁时不发布。

`config/bases.tsv` 是基座版本与镜像映射的唯一事实来源，`scripts/matrix.py` 由它展开 GitHub Actions 矩阵，工作流中不重复硬编码镜像映射。每个基座在 `docker/<版本>/` 下各有一对独立的 Dockerfile（`Dockerfile.toolchain` 与 `Dockerfile.testenv`），由 `matrix.py` 按矩阵选择。

## 产物特点

| 项目 | 说明 |
| --- | --- |
| 链接方式 | glibc 动态链接，其余依赖静态链接 |
| OpenSSL | 构建阶段从源码编译并静态嵌入二进制 |
| pcre2 / zlib / libcrypt | 静态链接（23.5、7.9 来自系统 `*-static` 包；8.10 的 pcre2 由工具链镜像从源码构建；7.9 的 libcrypt 由工具链镜像从源码构建 libxcrypt） |
| 动态依赖 | 仅包含 glibc 系列库（不含 `libssl` / `libcrypto` / `libpcre2-8` / `libz` / `libcrypt`） |
| 权限要求 | 普通用户即可运行，不写系统目录 |

glibc 动态链接意味着产物依赖运行环境的 glibc 版本：每个 glibc 基线对应的包，要求运行环境的 glibc 版本不低于该基线。静态链接的依赖不依赖目标系统安装的对应软件包，OpenSSL 版本与目标系统的 `openssl-libs` 相互独立。使用 musl libc 的系统不适用。

### glibc 基线与架构

| 基座 | glibc 基线 | 架构 | 基础镜像 |
| --- | --- | --- | --- |
| Anolis OS 23.5 | 2.38 | x86_64、arm64 | `registry.openanolis.cn/openanolis/anolisos:23.5` |
| Anolis OS 8.10 | 2.28 | x86_64、arm64 | `registry.openanolis.cn/openanolis/anolisos:8.10` |
| Anolis OS 7.9 | 2.17 | x86_64、arm64 | `docker.io/openanolis/anolisos:7.9-x86_64`、`docker.io/openanolis/anolisos:7.9-aarch64` |

构建与测试均在上表对应的 Anolis OS 基座镜像中完成；产物适用于 glibc 版本不低于对应基线的其他 Linux 环境。

### 包名与校验

包名按 nginx 版本 → OpenSSL 版本 → glibc 基线 → 平台 → 架构 的顺序组成：

```
nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz
```

每个包配一个同名 `.sha256` 文件，内容为一行 `sha256sum` 格式（`<hash>  <文件名>`）：

```
sha256sum --check nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz.sha256
```

### 模块集合（profile）

| profile | 编译模块（configure 参数） |
| --- | --- |
| `minimal` | `http_ssl` |
| `standard` | `minimal` + `http_v2`、`http_realip`、`http_stub_status`、`http_gzip_static`、`stream`（含 `stream_ssl`、`stream_realip`）、`threads` |
| `full` | `standard` + `http_v3`、`http_secure_link`、`http_sub`、`http_auth_request`、`http_dav`、`http_slice`、`stream_ssl_preread` |

## 使用方法

解压后以前缀目录方式启动：

```
tar xzf nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz
cd nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64
./sbin/nginx -p "$PWD/"
```

包内目录结构：

```
nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64/
├── BUILD_INFO.txt
├── LICENSE  LICENSE.nginx  LICENSE.openssl
├── conf/
│   └── nginx.conf
├── html/
│   └── index.html
├── logs/
├── sbin/
│   └── nginx
├── ssl/
└── temp/

```

配置与路径说明：

- 所有运行时路径相对于 `-p` 指定的前缀目录（`logs/`、`temp/`、`pid` 等均为相对路径），包内不附带服务管理脚本。
- 默认监听 8080；8443 的 TLS server 配置以注释形式保留在 `conf/nginx.conf` 中，证书可放入 `ssl/` 目录后启用。
- `BUILD_INFO.txt` 记录包名、构建时间、nginx/OpenSSL 版本、glibc 基线、profile、架构、内核版本、工具链镜像 digest、gcc/binutils/glibc 版本、`file` / `NEEDED` / glibc 符号下限 / `nginx -V` 输出及二进制 sha256。

## 构建方式

### 工作流

| 工作流 | 作用 |
| --- | --- |
| `image.yml` | 构建并推送工具链镜像；`all` 包含 `ready` 行及 `--include-planned` 预构建的 `planned` 行 |
| `testenv.yml` | 构建并推送测试环境镜像；`all` 只包含 `ready` 行 |
| `build.yml` | 在工具链镜像中编译 nginx 并打包，可被 `rc.yml` / `release.yml` 调用 |
| `test.yml` | 可复用的 nginx-tests 工作流，RC / Release 发布前对全部选中组合运行并作为门禁 |
| `ci.yml` | PR / push / 手动触发冒烟构建，nginx-tests 以仅报告模式运行 |
| `rc.yml` | 手动触发的预发布构建（发布 prerelease） |
| `release.yml` | 每日检测上游版本，构建并测试后发布正式 Release |

`ci.yml` 的 push 触发路径为 `scripts/**`、`conf/**`、`config/**`、`.github/workflows/**`，不包含 `docker/**`（仅改动 Dockerfile 的推送只触发镜像构建工作流，避免 CI 与镜像推送并发时拉到更新前的镜像 tag）。`docker/**` 改动仍可通过 PR 或手动触发运行 CI。

`ci.yml` 冒烟构建固定使用 glibc 2.38（Anolis OS 23.5）、`arm64`、`full` profile 组合，nginx-tests 结果仅作报告，不阻断工作流。

### 构建参数（build.yml）

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `nginx_version` | `1.30.9` | nginx 版本 |
| `openssl_version` | `3.5.10` | OpenSSL 版本（对应 OpenSSL GitHub Releases 的 tag） |
| `glibc_base` | `all` | 下拉选择：`all`（`config/bases.tsv` 中全部 `ready` 行）、`2.17`、`2.28`、`2.38` |
| `arch` | `all` | 下拉选择：`all`、`arm64`、`x86_64` |
| `profile` | `standard` | 模块集合：`minimal`、`standard`、`full` |
| `strip` | `true` | 是否以 `--strip-unneeded` 去除二进制符号 |

`build.yml` 与 `test.yml` 的 job 在托管 runner 上运行，通过 `docker run` 调用工具链 / 测试环境镜像，不使用 job `container:`。原因是 Anolis OS 7.9（glibc 2.17）无法运行 GitHub Actions 注入的 Node.js 运行时（要求 glibc ≥ 2.28）。

本地验证命令：

```
python3 scripts/matrix.py --kind nginx --glibc all --arch all --owner <owner>
bash -n scripts/build.sh scripts/verify.sh
python3 -m py_compile scripts/*.py
```

### 工具链镜像（anolisos-nginx-build-env）

```
ghcr.io/<owner>/anolisos-nginx-build-env:23.5-glibc2.38-arm64
ghcr.io/<owner>/anolisos-nginx-build-env:23.5-glibc2.38-x86_64
```

- tag 格式为 `<Anolis OS 版本>-glibc<glibc 基线>-<架构>`，每个 tag 对应单一平台，不设 `latest`。
- tag 中的版本号与 `FROM` 基础镜像一致：`23.5`、`8.10` 使用 `registry.openanolis.cn` 的多架构镜像；`7.9` 使用 Docker Hub 按架构发布的 `docker.io/openanolis/anolisos:7.9-x86_64` 与 `:7.9-aarch64`（通过 `bases.tsv` 的 `{arch}` 占位符由 `matrix.py` 展开为 `x86_64` 或 `aarch64`）。`image.yml` 在构建前解析基础镜像 digest 并记录到镜像 label。
- 镜像包含 gcc、make、binutils、perl、file、git、gnupg2 等编译工具，以及 pcre2 / zlib / glibc 的静态归档；OpenSSL 不在镜像中预编译，由构建阶段从源码编译并嵌入。
- 编译器与工具版本：23.5 为 gcc 12.3.0 / binutils 2.41 / perl 5.36.3；8.10 为 gcc 8.5.0 / binutils 2.30 / perl 5.26.3；7.9 为 gcc 4.8.5 / binutils 2.27 / perl 5.16.3。
- 静态归档路径统一为 `/usr/lib64/libpcre2-8.a`、`/usr/lib64/libz.a`、`/usr/lib64/libcrypt.a`、`/usr/lib64/libc.a`；镜像构建时检查这些文件存在，7.9 额外编译并运行 `crypt_r` 探针验证 `libcrypt.a` 可静态链接。
- 基座差异处理：
  - 8.10 仓库没有 `pcre2-static` 包，工具链镜像从源码构建 pcre2 10.50（校验 sha256）并安装到上述路径。
  - 7.9 提供 `pcre2-static` 10.23，但没有 `libxcrypt` 包；`glibc-static` 的 `/usr/lib64/libcrypt.a` 引用 NSS 低层哈希符号（`NSSLOW_*`）无法静态链接，因此从源码构建 libxcrypt 4.4.38（校验 sha256）覆盖该静态库，使 nginx 启用 `crypt()` 支持。
  - 7.9 没有 `perl-Text-Template` 系统包，OpenSSL 构建使用源码内置的回退副本。

### 测试环境镜像（anolisos-nginx-test-env）

```
ghcr.io/<owner>/anolisos-nginx-test-env:23.5-glibc2.38-arm64
ghcr.io/<owner>/anolisos-nginx-test-env:23.5-glibc2.38-x86_64
```

tag 与工具链镜像一致。镜像内置：

- Perl 测试栈：`prove`、`Test::More`、`TAP::Harness`、`IO::Socket::SSL`、`Net::SSLeay`、`JSON::PP`、`IO::Compress`；23.5 仓库无 `perl-FCGI`（fastcgi 测试跳过），8.10 与 7.9 安装了 `perl-FCGI`。
- `openssl` 命令行工具：供测试套件生成证书；7.9 为 1.0.2k，8.10 为 1.1.1k，23.5 为 3.0.12。
- `python3`：8.10 通过 `python36` 包提供 `/usr/bin/python3`，23.5 与 7.9 安装/自带 `python3`，镜像构建时做存在性断言。
- `nginx-tests` 源码（保留 `.git`）。

7.9 的 `openssl` 与 `Net::SSLeay` 基于 OpenSSL 1.0.2k，不支持 RSA-PSS 签名算法，`ssl_sigalg.t` 在该基座由测试运行器记录为 TAP `SKIP`（跳过文件），不计为失败。

## 验证内容

1. **源码校验**：使用 nginx.org 公布的维护者 PGP 公钥（`nginx.org/en/pgp_keys.html` 列出的公钥文件及 `nginx_signing.key`）验证 nginx 源码包签名；使用官方发布的 sha256 文件校验 OpenSSL 源码包。
2. **二进制静态检查**（`scripts/verify.sh` 的 `binary` 模式）：
   - 架构与 `file` 输出一致；
   - 存在 `PT_INTERP`（动态链接的 glibc 可执行文件）；
   - glibc 符号版本下限不超过所选基线；
   - `NEEDED` 只包含 glibc 系列库，且不含 `libssl` / `libcrypto` / `libpcre2-8` / `libz` / `libcrypt`；
   - `nginx -V` 报告的 OpenSSL 版本与构建输入一致。
3. **运行时冒烟测试**：在临时目录内启动 nginx、请求首页、停止进程并确认退出。
4. **nginx-tests**（`test.yml`）：
   - 按 `bases.tsv` 展开选中组合（RC / Release 固定为全部 `ready` 组合），在对应测试镜像中运行。
   - 运行前将套件刷新到上游 `master`（拉取失败时使用镜像内副本），记录 commit 到报告元数据。
   - 以普通用户 `nobody` 逐文件运行（单文件超时 300 秒，最多 4 并发）。
   - 门禁条件：出现失败文件、失败断言，或通过文件数低于 300（`min_passed_files`）即判定失败。`ci.yml` 以 `report_only` 模式运行，不阻断。
5. **构建信息与许可**：包内包含 `BUILD_INFO.txt`、本仓库 MIT `LICENSE`、nginx `LICENSE.nginx` 与 OpenSSL `LICENSE.openssl`。

## 上游版本检测与正式版发布

`release.yml` 每日 UTC 17:24（北京时间 01:24）定时执行，也可手动触发：

- **版本来源**：nginx 取 nginx.org 发布的 Stable 版本；OpenSSL 取 <https://openssl-library.org/source/> 发布表中标注 `[LTS]` 的版本。
- **触发条件**：定时运行时，若检测到的版本组合尚未有正式 Release 则构建发布；手动触发时强制重新构建并覆盖已有同名 tag。可选手动输入 `nginx_version`、`openssl_version` 覆盖检测版本，`profile`（默认 `standard`）选择模块集合。
- **tag 与标题**：tag 为 `nginx-<nginx版本>-openssl-<openssl版本>`，标题为 `nginx <版本> + OpenSSL <版本>`。
- **资产**：全部 `ready` 组合的二进制包及各自同名 `.tar.gz.sha256`；分组合的测试报告包 `tests-report-...tar.gz` 及各自 `.sha256`（含 `REPORT.md`、`metadata.env`、`status.tsv` 与全部 `.tap`）；`dist/*.tar.gz` 的 SLSA provenance 溯源证明。
- **说明正文**：由 `scripts/test_report.py` 生成，包含版本与构建信息、下载与校验命令、测试方式（套件 commit、测试镜像 digest、执行方式）、各组合文件与断言统计及 Actions 运行链接。
- 已存在同名 tag 时覆盖上传资产并更新说明，同时清理旧版遗留的 `SHA256SUMS` 与合并 TAP 包。

## 预发布版本（RC）

`rc.yml` 手动运行 **RC build**，输入参数：`force`（默认 `false`）、`nginx_version`（默认空，自动检测）、`openssl_version`（默认空，自动检测）。构建固定使用 `glibc_base=all`、`arch=all`、`profile=standard`、`strip=true`。

- RC 的 tag 为 `nginx-<nginx版本>-openssl-<openssl版本>-rc`，以 prerelease 形式发布，说明正文由 `scripts/test_report.py` 生成并带预发布提示。
- 资产包含全部 `ready` 组合的二进制包与测试报告包，以及各自的 `.sha256`。
- 同名 RC tag 已存在且未指定新版本时默认跳过；设置 `force=true` 或指定 `nginx_version` / `openssl_version` 会重新构建并覆盖发布。任一组合未通过测试门禁时不发布。

## 许可证

本仓库脚本与配置采用 MIT 许可证；nginx 为 BSD-2-Clause，OpenSSL 为 Apache-2.0。
