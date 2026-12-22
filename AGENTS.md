# AGENTS.md

本文件记录修改本仓库时需要遵循的原则与约定。

## 项目定位

- 本项目是一个基于 GitHub Actions 的 Anolis OS 基座 nginx 构建项目。
- 使用场景：用户本地没有对应构建环境（如 ARM64 机器、完整编译工具链）时，使用 GitHub 托管的 runner 完成编译。
- 产物：非官方、可重定位、可由普通用户权限运行的 nginx 二进制包，支持 Linux `x86_64` 与 `arm64`。
- 仓库只负责 Anolis OS 系；其它基座不在本仓库范围内。`nginx-openeuler-build` 是姊妹仓库，方法论相同但基座细节独立维护，不做跨仓库自动同步。

## 文档语言原则

README 及面向用户的文档应中立、客观、事实导向，正向描述项目做了什么、支持什么以及如何使用。

### 应该做的

- 使用陈述句说明功能、用法、参数、限制条件和适用环境。
- 使用具体的技术名词与数字（版本号、平台、路径、命令）。
- README 中的参数、命名、行为必须与代码保持一致；改动代码行为后同步更新 README 与本文件。
- 以事实为准描述特性；肯定句和否定句均可使用。

### 不应该做的

- 不要写入对话中的决策过程、讨论理由或设计解释。
- 不要在 README 中写入内部信息：后续计划、其它基座规划、内部实验状态、待验证项、维护者操作提示。
- 不要使用带情绪、夸张、营销或贬低性的措辞。
- 不要罗列未实现或与项目无关的事项作为免责声明。
- 不要点名具体的衍生发行版名称，避免对未验证的兼容性作出承诺。
- 避免带有地域政策色彩、主观评价或绝对化承诺的措辞，以及第二人称的说教式表达。
- 技术约束与法律声明保留，措辞保持中立。

### 推荐结构

- README 按“项目说明 → 工作方式 → 产物特点 → 使用方法 → 构建方式 → 验证内容”的顺序组织，发布流程与许可证放在其后。
- 新增内容前先判断：这是用户需要知道的事实，还是内部讨论或规划；只保留前者。

## 命名约定

- 仓库名：`nginx-anolisos-build`
- 构建环境镜像：`ghcr.io/<owner>/anolisos-nginx-build-env`（`matrix.py` 中 `IMAGE_REPO`）
- 测试环境镜像：`ghcr.io/<owner>/anolisos-nginx-test-env`（`matrix.py` 中 `TEST_IMAGE_REPO`），tag 与构建环境镜像一致
- 镜像 tag：`<Anolis OS 版本>-glibc<glibc 基线>-<架构>`，如 `23.5-glibc2.38-arm64`
  - tag 使用 Anolis OS 小版本号，`FROM` 使用对应基础镜像（23.5/8.10 为 `registry.openanolis.cn/openanolis/anolisos:<版本>`，7.9 为 `docker.io/openanolis/anolisos:7.9-<arch>`）；
  - `image.yml` 解析并记录基础镜像 digest 到 label；
  - 每个 tag 对应单一平台，不合并多架构，不设 `latest`。
- 产物包名：`nginx-<nginx版本>-openssl<openssl版本>-glibc<glibc基线>-linux-<架构>.tar.gz`（不带基座发行版前缀），如 `nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz`
- 产物校验文件：`<产物文件名>.sha256`，内容是一行 `sha256sum` 格式（`<hash>  <文件名>`）；不生成汇总的 `SHA256SUMS`
- 测试报告资产：`tests-report-nginx-<nginx版本>-openssl<OpenSSL版本>-glibc<glibc基线>-linux-<架构>.tar.gz`，每个报告包另配同名 `.tar.gz.sha256`；压缩包顶层目录与压缩包同名（去掉 `.tar.gz`），内含 `REPORT.md`、`metadata.env`、`status.tsv` 与全部 `.tap`
- RC tag：`nginx-<nginx版本>-openssl-<openssl版本>-rc`（prerelease）
- Release tag：`nginx-<nginx版本>-openssl-<openssl版本>`，标题 `nginx <版本> + OpenSSL <版本>`
- 构建分支：`main`

## 配置与代码结构

