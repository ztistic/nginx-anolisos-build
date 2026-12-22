# AGENTS.md

本文件记录修改本仓库时需要遵循的原则与约定。

## 项目定位

- 本项目是一个基于 GitHub Actions 的 Anolis OS 基座 nginx 构建项目。
- 使用场景：用户本地没有对应构建环境（如 ARM64 机器、完整编译工具链）时，使用 GitHub 托管的 runner 完成编译。
- 产物：非官方、可重定位、可由普通用户权限运行的 nginx 二进制包，支持 Linux `arm64` 与 `x86_64`。
- 仓库只负责 Anolis OS 系；其它基座不在本仓库范围内。

## 文档语言原则

README 及面向用户的文档应中立、客观、事实导向，正向描述项目做了什么、支持什么以及如何使用。

### 应该做的

- 使用陈述句说明功能、用法、参数、限制条件和适用环境。
- 使用具体的技术名词与数字（版本号、平台、路径、命令）。
- README 中的参数、命名、行为必须与代码保持一致。
- 以事实为准描述特性；肯定句和否定句均可使用。

### 不应该做的

- 不要写入对话中的决策过程、讨论理由或设计解释。
- 不要在 README 中写入内部信息：后续计划、其它基座规划、内部实验状态、待验证项、维护者操作提示。
- 不要使用带情绪、夸张、营销或贬低性的措辞。
- 不要罗列未实现或与项目无关的事项作为免责声明。
- 不要点名具体的衍生发行版名称，避免对未验证的兼容性作出承诺。
- 避免带有地域政策色彩、主观评价或绝对化承诺的措辞。
- 技术约束与法律声明保留，措辞保持中立。

### 推荐结构

- 按“项目说明 → 工作方式 → 产物特点 → 使用方法 → 构建方式 → 验证内容”的顺序组织。
- 新增内容前先判断：这是用户需要知道的事实，还是内部讨论或规划；只保留前者。

## 命名约定

- 仓库名：`nginx-anolisos-build`
- 构建环境镜像：`ghcr.io/<owner>/anolis-nginx-build-env`
- 测试环境镜像：`ghcr.io/<owner>/anolis-nginx-test-env`，tag 与构建环境镜像一致
- 镜像 tag：`<Anolis OS 版本>-glibc<glibc 基线>-<架构>`，如 `23.5-glibc2.38-arm64`
  - tag 使用 Anolis OS 的小版本号，底层 `FROM` 使用同一版本的基础镜像（`registry.openanolis.cn/openanolis/anolisos:23.5`）；
  - `image.yml` 解析并记录基础镜像 digest；
  - 每个 tag 对应单一平台，不合并多架构，不设 `latest`。
- 产物包名：`nginx-<nginx版本>-openssl<openssl版本>-glibc<glibc基线>-linux-<架构>.tar.gz`，如 `nginx-1.30.9-openssl3.5.10-glibc2.38-linux-arm64.tar.gz`
- 产物校验文件：与产物同名的 `<产物文件名>.sha256`，内容是一行 `sha256sum` 格式（`<hash>  <文件名>`）；不生成汇总的 `SHA256SUMS`
- 测试报告资产：`tests-report-nginx-<nginx版本>-openssl<OpenSSL版本>-glibc<glibc基线>-linux-<架构>.tar.gz`，每个报告包另配同名 `.tar.gz.sha256`；压缩包顶层目录与压缩包同名（去掉 `.tar.gz`），内含 `REPORT.md`、`metadata.env`、`status.tsv` 与全部 `.tap`
- RC tag：`nginx-<nginx版本>-openssl-<openssl版本>-rc`
- Release tag：`nginx-<nginx版本>-openssl-<openssl版本>`
- 构建分支：`main`

## 配置与代码结构

