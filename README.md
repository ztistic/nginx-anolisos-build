# nginx-anolisos-build

本项目通过 GitHub Actions 在 Anolis OS 容器中构建 nginx 二进制包，并以 nginx-tests 测试套件验证后发布。当本地没有对应的构建环境（如 ARM64 机器或完整编译工具链）时，编译在 GitHub 托管的 runner 上完成。产物为非官方、可重定位的 nginx 包，支持 Linux `arm64` 与 `x86_64`，普通用户权限即可运行。

## 工作方式

1. **工具链镜像**：`image.yml` 以 Anolis OS 官方镜像为基础安装编译依赖，构建 `anolisos-nginx-build-env` 并推送到 GHCR；
2. **测试环境镜像**：`testenv.yml` 构建 `anolisos-nginx-test-env`，内置 Perl 测试栈与 nginx-tests 源码；
3. **构建与测试**：`build.yml` 在工具链镜像中编译 nginx；`test.yml` 在测试镜像中对每个产物运行 nginx-tests；
4. **发布**：`release.yml` 每日检测上游版本并自动构建、测试、发布正式版本，`rc.yml` 手动发布预发布版本。任一组合的测试失败时不发布。

`config/bases.tsv` 是版本与镜像映射的唯一事实来源，`scripts/matrix.py` 由它展开 GitHub Actions 矩阵。

## 产物特点

| 项目 | 说明 |
| --- | --- |
| 链接方式 | glibc 动态链接，其余依赖静态链接 |
| OpenSSL | 构建阶段从源码编译并静态嵌入二进制 |
| pcre2 / zlib / libcrypt | 静态链接（zlib、libcrypt 来自 Anolis OS 的 `*-static` 包；pcre2 使用工具链镜像提供的静态归档） |
| 依赖要求 | 目标系统需提供对应 glibc 基线（2.17、2.28 或 2.38）及更高版本 |
| 权限要求 | 普通用户即可运行，不写系统目录 |

glibc 采用动态链接，产物依赖目标系统的 glibc 版本，存在对应的 **glibc 符号版本下限**；OpenSSL、pcre2、zlib、libcrypt 静态链接进二进制，不依赖目标系统安装的对应软件包。

### glibc 基线与架构

当前支持的基座与架构：

| 基座 | glibc 基线 | 架构 | 基础镜像 |
| --- | --- | --- | --- |
| Anolis OS 23.5 | 2.38 | x86_64、arm64 | `registry.openanolis.cn/openanolis/anolisos:23.5` |
| Anolis OS 8.10 | 2.28 | x86_64、arm64 | `registry.openanolis.cn/openanolis/anolisos:8.10` |
| Anolis OS 7.9 | 2.17 | x86_64、arm64 | `docker.io/openanolis/anolisos:7.9-x86_64`、`docker.io/openanolis/anolisos:7.9-aarch64` |

产物的动态依赖仅包含 glibc 系列库，适用于 glibc 版本不低于对应基线的 Linux 环境；使用 musl 的发行版（如 Alpine）不适用。构建与测试基于上表的 Anolis OS 基座进行。

### 包名与校验

包名按 nginx 版本 → OpenSSL 版本 → glibc 基线 → 平台 → 架构 的顺序组成：

```
nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz
```

每个包配一个同名 `.sha256` 文件，内容是一行 `sha256sum` 格式：

```
sha256sum --check nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz.sha256
```

### 安装与运行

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

所有运行时路径都相对于 `-p` 指定的前缀目录，默认监听 8080；8443 的 TLS 配置以注释形式保留在 `conf/nginx.conf` 中。包内不附带服务管理脚本。

## 镜像

### 工具链镜像（anolisos-nginx-build-env）

```
ghcr.io/<owner>/anolisos-nginx-build-env:23.5-glibc2.38-arm64
ghcr.io/<owner>/anolisos-nginx-build-env:23.5-glibc2.38-x86_64
```