- `config/bases.tsv`：glibc 基线、Anolis OS 版本、基础镜像与 `status`（`ready` / `planned`）的映射，是唯一事实来源；`base_image` 可使用 `{arch}` 占位符，由 `matrix.py` 展开为 `x86_64` 或 `aarch64`。
- `scripts/matrix.py`：从 `bases.tsv` 展开 GitHub Actions 矩阵（`--kind` 为 `nginx` / `image` / `testenv`），为 `image` / `testenv` 矩阵输出 `docker/<release>/Dockerfile.toolchain` 或 `Dockerfile.testenv` 路径。
- `scripts/build.sh`：下载与校验源码、配置编译、二进制验证、打包并生成 `.sha256` 与 `BUILD_INFO.txt`。
- `scripts/verify.sh`：二进制静态断言（`binary` 模式）与运行时冒烟测试（`runtime` 模式）。
- `scripts/detect_upstream.py`：检测 nginx Stable 与 OpenSSL LTS 版本，判断是否需要构建。
- `scripts/summarize_tap.py`：统计各测试文件单独运行产出的 TAP 日志，生成 Job Summary；门禁模式下对失败或通过文件数不足返回非零退出码。
- `scripts/test_report.py`：校验各组合的 TAP 日志与 `metadata.env`，生成 Release/RC 说明正文与各组合 `REPORT.md`，并准备打包目录。
- `docker/<Anolis OS 版本>/Dockerfile.toolchain`：该基座的工具链镜像定义（23.5、8.10、7.9 各自独立维护，不合并成单一参数化 Dockerfile）。
- `docker/<Anolis OS 版本>/Dockerfile.testenv`：该基座的测试环境镜像定义（Perl 测试栈、`openssl` CLI、`python3` 与 nginx-tests 源码，保留 `.git`）。
- `conf/nginx.conf`：包内默认配置，所有路径相对 `-p` 前缀，监听 8080，8443 TLS 为注释示例。
- `.github/workflows/image.yml`：工具链镜像构建与推送（使用 `matrix.py --include-planned`）。
- `.github/workflows/testenv.yml`：测试环境镜像构建与推送（`all` 仅含 `ready` 行）。
- `.github/workflows/build.yml`：nginx 构建（可被 `rc.yml` / `release.yml` 调用）。
- `.github/workflows/ci.yml`：PR / push / 手动触发冒烟构建（glibc 2.38、arm64、`full` profile），nginx-tests 以 `report_only` 运行。
- `.github/workflows/test.yml`：可复用的 nginx-tests 测试工作流，RC / Release 发布前作为门禁。
- `.github/workflows/rc.yml`：手动触发的预发布构建。
- `.github/workflows/release.yml`：每日检测上游版本（可手动触发，手动触发强制重建），构建测试后发布正式 Release。

不要在工作流中重复硬编码镜像映射或 Dockerfile 路径，应通过 `matrix.py` 读取 `bases.tsv`。

## 构建与验证约定

- **产物链接方式**：glibc 动态链接；OpenSSL、pcre2、zlib、libcrypt 静态链接（`LD_OPT` 显式指定 `.a` 并配合 `-Wl,--as-needed`）。OpenSSL 由 `build.sh` 从源码编译并嵌入，版本与目标系统 `openssl-libs` 无关。
- **profile 模块集合**：`minimal`（仅 `http_ssl`）、`standard`（ssl、http2、realip、stub_status、gzip_static、stream 及 stream_ssl/stream_realip、threads）、`full`（standard 加 http3、secure_link、sub、auth_request、dav、slice、stream_ssl_preread）。
- **静态库来源与基座差异**：
  - 静态归档统一路径：`/usr/lib64/libpcre2-8.a`、`/usr/lib64/libz.a`、`/usr/lib64/libcrypt.a`、`/usr/lib64/libc.a`。
  - 23.5：静态归档来自 `pcre2-static`、`zlib-static`、`glibc-static`、`libxcrypt-static` 独立包（`-devel` 只含头文件与共享库）。
  - 8.10：仓库没有 `pcre2-static` 包，工具链镜像从源码构建 pcre2 10.50（校验 sha256，`--disable-shared --enable-static`）安装到 `/usr/lib64/libpcre2-8.a`；其余静态库来自 `*-static` 包。
  - 7.9：提供 `pcre2-static` 10.23；没有 `libxcrypt` 包，`glibc-static` 的 `libcrypt.a` 引用 `NSSLOW_*` 符号无法静态链接，工具链镜像从源码构建 libxcrypt 4.4.38（校验 sha256）覆盖 `/usr/lib64/libcrypt.a` 与 `crypt.h`。
  - 各工具链 Dockerfile 均做静态归档存在性检查；7.9 还编译运行 `crypt_r` 探针确认 libcrypt 可用。
- **Perl 模块来源**：
  - 23.5：Perl 核心模块拆成独立子包，需显式安装 `perl-FindBin`、`perl-IPC-Cmd`、`perl-Text-Template` 并做模块加载断言。
  - 8.10：默认 `perl:5.26` 流由 `perl-interpreter` 提供 `FindBin`，不显式安装 `perl-FindBin`；`perl-Text-Template` 与 `perl-IPC-Cmd` 在 AppStream 安装。
  - 7.9：`perl` 5.16 自带 `FindBin`；无 `perl-Text-Template` 包，OpenSSL 使用源码内置 `external/perl/Text-Template-1.56` 回退副本，工具链不做 `Text::Template` 断言；显式安装 `perl-IPC-Cmd`、`perl-Time-Piece`、`perl-File-Temp`、`perl-File-Path`。