- `config/bases.tsv`：Anolis OS 版本、glibc 基线与基础镜像的映射，是唯一事实来源；`base_image` 可使用 `{arch}` 占位符，由 `matrix.py` 按架构展开为 `x86_64` 或 `aarch64`（用于按架构分 tag 的镜像，如 7.9 的 Docker Hub 官方镜像）；
- `scripts/matrix.py`：从 `bases.tsv` 展开 GitHub Actions 矩阵，并为 `image` / `testenv` 矩阵输出对应基座的 `docker/<release>/Dockerfile.toolchain` 或 `docker/<release>/Dockerfile.testenv` 路径；
- `scripts/build.sh`：下载、校验、编译、验证、打包；
- `scripts/verify.sh`：二进制静态断言与运行时冒烟测试；
- `scripts/detect_upstream.py`：检测 nginx Stable 与 OpenSSL LTS 版本，判断是否需要构建；
- `scripts/summarize_tap.py`：统计各测试文件单独运行产出的 TAP 日志，生成 Job Summary；门禁模式下对失败或通过数不足返回非零退出码；
- `scripts/test_report.py`：校验各组合的 TAP 日志与 `metadata.env`，生成 Release/RC 完整说明正文和每个组合的 `REPORT.md`，并为各组合准备打包目录；
- `docker/<Anolis OS 版本>/Dockerfile.toolchain`：该基座的工具链镜像定义；
- `docker/<Anolis OS 版本>/Dockerfile.testenv`：该基座的测试环境镜像定义（Perl 测试栈与 nginx-tests 源码）；
- 每个基座（23.5、8.10、7.9）各有一对独立 Dockerfile，基座之间的差异在各自目录内维护；
- `.github/workflows/image.yml`：工具链镜像构建与推送；
- `.github/workflows/testenv.yml`：测试环境镜像构建与推送；
- `.github/workflows/build.yml`：nginx 构建（可被 `release.yml` / `rc.yml` 调用）；
- `.github/workflows/ci.yml`：PR / push / 手动触发冒烟构建，nginx-tests 以仅报告模式运行；
- `.github/workflows/test.yml`：可复用的 nginx-tests 测试工作流，RC / Release 发布前对全部构建组合运行并作为门禁；
- `.github/workflows/rc.yml`：手动触发的预发布构建：检测（或指定）上游版本，构建并运行测试后发布预发布版本；说明正文由 `test_report.py` 生成，资产包含二进制包与分组合 TAP 报告；
- `.github/workflows/release.yml`：每日检测上游版本（可手动触发，手动触发强制重建），构建并测试后发布正式 Release（含逐产物 `.sha256`、SLSA 溯源与分组合 TAP 日志资产）。

不要在工作流中重复硬编码镜像映射，应通过 `matrix.py` 读取 `bases.tsv`。

## 构建与验证约定