- tag 组成为 `<Anolis OS 版本>-glibc<glibc 基线>-<架构>`；每个 tag 对应单一平台。
- tag 使用 Anolis OS 的小版本号（如 `23.5`、`8.10`、`7.9`），`FROM` 使用同一版本的基础镜像（如 `registry.openanolis.cn/openanolis/anolisos:23.5`、`registry.openanolis.cn/openanolis/anolisos:8.10`；7.9 使用 Docker Hub 按架构发布的 `docker.io/openanolis/anolisos:7.9-x86_64`、`docker.io/openanolis/anolisos:7.9-aarch64`）。`image.yml` 在构建前解析基础镜像 digest，并记录到镜像 label。`config/bases.tsv` 中的 `base_image` 支持 `{arch}` 占位符，由 `matrix.py` 展开为 `x86_64` 或 `aarch64`。
- 镜像包含编译工具链：gcc、make、binutils、perl、file、git、gnupg2，以及 pcre2 / zlib / glibc / libxcrypt 的 `-devel` 与 `-static` 包（Anolis OS 23.5 为 gcc 12.3.0 / binutils 2.41 / perl 5.36.3；Anolis OS 8.10 为 gcc 8.5.0 / binutils 2.30 / perl 5.26.3；Anolis OS 7.9 为 gcc 4.8.5 / binutils 2.27 / perl 5.16.3）。OpenSSL 不在镜像中，由 nginx 构建阶段从源码编译并嵌入二进制。
- Anolis OS 的静态归档位于独立的 `*-static` 包中，`-devel` 包只提供头文件与共享库；镜像构建时检查 `pcre2 / zlib / libcrypt / glibc` 的 `.a` 静态归档存在，缺失时镜像构建直接失败。
- Anolis OS 8.10 的仓库没有 `pcre2-static` 包（`pcre2-devel` 只提供头文件与共享库），工具链镜像在该静态归档缺失时从源码构建 pcre2 10.50 并安装到 `/usr/lib64/libpcre2-8.a`，使各基座都以 PCRE2 静态链接。Anolis OS 7.9 提供 `pcre2-static` 10.23；7.9 没有 libxcrypt 包，`glibc-static` 提供的 `/usr/lib64/libcrypt.a` 依赖 NSS 低层哈希符号（`NSSLOW_*`），无法静态链接，工具链镜像从源码构建 libxcrypt 4.4.38 并作为静态库安装到 `/usr/lib64/libcrypt.a`，使 nginx 构建时检测到 crypt 支持；7.9 也没有 `perl-Text-Template` 包，OpenSSL 使用源码内置的回退副本。

### 测试环境镜像（anolisos-nginx-test-env）

```
ghcr.io/<owner>/anolisos-nginx-test-env:23.5-glibc2.38-arm64
ghcr.io/<owner>/anolisos-nginx-test-env:23.5-glibc2.38-x86_64
```

`anolisos-nginx-test-env` 提供运行 nginx-tests 测试套件的环境，tag 与工具链镜像一致。镜像内置 Perl 测试栈（`prove`、`Test::More`、`TAP::Harness`、`IO::Socket::SSL`、`Net::SSLeay`、`JSON::PP`、`IO::Compress`）、`openssl` 命令行工具、`python3`（用于 `summarize_tap.py`）与 nginx-tests 源码。Anolis OS 23.5 的仓库中不含 `perl-FCGI`，fastcgi 相关测试在该组合上跳过；Anolis OS 8.10 与 7.9 提供 `perl-FCGI`，相应测试会执行。Anolis OS 7.9 的 `openssl` 命令行工具与 `Net::SSLeay` 基于 OpenSSL 1.0.2k，不支持 RSA-PSS 签名算法，`ssl_sigalg.t` 在该基座上以 TAP SKIP 记录。

## 构建方式

所有工作流都从 `config/bases.tsv` 展开矩阵，不在流程中硬编码版本映射。每个基座在 `docker/<版本>/` 下各有一对独立 Dockerfile（`Dockerfile.toolchain` 与 `Dockerfile.testenv`），由 `matrix.py` 按矩阵选择。

| 工作流 | 作用 |
| --- | --- |
| `image.yml` | 构建并推送工具链镜像 |
| `testenv.yml` | 构建并推送测试环境镜像 |
| `build.yml` | 在工具链镜像中编译 nginx 并打包（可被 `release.yml` / `rc.yml` 调用） |
| `test.yml` | 可复用的 nginx-tests 工作流，RC / Release 发布前对全部构建组合运行并作为门禁 |
| `ci.yml` | PR / push / 手动触发冒烟构建，nginx-tests 以仅报告模式运行 |
| `rc.yml` | 手动触发的预发布构建 |
| `release.yml` | 每日检测上游版本，构建并测试后发布正式 Release |