- **仓库布局与包管理器**：23.5 与 7.9 使用 `os` + `updates` 路径（带 `/os` 后缀），7.9 只有 `yum`；8.10 使用 `BaseOS` + `AppStream`（无 `updates`），使用 `dnf`。镜像内仓库源统一改写为 `mirrors.openanolis.cn` 并导入 `RPM-GPG-KEY-ANOLIS`。
- **测试环境镜像依赖**：
  - 必须安装 `openssl` CLI（基础镜像不含），否则大量 TLS/HTTP2 测试因 `has_daemon('openssl')` 整体跳过。
  - 各测试环境镜像均提供并在构建时断言 `python3`（23.5 基础镜像自带；8.10 安装 `python36` 提供 `/usr/bin/python3`；7.9 安装 `python3`），且镜像构建时断言 `openssl` CLI。注意当前 Summarise 步骤在 runner 上执行，不依赖测试镜像内的 `python3`。
- **构建执行方式（docker run）**：`build.yml` / `test.yml` 的 job 在 runner 上运行并通过 `docker run` 调用镜像，不使用 job `container:`。原因是 7.9（glibc 2.17）无法运行 Actions 注入的 Node.js 运行时（需 glibc ≥ 2.28）。`test.yml` 通过挂载 `/tmp` 传递 `/tmp/run`（被测二进制）、`/tmp/nginx-tests`（测试源码）与 `/tmp/tap`（TAP 日志）；`/tmp/tap` 在容器内按该基座 `nobody` 的 uid/gid 设置属主与写权限，供 runner 写入 `metadata.env`。
- **nginx-tests 执行与门禁**：
  - 运行前在测试容器内把 `/opt/nginx-tests` 复制到 `/tmp/nginx-tests` 并尝试 `git fetch --depth 1` 刷新 `master`（失败则用镜像内副本；用 `cd` 而非 `git -C` 以兼容 7.9 的 git 1.8.3）。
  - 以普通用户 `nobody` 逐文件运行（单文件 `timeout 300`，最多 4 并发）；7.9 的 bash 4.2 不支持 `wait -n`，统一用 PID 队列按启动顺序 `wait <pid>` 回收（各基座通用此写法）。
  - 测试环境能力不足的文件由运行器 `skip_one()` 写入 `1..0 # SKIP <原因>` 的 `.tap` 并在 `status.tsv` 记退出码 `0`，计入跳过文件。当前预跳过规则：测试环境 `openssl` 版本低于 1.1.1 时跳过 `ssl_sigalg.t`（7.9 的 OpenSSL 1.0.2k 不支持 RSA-PSS）。
  - 门禁：失败文件、失败断言或通过文件数低于 `min_passed_files`（默认 300）即失败；`ci.yml` 传 `report_only: true` 不阻断，`rc.yml` / `release.yml` 作为发布门禁。
  - 若 `test.yml` 新增运行器层面的 SKIP 行为，需同步更新 `scripts/test_report.py` 的跳过项说明文案。
- **CI 触发路径约定**：`ci.yml` 的 `push.paths` 只包含 `scripts/**`、`conf/**`、`config/**`、`.github/workflows/**`，**不要重新加入 `docker/**`**——否则仅改 Dockerfile 的推送会同时触发 `image.yml`/`testenv.yml` 与 `ci.yml`，CI 会拉到更新前的镜像 tag 产生竞态。Dockerfile 改动靠 PR 的 `pull_request` 触发或手动触发 CI 验证。
- **二进制与运行时验证**：包括架构检查、`PT_INTERP` 检查、glibc 符号版本下限检查、`NEEDED` 白名单检查、`nginx -V` OpenSSL 版本比对、临时目录内启动/HTTP/停止冒烟测试。运行时路径全部基于 `-p` 前缀，包内不附带服务管理脚本。
- **源码校验与包内容**：nginx 源码使用 nginx.org 维护者 PGP 公钥验签，OpenSSL 使用官方 sha256 校验；包内包含 `BUILD_INFO.txt`（含工具链镜像 digest 与 `nginx -V`）、本仓库 MIT `LICENSE`、`LICENSE.nginx`（nginx BSD-2-Clause）、`LICENSE.openssl`（OpenSSL Apache-2.0）。
- **发布**：每个二进制包与测试报告包分别配同名 `.sha256`，不生成 `SHA256SUMS`；正式 Release 的 SLSA provenance `subject-path` 仅包含 `dist/*.tar.gz`；同名 tag 已存在时覆盖上传并更新说明，同时清理旧版遗留的 `SHA256SUMS` 与合并 TAP 包。`release.yml` 定时为 UTC 17:24（`cron: "24 17 * * *"`），仅对未发布过的版本组合构建；手动触发强制重建。`rc.yml` 固定全 `ready` 组合、`standard` profile，同名 tag 存在且未指定新版本/未 `force` 时跳过。

## 修改与提交

- 修改后至少执行：YAML 解析检查、`python3 scripts/matrix.py --kind nginx --glibc all --arch all --owner <owner>` 本地输出验证、`bash -n scripts/build.sh scripts/verify.sh`；改动 Python 脚本时执行 `python3 -m py_compile scripts/*.py`；改动 `test.yml` 内嵌脚本时抽取 `run-suite.sh` 做 `bash -n`。
- 影响参数、命名或行为的代码改动需要同步更新 README 与本文件。
- 提交或推送前先向用户汇报改动内容并等待确认。