- 产物链接方式：glibc 动态链接；OpenSSL、pcre2、zlib、libcrypt 静态链接（OpenSSL 由 nginx 构建阶段源码编译并嵌入）。
- 静态库来源：Anolis OS 采用 RHEL 风格的打包方式，`-devel` 包只提供头文件与共享库，静态归档位于独立的 `*-static` 包中：`pcre2-static`、`zlib-static`、`glibc-static`、`libxcrypt-static`；对应路径为 `/usr/lib64/libpcre2-8.a`、`/usr/lib64/libz.a`、`/usr/lib64/libcrypt.a`、`/usr/lib64/libc.a`。Anolis OS 8.10 的仓库没有 `pcre2-static`（`pcre2-devel` 只提供头文件与共享库），工具链镜像在 `/usr/lib64/libpcre2-8.a` 不存在时从源码构建 pcre2 10.50（校验 sha256）并安装到同一路径；Anolis OS 7.9 提供 `pcre2-static` 10.23，且没有 libxcrypt 包，`glibc-static` 提供的 `/usr/lib64/libcrypt.a` 引用 NSS 低层哈希符号（`NSSLOW_*`）而无法静态链接，工具链镜像从源码构建 libxcrypt 4.4.38（校验 sha256）并以其静态库覆盖 `/usr/lib64/libcrypt.a`；各基座统一以 PCRE2 静态链接。
- Perl 模块来源：Anolis OS 23.5 把 Perl 核心模块拆成独立的单模块子包，`perl` 元包并不包含全部核心模块，OpenSSL 的 `Configure` 需要 `FindBin`（`perl-FindBin`）与 `Text::Template`（`perl-Text-Template`），23.5 的 Dockerfile 显式列出并做模块加载断言。Anolis OS 8.10 的默认 `perl:5.26` 流由 `perl-interpreter` 提供 `FindBin`（`perl-FindBin` 只在 `perl:5.32` 流中），因此 8.10 不显式安装 `perl-FindBin`；`perl-Text-Template` 1.51 与 `perl-IPC-Cmd` 1.02 可在 AppStream 直接安装。Anolis OS 7.9 的 `perl` 5.16.3 自带 `FindBin`，提供 `perl-IPC-Cmd` 0.80，但没有 `perl-Text-Template` 包（OpenSSL 使用源码内置的 `external/perl/Text-Template-1.56` 回退副本），7.9 的工具链镜像不做 `Text::Template` 系统模块断言；7.9 还把部分核心模块拆成独立包，OpenSSL 构建模板需要的 `Time::Piece`（`perl-Time-Piece`）以及 `File::Temp`、`File::Path` 也显式安装。
- 测试环境镜像安装 `openssl` 命令行工具：Anolis OS 基础镜像不包含它，而 nginx-tests 用它生成测试证书，大量 TLS/HTTP2 测试文件在缺少它时会整体跳过（`has_daemon('openssl')`）。7.9 的 `openssl` 为 1.0.2k，8.10 为 1.1.1k，23.5 为 3.0.12。7.9 的 `Net::SSLeay` 同样基于 OpenSSL 1.0.2k，不支持 RSA-PSS 签名算法，`ssl_sigalg.t` 在该基座上由 `test.yml` 生成 `1..0 # SKIP` 的 TAP 记录并计入跳过文件。
- 测试环境镜像安装 `python3`（用于 `summarize_tap.py`）：23.5 基础镜像自带；8.10 需安装 `python36`（提供 `/usr/bin/python3`）；7.9 需安装 `python3`。7.9 的 Perl TLS 模块较旧（`perl-IO-Socket-SSL` 1.94、`perl-Net-SSLeay` 1.55），部分 TLS 测试会按版本跳过。
- nginx 源码使用 nginx.org 公布的维护者 PGP 公钥验签（`build.sh` 导入 nginx.org/en/pgp_keys.html 列出的公钥文件及 `nginx_signing.key`），OpenSSL 使用官方 sha256 校验。
- 验证包含：架构检查、`PT_INTERP` 检查、glibc 符号版本下限检查、`NEEDED` 白名单检查、`nginx -V` 的 OpenSSL 版本比对、临时目录内的启动/HTTP/停止冒烟测试。
- 运行时路径全部基于 `-p "$PWD/"` 前缀；包内默认监听 8080（8443 TLS 为注释示例）；不附带服务管理脚本。
- 工具链镜像内记录基础镜像 digest、glibc 基线、架构等 label；`BUILD_INFO.txt` 记录构建时实际使用的工具链镜像 digest 与版本信息。
- 包内包含 `LICENSE`（本仓库 MIT）、`LICENSE.nginx`、`LICENSE.openssl`。
- nginx-tests：`test.yml` 按 `bases.tsv` 展开全部 `ready` 组合，在对应 `anolisos-nginx-test-env` 镜像中运行；运行前刷新 `nginx-tests` 的 `master`（失败时使用镜像内副本），以普通用户 `nobody` 逐个文件运行（单文件超时 300 秒，最多 4 并发）；失败文件、失败断言或通过文件数低于 300 视为失败；`ci.yml` 仅报告，`rc.yml` / `release.yml` 发布前作为门禁。Anolis OS 23.5 无 `perl-FCGI`，fastcgi 测试跳过；Anolis OS 8.10 与 7.9 有 `perl-FCGI`。
- `build.yml` / `test.yml` 的 job 在 runner 上运行，通过 `docker run` 调用工具链 / 测试环境镜像，不使用 GitHub Actions 的 job `container:`；Anolis OS 7.9（glibc 2.17）无法运行 Actions 注入的 Node.js 运行时（需要 glibc ≥ 2.28），使用 job container 会在 `actions/checkout` 等 JS action 阶段失败。`test.yml` 通过挂载 `/tmp` 在容器与 runner 之间传递 `/tmp/run`、`/tmp/nginx-tests`、`/tmp/tap`；`/tmp/tap` 在容器内按该基座的 `nobody` 属主创建并设为可写，供 runner 生成 `metadata.env`。Anolis OS 7.9 的 bash 4.2 不支持 `wait -n`，并发测试按启动顺序 `wait <pid>` 回收。
- 发布：每个二进制包与每个测试报告包分别配同名 `.sha256`，不生成 `SHA256SUMS`；说明正文与各组合 `REPORT.md` 由 `test_report.py` 生成，包含测试方式、全部 `ready` 组合明细与 Actions 运行链接；正式 Release 的 SLSA provenance `subject-path` 仅包含 `dist/*.tar.gz`；已存在 tag 时覆盖上传并更新说明，同时清理旧版遗留的 `SHA256SUMS` 和合并 TAP 包。
- 当前支持的 glibc 基线为 2.38（Anolis OS 23.5）、2.28（Anolis OS 8.10）与 2.17（Anolis OS 7.9），在 `config/bases.tsv` 中为 `ready`，进入所有工作流（含 `rc.yml` / `release.yml`）的 `all` 矩阵。
- 仓库布局与包管理器在各自基座的 Dockerfile 中独立维护：23.5 与 7.9 使用 `os` + `updates` 仓库，8.10 使用 `BaseOS` + `AppStream` 仓库（无 `updates`）；7.9 只有 `yum`（3.4.3，无 `dnf`），其余版本使用 `dnf`。
- 基础镜像：23.5、8.10 使用 `registry.openanolis.cn/openanolis/anolisos:<版本>` 多架构镜像；7.9 使用 Docker Hub 的 `docker.io/openanolis/anolisos:7.9-x86_64` 与 `docker.io/openanolis/anolisos:7.9-aarch64`（通过 `bases.tsv` 的 `{arch}` 占位符选择）。
- `image.yml` 使用 `matrix.py --include-planned`，`all` 会预构建 `planned` 行；`build.yml` / `testenv.yml` / `rc.yml` / `release.yml` 的 `all` 只包含 `ready` 行，`planned` 行仅可按 glibc 值显式选择；当前没有 `planned` 行。

## 修改与提交

- 修改后至少执行：YAML 解析检查、`python3 scripts/matrix.py` 本地输出验证、`bash -n scripts/build.sh scripts/verify.sh`；改动 Python 脚本时执行 `python3 -m py_compile scripts/*.py`。
- 影响参数、命名或行为的代码改动需要同步更新 README。
- 提交或推送前先向用户汇报改动内容并等待确认。