常用输入参数：

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `nginx_version` | `1.30.9` | nginx 版本 |
| `openssl_version` | `3.5.10` | OpenSSL 版本（对应 OpenSSL GitHub Releases 的 tag） |
| `glibc_base` | `all` | 下拉选择：`all`（`config/bases.tsv` 中全部 `ready` 行）、`2.17`、`2.28`、`2.38` |
| `arch` | `all` | 下拉选择：`all`、`arm64`、`x86_64` |
| `profile` | `standard` | 模块集合：`minimal`、`standard`、`full` |
| `strip` | `true` | 是否 strip 二进制符号 |

本地验证方式：

```
python3 scripts/matrix.py --kind nginx --glibc all --arch all --owner <owner>
bash -n scripts/build.sh scripts/verify.sh
python3 -m py_compile scripts/*.py
```

## 验证内容

构建与测试流程包含以下环节：

1. **源码校验**：使用 nginx.org 公布的维护者 PGP 公钥（`nginx.org/en/pgp_keys.html` 列出的公钥文件及 `nginx_signing.key`）验证 nginx 源码包签名；使用官方发布的 sha256 文件校验 OpenSSL 源码包。
2. **二进制静态检查**（`scripts/verify.sh` 的 `binary` 模式）：
   - 架构与 `file` 输出一致；
   - 存在 `PT_INTERP`（动态链接的 glibc 可执行文件）；
   - glibc 符号版本下限不超过所选基线；
   - `NEEDED` 只包含 glibc 系列库，且不含 `libssl` / `libcrypto` / `libpcre2-8` / `libz` / `libcrypt`；
   - `nginx -V` 报告的 OpenSSL 版本与输入一致。
3. **运行时冒烟测试**：在临时目录内启动 nginx、请求首页、停止进程并确认退出。
4. **nginx-tests**：`test.yml` 按 `config/bases.tsv` 展开全部 `ready` 组合，在对应的 `anolisos-nginx-test-env` 镜像中运行 `nginx/nginx-tests`；运行前刷新测试套件的 `master`（失败时使用镜像内副本），以普通用户 `nobody` 逐个文件运行（单文件超时 300 秒，最多 4 并发）。失败文件、失败断言或通过文件数低于 300 视为失败。
5. **构建信息与许可**：`BUILD_INFO.txt` 记录 nginx/OpenSSL 版本、glibc 基线、工具链镜像 digest、gcc/binutils/glibc 版本及 `nginx -V` 输出；包内包含本仓库 MIT 许可证、nginx 的 `LICENSE` 和 OpenSSL 的 `LICENSE.txt`。

## 上游版本检测与正式版发布

`release.yml` 每日定时执行，检测 nginx Stable 与 OpenSSL LTS 的最新版本；手动触发时强制重建并覆盖已有 tag。检测到新版本后依次执行构建、测试与发布，任一组合测试失败则不发布。

- **版本来源**：nginx 取 nginx.org 发布的 Stable 版本；OpenSSL 取 <https://openssl-library.org/source/> 发布表中标注 `[LTS]` 的行。
- **输入**：`nginx_version`（空）、`openssl_version`（空）、`profile`（`standard`）。
- **tag**：`nginx-<nginx版本>-openssl-<openssl版本>`，标题为 `nginx <版本> + OpenSSL <版本>`。
- **资产**：全部 `ready` 组合的二进制包，每个包配同名 `.sha256`；分组合的测试报告包及其 `.sha256`；`dist/*.tar.gz` 的 SLSA provenance attestation。
- **说明正文**：由 `scripts/test_report.py` 生成，包含版本与构建信息、下载与校验命令、测试方式（测试套件及 commit、测试环境镜像、被测对象、执行方式）、各组合的文件与断言统计、Actions 运行链接。

OpenSSL 静态链接在二进制中，其版本随构建产物更新，与目标系统安装的 `openssl-libs` 版本相互独立。

## 预发布版本（RC）

`rc.yml` 手动运行 **RC build**，输入 `force`（false）、`nginx_version`（空）、`openssl_version`（空）；固定 `glibc_base=all`、`arch=all`、`profile=standard`、`strip=true`。

- RC 的 tag 为 `nginx-<nginx版本>-openssl-<openssl版本>-rc`，以 prerelease 形式发布，说明正文由 `scripts/test_report.py` 生成并带预发布提示。
- 资产包含全部 `ready` 组合的二进制包与测试报告包及各自的 `.sha256`。
- 已存在同名 tag 时默认跳过构建；使用 `force` 或指定 `nginx_version` / `openssl_version` 会重新构建并覆盖发布。

## 许可证

本仓库脚本采用 MIT 许可证；nginx 为 BSD-2-Clause，OpenSSL 为 Apache-2.0。
