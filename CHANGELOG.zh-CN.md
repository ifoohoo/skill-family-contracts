# 变更日志

<!-- release-skill:changelog:start version=0.39.5 locale=zh-CN baseline=sha256:553a86e73fda48139f485ff47f8a319fbec99e7d36be9e360ae72391a63f59bc -->
## [0.39.5] - 2026-12-13

随 Foundation 0.39.5 锁步前移发布：同步消费方契约测试向量版本坐标至 0.39.5，保持 Contracts 1.23.0（61 类顶层对象）全部契约、内核协议与错误码兼容。

### 变更

- 同步前移消费方契约测试向量版本坐标至 0.39.5（Contracts 1.23.0 共 61 类顶层对象无结构变更）。

### 升级说明

五个发布单元锁步采用 0.39.5；既有稳定契约、候选契约、Kernel 协议与错误码均无破坏性变更。
<!-- release-skill:changelog:end version=0.39.5 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.4 locale=zh-CN baseline=sha256:8e7282b2ce751771d8fee1df820157fc0f2ac6109fe785e847587d0028046b1c -->
## [0.39.4] - 2026-11-30

随 Foundation 0.39.4 锁步前移发布：同步消费方契约测试向量版本坐标至 0.39.4，保持 Contracts 1.23.0（61 类顶层对象）全部契约、内核协议与错误码兼容。

### 变更

- 同步前移消费方契约测试向量版本坐标至 0.39.4（Contracts 1.23.0 共 61 类顶层对象无结构变更）。

### 升级说明

五个发布单元锁步采用 0.39.4；既有稳定契约、候选契约、Kernel 协议与错误码均无破坏性变更。
<!-- release-skill:changelog:end version=0.39.4 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.3 locale=zh-CN baseline=sha256:6747ca16d9f108d5bbbdae8b7c25d6538691cda55afd4914aa8c80f3bf62d463 -->
## [0.39.3] - 2026-11-29

随 Foundation 0.39.3 锁步补丁发布：校准中文文档中 Contracts 1.23.0（61 类顶层对象）与公开站点契约示例，保持全部稳定契约、Kernel 协议与错误码兼容。

### 变更

- 同步校准中英文 README 中 Contracts 1.23.0（61 类顶层对象）描述与消费方契约测试向量版本坐标 0.39.3。

### 升级说明

五个发布单元锁步采用 0.39.3；既有稳定契约、候选契约、Kernel 协议与错误码均无破坏性变更。
<!-- release-skill:changelog:end version=0.39.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.2 locale=zh-CN baseline=sha256:4815f06622ea98c42074e3e160456b34a30b7502c9e84adec0c46b8e254cf4cf -->
## [0.39.2] - 2026-11-26

随 Foundation 0.39.2 锁步候选更新：新增 Contracts 1.23.0 的 session-trace-bundle 与 orchestration-blueprint 两项候选契约（61 类顶层对象），提供确定性封存摘要核验、可观测性禁补零约束与编排图结构不变量校验。

### 新增

- 以 candidate 成熟度登记 session-trace-bundle 与 orchestration-blueprint 两项 JSON Schema 2020-12 契约及校验/封存导出函数。

### 变更

- CONTRACTS_VERSION 前移至 1.23.0，消费方契约测试向量同步对齐 0.39.2。

### 升级说明

五个发布单元锁步采用 0.39.2；既有稳定契约、Kernel 协议与错误码保持完全兼容。
<!-- release-skill:changelog:end version=0.39.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.1 locale=zh-CN baseline=sha256:165fca4a1ccb0c4b68276dfa3c389edb44a46c3689559e42797ab61302ddc494 -->
## [0.39.1] - 2026-11-25

随 Foundation 0.39.1 锁步补丁发布：提供 Contracts 1.22.0 本地契约集合（含内部依赖选版收据、十宿主注册支持与跨技能族任务交接信封），消费方契约测试向量同步对齐 0.39.1，并将包主页与 README 在线文档入口统一切换至独立公开文档站 ifoohoo/skill-family-foundation-site。

### 变更

- 同步锁步升至 0.39.1，消费方契约测试向量与正反例夹具对齐 0.39.1 坐标，包主页与双语 README 在线文档入口切换至 https://ifoohoo.github.io/skill-family-foundation-site/。

### 升级说明

五个发布单元（三套机制包、独立 Plugin 与独立公开文档站）同步采用 0.39.1；升级时须锁步更新三个 npm 包版本，既有稳定 Schema 与错误码保持兼容。
<!-- release-skill:changelog:end version=0.39.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.39.0 locale=zh-CN baseline=sha256:c3846f0c4749ff56a1c831a0433a4859e072f6c73b11c34f96711f9f5b5abdd9 -->
## [0.39.0] - 2026-11-06

Contracts 和 Harness 本轮未引入新能力或算法变更，随 Engineering Kit 及独立 Plugin 一同采用 0.39.0 版本。四个发行单元版本必须保持一致，Contracts 规格版本仍作为独立协议坐标。在使用新功能前，需核对精确已发布包中的实际入口，确保调用正确。

### 变更

- Contracts 和 Harness 本轮未引入新能力或算法变更，随 Engineering Kit 及独立 Plugin 一同采用 0.39.0 版本。四个发行单元版本必须保持一致，Contracts 规格版本仍作为独立协议坐标。在使用新功能前，需核对精确已发布包中的实际入口，确保调用正确。

### 升级说明

四个发行单元同步采用0.39.0。新入口须核实精确正式包；旧默认登记、MIT及Apache路径保持兼容。
<!-- release-skill:changelog:end version=0.39.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.38.0 locale=zh-CN baseline=sha256:5e1f8f6f0c58a5a953824ef5462ff9a0423853039674c035f88710e24164e273 -->
## [0.38.0] - 2026-11-06

沿用1.21.0机器协议规格与现有Schema，包版本同步至0.38.0。无新增能力，旧调用保持原合同，四单元同步采用0.38.0，无需迁移。

### 变更

- 沿用1.21.0机器协议规格与现有Schema，包版本同步至0.38.0。无新增能力，旧调用保持原合同，四单元同步采用0.38.0，无需迁移。

### 升级说明

四单元同步采用0.38.0版本，旧调用无需迁移。版本号仅用于依赖链锁步，不引入新语义或行为变更。
<!-- release-skill:changelog:end version=0.38.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.37.0 locale=zh-CN baseline=sha256:1e13375abb602949fda2dacc419e295664019f93b9522fe8a780c9ce75e1c6f9 -->
## [0.37.0] - 2026-11-05

Contracts 0.37.0 版本维持四单元锁步，未引入新功能、接口、协议或算法变更。四单元必须同步升级至 0.37.0 版本；旧版本调用无需强制迁移。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与入口；源候选、本地测试及静态退出结果均不能作为正式渠道、安装加载或业务可用性的依据。

### 变更

- Contracts 0.37.0 版本维持四单元锁步，未引入新功能、接口、协议或算法变更。四单元必须同步升级至 0.37.0 版本；旧版本调用无需强制迁移。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与入口；源候选、本地测试及静态退出结果均不能作为正式渠道、安装加载或业务可用性的依据。

### 升级说明

四单元必须同步采用 0.37.0 版本，旧调用不强制迁移。源码验证仅限获准范围，正式消费须基于实际精确已发布的载荷与入口；源候选、本地测试及静态退出结果均不能证明正式渠道、安装加载或业务可用性。
<!-- release-skill:changelog:end version=0.37.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.36.0 locale=zh-CN baseline=sha256:cd2ef13cb47ae4359d3c1ec775638ed29314d98ba3e27af0fcb8955da893d0c4 -->
## [0.36.0] - 2026-11-03

Contracts在0.36.0版本中保持四单元锁步，无新增能力、接口、协议或算法变更。四单元必须同版采用；不强制旧调用迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。

### 变更

- Contracts在0.36.0版本中保持四单元锁步，无新增能力、接口、协议或算法变更。四单元必须同版采用；不强制旧调用迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。

### 升级说明

四单元需锁步采用0.36.0，旧调用不强制迁移。源候选、本地测试、静态退出均不能证明正式渠道、安装加载或业务可用性。正式0.35.0不包含新入口。
<!-- release-skill:changelog:end version=0.36.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.35.0 locale=zh-CN baseline=sha256:4606ecd1287afd2dd2bce38c99ada9b4b0c4aa01f10d60af42111d958b57d192 -->
## [0.35.0] - 2026-11-02

本版仅锁步版本和必要派生，无新增机制、协议或算法行为。

### 变更

- 本版仅锁步版本和必要派生，无新增机制、协议或算法行为。

### 升级说明

四单元同时采用 0.35.0；需要新比较选择时显式提供 `nodeType`，旧调用不强制改写。候选、本地测试与静态退出 0 均不等于正式发布、安装、加载或业务通过；正式发布仍按四单元原发布合同核收。
<!-- release-skill:changelog:end version=0.35.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.34.0 locale=zh-CN baseline=sha256:10da5f9140e88a9743cf1688d6e7c2db65545b2a99f9bad7528c11b7537bab47 -->
## [0.34.0] - 2026-11-02

本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 变更

- 本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 升级说明

Contracts与Harness在本版无新增机制行为，仅进行锁步版本同步与必要派生，既有协议与算法保持不变。升级需同时满足Kit与Plugin均升级至0.34.0版本。旧有入口保持兼容，不强制旧消费者迁移。

0.33.0版本仅为未发布源码候选，不具备正式发布效力；0.34.0为首次合并交付，统一包含两项公共能力。本地候选状态不构成远端发布或授权证明，四单元正式验证通过后，方可认定整体发布。
<!-- release-skill:changelog:end version=0.34.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.33.0 locale=zh-CN baseline=sha256:13c96c9464eac21f26cdb882b2fde0cfa1026bdd1e35e50ea55e05dedf3cb696 -->
## [0.33.0] - 2026-11-01

本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 变更

- 本版本没有新增行为，仅同步四单元锁步版本与必要派生；既有机制算法和兼容合同保持不变。

### 升级说明

使用新入口需 Engineering Kit 0.33.0，新 Skill 范围需 `foundation-adoption-review` 0.33.0；旧消费者不强制迁移，原入口与兼容合同保留。Contracts 与 Harness 本版本无新增行为，仅同步锁步版本与必要派生。本地候选不证明远端发布完成，最终四单元载荷与外部动作仍按原流程核准。
<!-- release-skill:changelog:end version=0.33.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.32.0 locale=zh-CN baseline=sha256:44d8f93e3aaf221acd6473d04e84c35bbc3ca967c7770e3782234c8dd219e2be -->
## [0.32.0] - 2026-11-01

Contracts 与 Harness 随四单元同步发布至 0.32.0 版本，仅更新发行版本，未引入任何机制变更、顶层合同对象、公共机制、路径读取逻辑、摘要生成、闭包算法或平台资格。Contracts 独立规格坐标不随包版本调整。

### 变更

- Contracts 与 Harness 随四单元同步发布至 0.32.0 版本，仅更新发行版本，未引入任何机制变更、顶层合同对象、公共机制、路径读取逻辑、摘要生成、闭包算法或平台资格。

### 升级说明

本次四单元发行版本实现锁步同步，仅更新发行版本号，不强制所有消费者升级。旧版本能力继续按兼容合同运行。
<!-- release-skill:changelog:end version=0.32.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.31.0 locale=zh-CN baseline=sha256:34a578d16713f8116115e6f0808bd540ce933f8dec114bbb550a68fb69bc294f -->
## [0.31.0] - 2026-11-01

本次发布仅强制四单元精确至0.31.0版本锁步。未新增公共API、合同对象或机制。professional-conclusion合同及其独立规格坐标保持不变。

### 变更

- 仅执行0.31.0版本同步。未引入新合同、API或底层机制。

### 升级说明

四单元必须精确升级至0.31.0。合同规格坐标不随包版本变更而调整。
<!-- release-skill:changelog:end version=0.31.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.30.0 locale=zh-CN baseline=sha256:ca49119695fbc17a1d7fd6a6887e743d67d97d321156342d1d2dbd9868e3091a -->
## [0.30.0] - 2026-10-31

仅随其他单元版本锁步，无新增公共 API、合同对象或机制变更。

### 变更

- 仅版本同步前移，保持 professional-conclusion 结构与合同语义不变。

### 升级说明

四个发布单元须精确锁步采用 0.30.0。Contracts 规格坐标与既有兼容边界不变。
<!-- release-skill:changelog:end version=0.30.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.29.0 locale=zh-CN baseline=sha256:896b4d30198b1ce79b9daab054cbea38e8734a97fc558abcc0c9c2d2d5899b02 -->
## [0.29.0] - 2026-10-26

0.29.0仅锁步版本，无新增公共API、合同对象或机制，仍维持1.21.0规格与56类顶层对象。

### 变更

- 0.29.0仅锁步版本，无新增公共API、合同对象或机制，仍维持1.21.0规格与56类顶层对象。

### 升级说明

四个发布单元须锁步采用0.29.0。无功能变更，仅版本锁步，不影响现有合同兼容性。
<!-- release-skill:changelog:end version=0.29.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.28.0 locale=zh-CN baseline=sha256:1607c646bc75affbf650d3e5acbe034486ad14f4003faa3f1e0b038ae0be983d -->
## [0.28.0] - 2026-10-24

Contracts 1.21.0 新增三个世代对象，并接入 Windows 文件系统、恢复与可执行身份的特定观察。该包版本与其余三个发布单元同步升级至 0.28.0。

### 新增

- 新增 fixed-set-generation-pointer、fixed-set-generation-result 与 fixed-set-generation-resolution 作为 candidate 对象，顶层对象数增至 56。

### 变更

- Windows 观察绑定规范本地 NTFS 路径、文件身份，以及 owner/DACL 权限事实。Kernel 1.8 与既有 POSIX v1 合同保持不变。

### 升级说明

三个 npm 包与独立 Plugin 必须精确锁定为 0.28.0。Contracts 1.21.0 为独立规格坐标；已发布的 0.27.1 仍维持原有 1.20.0 与 53 对象表面。本说明不替代发布后远端核验。
<!-- release-skill:changelog:end version=0.28.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.27.1 locale=zh-CN baseline=sha256:2795b0bfa872fa631b727cf600ee16fdc44daf9bca5a19e544347d3541ee2856 -->
## [0.27.1] - 2026-10-21

skill-family-contracts 0.27.1 与其他三个发布单元锁步前移，不新增合同对象、规则或规格。规格仍为 1.20.0。已发布的 0.27.0 不改写。

### 变更

- 没有新增能力。本单元按 0.27.1 重新发布，使四个发布单元保持同一版本坐标。

### 升级说明

本包须与其他 Foundation 单元精确锁定 0.27.1。规格坐标仍为 1.20.0。本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.27.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.27.0 locale=zh-CN baseline=sha256:7ccd75cfc44c15cae47b99932c7147611f05619796bf05d922f0f8cc3d44c58b -->
## [0.27.0] - 2026-10-21

Contracts 0.27.0 仅随其他发布单元锁步前移，未新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本及受管版本派生。现有参数、行为与失败边界保持不变，不重做 0.26.0 已发布功能。Engineering Kit 新增的首次非空登记不属于 Contracts 的功能增量。

### 升级说明

三个 Foundation npm 包及独立 Plugin 须精确同版为 0.27.0。Contracts 规格仍为 1.20.0，与包版本分别处理。消费以实际正式发布的公共接口和来源为准；本说明不替代发布后验证，也不宣称发布或消费者验收已经完成。
<!-- release-skill:changelog:end version=0.27.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.26.0 locale=zh-CN baseline=sha256:284bca07b3884b2b0e46049b85f421fc489a5c873762464f4335eb305aee51b1 -->
## [0.26.0] - 2026-10-17

Contracts 0.26.0 仅随其他发布单元锁步前移，未新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本及受管版本派生。现有参数、行为与失败边界保持不变，不重做 0.25.0 已发布功能。Engineering Kit 新增的宿主检查能力不属于 Contracts 的功能增量。

### 升级说明

三个 Foundation npm 包及独立 Plugin 须精确同版为 0.26.0。Contracts 规格仍为 1.20.0，与包版本分别处理。消费以实际正式发布的公共接口和来源为准；本说明不替代发布后验证，也不宣称发布或消费者验收已经完成。
<!-- release-skill:changelog:end version=0.26.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.25.0 locale=zh-CN baseline=sha256:423371deac865b56de30156048ea2e6c93e4c615c5606d9fe1338bf4ac036109 -->
## [0.25.0] - 2026-10-15

Contracts 0.25.0 仅随既有四单元合同锁步前移，没有新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本和相应受管版本派生；现有能力、参数与失败边界保持不变。不重做 0.24.1 已发布功能。

### 升级说明

三个 Foundation npm 包须精确锁定 0.25.0，独立插件与三包保持相同发布版本。Contracts 规格仍为 1.20.0，与 npm 包版本分别处理。消费以实际发布版本的公开接口和源码为准。本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.25.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.24.1 locale=zh-CN baseline=sha256:dd1da7de44c305d60baaea82ca8f85a811b3601810071339c8bb85e9e19889d5 -->
## [0.24.1] - 2026-10-12

Contracts 0.24.1 仅随 Foundation 文档补丁按既有四单元合同锁步前移，没有新增能力、API、Schema、协议或机制。

### 变更

- 仅更新包版本和相应受管版本派生；现有能力、参数与失败边界保持不变。

### 升级说明

三个 Foundation npm 包须精确锁定同版，独立插件与三包保持相同发布版本。Contracts 规格仍为 1.20.0，与 npm 包版本分别处理；消费以实际发布版本的公开接口和来源为准，本说明不替代发布后验证。
<!-- release-skill:changelog:end version=0.24.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.24.0 locale=zh-CN baseline=sha256:1f512ea889bda4ce32a1c38246c4b3c2136ab443d7c4dffc6b46cd67d5d8f417 -->
## [0.24.0] - 2026-10-07

Contracts 0.24.0 随本轮 Foundation 四单元锁步前移包坐标，规格延续为 Contracts 1.20.0。本版本没有新增合同对象、Schema、协议或机制；本说明不证明远端发布已完成。

### 变更

- 顶层对象共 53 类，强制规则（mandatory rule）维持 9 条，错误码区间与 Kernel 协议登记范围保持不变。原 0.23.1 候选的版本修复按实际源码范围承接，不作为新公共能力，也不表示全部版本派生已完成核验。

### 升级说明

三个 Foundation npm 包须精确锁定至 0.24.0，独立 Plugin 与三包同版交付。Contracts 1.20.0 是规格坐标，不是 npm 包版本。0.24.0 仍为本地候选，四单元发布及发布后验证尚未完成。
<!-- release-skill:changelog:end version=0.24.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.23.0 locale=zh-CN baseline=sha256:609110142fe48fce67f3e883531acf5cdd8c48336afea2aa1bfa14641da43bab -->
## [0.23.0] - 2026-09-26

Contracts 0.23.0 与 Foundation 0.23.0 锁步前移包坐标，规格继续使用已发布的 1.20.0。本说明不新增合同对象、Schema 或协议，也不表示 0.23.0 已经远端发布。

### 变更

- 包身份与 Foundation 0.23.0 对齐。规格仍是 Contracts 1.20.0，53 类顶层对象、九条 mandatory rule、错误码区间和 Kernel 协议登记保持不变。
- 不新增 request、result、Schema、fixture 族或机制。文件集合应用与恢复，以及 professional-conclusion 对象，仍保持 0.22.0 已发布的内容。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.23.0。消费方继续使用 Contracts 1.20.0。0.23.0 的远端发布不在本说明范围内。
<!-- release-skill:changelog:end version=0.23.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.22.0 locale=zh-CN baseline=sha256:c918a4b76146b5122558cd15977caeb2cca67756ad10f48042e2a3a28c29cc98 -->
## [0.22.0] - 2026-09-18

Contracts 0.22.0 把规格从 1.18.0 前移到 1.20.0，顶层合同对象从 46 类增加到 53 类，新增多路径文件集合应用与恢复，以及治理采用的专业结论对象。

### 新增

- 新增 file-set-apply-request、file-set-recovery-request、file-set-prune-request、file-set-result、file-set-event-payload、state-store-recovery-observation 六个文件集合对象，并配套正例、负例和方言不支持 fixture。
- 新增 professional-conclusion 对象及配套 fixture，使调用方持有的结论可以只按结构交换。
- 扩展 project-manifest 合同，允许工程声明引用已登记的版本来源与物理入口，而不是执行目标。

### 变更

- Contracts 规格从 1.18.0 前移到 1.20.0；九条 mandatory rule、错误码区间和 Kernel 协议登记保持不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.22.0。新增对象仍登记为 `candidate`；结构校验不授予业务语义、持久恢复保证或真实宿主资格。业务计划、候选重新派生和实际消费验证仍由调用方负责。
<!-- release-skill:changelog:end version=0.22.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.21.0 locale=zh-CN baseline=sha256:b60649b5102e7707385b3143177cfa7735d80d464ccffb06a42b09cb206244ee -->
## [0.21.0] - 2026-09-11

Contracts 0.21.0 与 Foundation 锁步版本对齐，沿用已发布的 1.18.0 规格，不增加合同对象或协议。

### 变更

- 包身份和公开投影与 Foundation 0.21.0 对齐；46 类顶层对象、mandatory rule、错误码和 Kernel 协议保持不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.21.0。本版本沿用 Contracts 1.18.0，不为宿主验证调用准备新增 request、result、Schema 或协议。
<!-- release-skill:changelog:end version=0.21.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.20.0 locale=zh-CN baseline=sha256:4b7c9cd8f0a512ea70add52ccc2cfa80aa4d8f40ea6717b240d69753369eff25 -->
## [0.20.0] - 2026-09-10

Contracts 0.20.0 发布 1.18.0 规格，在保持 46 类顶层合同不变的前提下增加 Cursor 宿主与固定驱动的唯一配对。

### 变更

- 在封闭的宿主描述符验证合同中，只允许 `cursor` 绑定 `cursor-agent-print-v1`。
- Contracts 规格从 1.17.0 前移到 1.18.0，不增加顶层对象类别、mandatory rule、错误码或 Kernel 协议。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.20.0。Cursor 继续保持 manual/developer-preview；本版本不表示 Cursor Marketplace 已上架，也不承诺模型自动选择 Skill。
<!-- release-skill:changelog:end version=0.20.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.3 locale=zh-CN baseline=sha256:b5bc5df9963909476057566d265d87e000219b5923f84643aa3093ee7a3bfd84 -->
## [0.19.3] - 2026-09-08

Contracts 0.19.3 将包版本和发布文档与 Foundation Adoption Review 的 Qoder 分发补丁对齐。Contracts 规格仍为 1.17.0，公开 API、Schema、能力目录和机制行为均不变。

### 变更

- 包版本、发布文档和经验证的公开 package.json 投影与 Foundation 0.19.3 数值对齐；契约结构和预期行为不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.3。本补丁不增加 Contracts 能力，不改变 Schema 身份、since 字段或 candidate 成熟度。
<!-- release-skill:changelog:end version=0.19.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.2 locale=zh-CN baseline=sha256:e0dfc11312babaf97d2208d6a8487985676ef9d80dfa8e614795182eb9ae14b5 -->
## [0.19.2] - 2026-09-08

Contracts 0.19.2 将包版本和消费者向量的精确发布坐标与 Foundation Adoption Review 分发补丁对齐。Contracts 规格仍为 1.17.0，公开 API、Schema、能力目录和机制行为均不变。

### 变更

- 包版本、发布说明和既有消费者向量的版本绑定与 Foundation 0.19.2 数值对齐；向量结构和预期行为不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.2。本补丁不增加 Contracts 能力，不改变 Schema 身份、since 0.19.0 或 candidate 成熟度。
<!-- release-skill:changelog:end version=0.19.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.1 locale=zh-CN baseline=sha256:93146481c209fc816aa653ea477cbdad9a24882d4cfb679c6777b2ab34fb6600 -->
## [0.19.1] - 2026-09-08

Contracts 0.19.1 按每项退出码约束机制批量结果的响应形状。Contracts 规格坐标 1.17.0、Schema 身份、since 0.19.0 与 candidate 成熟度保持不变。

### 修复

- 退出码 0 只接受含一个字符串字段的文本响应，退出码 2 继续使用既有闭合错误封套。
- 保留既有 JSON 错误数据，包括非字符串 message 与非对象 details，确保 0.19.0 的有效错误投影继续兼容。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.1。消费者可用结果 Schema 拒绝畸形响应及退出码与响应体矛盾。候选合同升级后仍须重新验证。
<!-- release-skill:changelog:end version=0.19.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.19.0 locale=zh-CN baseline=sha256:80b81b07d8e72f87c8cde8a9d4c7d8b3fdb49f0957d554c53620d2c569d2cd40 -->
## [0.19.0] - 2026-09-07

Contracts 0.19.0 新增两个候选机制批量 Schema 与冻结的批量容量政策，服务有界同操作批量传输。

### 新增

- 在 foundation-mechanisms/v1 规范身份下新增 mechanism-batch-request 与 mechanism-batch-result 两个候选 Schema，字段闭合。
- 新增冻结的 mechanism-batch-policy.json 作为唯一容量权威：256 项、16,777,216 输入字节、33,554,432 输出字节。

### 变更

- Contracts 规格坐标升至 1.17.0。46 类顶层对象保持冻结；批量合同仅候选，不登记为稳定顶层对象。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.19.0。批量传输属于 Harness 机制；候选合同在后续版本仍可能调整，消费者升级候选版本后须重新验证。
<!-- release-skill:changelog:end version=0.19.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.18.0 locale=zh-CN baseline=sha256:8768c26c39341b90e127d3442d365faa5280336e2d9f1307230ac6615b71599e -->
## [0.18.0] - 2026-09-05

Contracts 0.18.0 是锁步兼容发布，不新增合同、Schema 或公共 API。

### 变更

- 包版本与 Harness、Engineering Kit 一同升至 0.18.0，0.17.0 的合同表面保持不变。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.18.0。既有目标固定集合替换属于 Harness 机制，不新增 Contracts 对象，也不需要合同迁移。
<!-- release-skill:changelog:end version=0.18.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.17.0 locale=zh-CN baseline=sha256:526755ba8892da548e7ebb04387c1adebd3ecb581695bf6c9f538ad880f7395c -->
## [0.17.0] - 2026-09-01

Contracts 0.17.0 新增业务中立的 engineering-baseline 合同，并将契约规格升至 1.16.0。

### 新增

- 新增闭合的 engineering-baseline Schema，记录提供方身份、权威规则谱系引用和一个 Foundation 参考骨架身份。
- 新增 validateEngineeringBaseline 与 describeEngineeringBaseline，校验惰性 JSON 输入、规则引用的确定性顺序与唯一性，以及文档自身摘要；不解释提供方拥有的规则语义。

### 变更

- 将消费方契约测试向量更新到 Foundation 0.17.0 锁步坐标。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.17.0。Audit 或其他基线提供方负责规则含义并发布基线文档；Foundation 只校验中立身份与参考绑定，依赖方向保持为提供方依赖 Foundation。
<!-- release-skill:changelog:end version=0.17.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.16.0 locale=zh-CN baseline=sha256:0317e589a23c3d9d16647f4ecec9aace7bda35c2399a2c2d6d1767e3c2bbb4e0 -->
## [0.16.0] - 2026-08-31

Contracts 0.16.0 保持现有合同面，并将消费方向量与 Foundation 0.16.0 锁步版本对齐。

### 变更

- 将消费方契约测试向量的版本坐标更新为 0.16.0，不新增合同对象，也不改变校验语义。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.16.0；消费方接受规则与真实宿主观察仍由调用方负责。
<!-- release-skill:changelog:end version=0.16.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.15.0 locale=zh-CN baseline=sha256:71524174ce3feb8bbe6e19f7ab7b0b712a4e48eebc3467136093931f304aed39 -->
## [0.15.0] - 2026-08-29

Contracts 0.15.0 增加封闭的可执行文件身份与 Kimi 目录验证合同。

### 新增

- 新增 executable-identity-observation 以及 skill-family-directory-verification 请求/结果合同。

### 变更

- 将 Kimi 的 driverVersion 1.0.0 与闭合 CLI 版本 0.39.1 分开。

### 升级说明

三个 Foundation 包须一起精确锁定到 0.15.0；领域接受规则与真实宿主观察仍由消费者负责。
<!-- release-skill:changelog:end version=0.15.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.14.0 locale=zh-CN baseline=sha256:dd29155fc5fa3db2890cb03d81d0630b4c8366736072829648d96d0961c4159c -->
## [0.14.0] - 2026-08-28

Contracts 0.14.0 增加消费者契约测试向量与能力采用字段，继续保持三包锁步。

### 新增

- 新增 consumer-contract-vector Schema、正式向量以及 listConsumerContractVectors/verifyConsumerContractVector 入口。
- 为 migration manifest 增加能力使用与能力决策字段，明确记录采用决策。

### 变更

- Contracts 规格升至 1.14.0；消费者向量仍是候选测试合同，不改变既有宿主验证身份。
- 明确区分候选发现、迁移完成、契约接入完成和真实宿主资格四种结论。

### 升级说明

Contracts、Harness 与 Engineering Kit 须一起精确锁定到 0.14.0。消费者向量只证明契约接线；领域测试与真实宿主资格仍由消费者负责。
<!-- release-skill:changelog:end version=0.14.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.13.0 locale=zh-CN baseline=sha256:4e688ca871352558d1c93ed95ffc496bb25e8341c44089d8cd02c2359ca72264 -->
## [0.13.0] - 2026-08-26

Contracts 0.13.0 源码候选增加完整插件验证与私有文件系统树观察合同。

### 新增

- 以永久 Schema 身份增加 plugin-verification-request、plugin-verification-result 和 filesystem-tree-observation。

### 变更

- Contracts 规格升至 1.13.0，登记 42 类顶层对象。
- 为既有 watchdog 信封增加可选每流输出限额事实；未启用限额的旧调用保持原形状。

### 升级说明

三个包须精确锁定到同一版本。既有单 Skill 宿主验证与 Kernel 1.8.0 保持不变。候选准备不代表宿主资格、独立验收或发布完成。
<!-- release-skill:changelog:end version=0.13.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.12.0 locale=zh-CN baseline=sha256:c69ddf418a927bb24ed0fb8641b71d7ae6bf69b4c0997c5f5dfed419c40d1d00 -->
## [0.12.0] - 2026-08-26

Contracts 0.12.0 将既有宿主验证合同扩展为五组固定的宿主与驱动对应关系。

### 新增

- 在既有两个验证组合之外增加三个固定组合，继续使用 existing-user-state 与 host-managed 凭证语义；精确宿主与驱动名单见宿主能力矩阵。

### 变更

- 宿主输出未通过固定协议检查时，允许退出码为零的调用返回 execution-failed。
- Contracts 规格升级为 1.12.0，不新增顶层对象类别、Schema ID 或错误码。

### 升级说明

三个 Foundation 包须一起升级到 0.12.0。宿主验证仍为 candidate，只报告执行事实，不代表领域审阅通过；Descriptor 中的验证配置不授予自动安装或生命周期能力。
<!-- release-skill:changelog:end version=0.12.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.11.0 locale=zh-CN baseline=sha256:c20d52d377b61fa822dc3616e40ed0f10c157918c4f44d47e448585d48be9823 -->
## [0.11.0] - 2026-08-25

Contracts 0.11.0 增加受约束真实宿主验证所需的候选请求与结果合同。

### 新增

- 新增闭合的宿主验证请求与结果 Schema，明确摘要前像、逐宿主绑定和失败关闭的终态语义。
- 为 Kimi 与 WorkBuddy 登记宿主验证三元组（existing-user-state + host-managed），不增加通用 driver Registry 或认证 SPI。

### 变更

- 把此前准备好的宿主 Profile 闭包并入 0.11.0 三包锁步交付。

### 升级说明

消费者可以验证候选宿主验证合同；0.11.0 实现仍须等待 Kimi 与 WorkBuddy 真实宿主发布门通过后才能发布。
<!-- release-skill:changelog:end version=0.11.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.10.0 locale=zh-CN baseline=sha256:cfa887aada0fdc695e7bd594c104666cbffac7d3b2ad0dc90dcba45a36a583a8 -->
## [0.10.0] - 2026-08-24

Contracts 0.10.0 发布 Contracts 1.10.0 minor 规格，将能力成熟度与消费者规范身份分离，扩展既有宿主合同，并增加业务中立的同级适配器只读验证合同。

### 新增

- 新增 skill-family-contracts/quickstart-profile 规范导出，与历史 candidate 路径使用同一模块。
- 新增机器可读的 candidate 晋升政策与历史 candidate 迁移政策。
- 新增冻结的八项迁移表，把历史 Quickstart 与批量校验 Schema ID 映射到成熟度中立的规范 ID。
- 保持既有宿主 Schema 身份不变，增加手动宿主支持、有限 source alias 和九项独立 probe fact 表达。
- 新增闭集 request/result Schema，验证两个或更多 peer 真实适配器目录的共同闭包、逐字节摘要和完整 logicalMappings，且输入顺序不影响结论。

### 变更

- Quickstart Profile v2 与有序批量校验仍为 candidate；loader 改为返回规范 Schema ID。Registry、rules 与 error-codes 文档携带 1.10.0 坐标，Kernel 文档仍保持 1.8.0 生命周期坐标和字节基线。
- 0.10.0 以后新能力必须从首版起使用不携带成熟度的规范身份。

### 升级说明

现有 Quickstart v2 消费者应把三个包的精确 pin 更新到 0.10.0，并从历史 candidate 子路径和 Schema ID 迁移一次到规范身份；以后晋升 stable 不再改源码或合同身份，投影重建仍按既有绑定输入规则执行。Quickstart v1 消费者继续锁定 0.2.1。
<!-- release-skill:changelog:end version=0.10.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.9.0 locale=zh-CN baseline=sha256:e875e0408deb3335d0a6893c89fb1ad6707094b88aba6a5f3ab16364b1cef48e -->
## [0.9.0] - 2026-08-24

Contracts 1.9.0 新增稳定文件系统绑定与固定集合发布 Schema，并新增有序批量校验的 candidate Schema。

### 新增

- 将 filesystem-root-binding、fixed-set-publication-manifest 与 fixed-set-publication-receipt 登记为稳定顶层契约对象。
- 为现有 Quickstart Bundle 机制桥接增加 schema-validation-batch 请求与结果 candidate Schema。

### 变更

- 包版本进入 Foundation 0.9.0 锁步版本线。

### 升级说明

消费者可在核对对应 Harness API 后采用稳定文件系统 Schema；批量校验仍为 candidate，必须精确锁定 0.9.0 Bundle 面。
<!-- release-skill:changelog:end version=0.9.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.4 locale=zh-CN baseline=sha256:b53db664b96371ac7e0cd86b16258da3a2beb76d13d7ef015860376cb93e07f0 -->
## [0.8.4] - 2026-08-24

Contracts 1.8.0 新增业务中立的外置 source-authority receipt 及纯校验 API。

### 新增

- 登记闭合的 source-authority-receipt Schema，稳定顶层契约对象增至 32 类。
- 新增 validateSourceAuthorityReceipt 与 parseSourceAuthorityReceipt，用于校验收据规范形态并精确核对调用方实际观测的 subjects。

### 变更

- 包版本与 Harness、Engineering Kit 一同升至 0.8.4。

### 升级说明

需要 source authority 的消费者先用实际包 subjects 校验外置 receipt，再把返回的 sourceRepository 与 sourceBaseCommit 传入既有 source 字段；其他 Contracts 消费者无需迁移。
<!-- release-skill:changelog:end version=0.8.4 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.3 locale=zh-CN baseline=sha256:bb7cfbdd852384a2344ccf8c0a28ee87cc13477cb2439ad878c76d921d3ddcb6 -->
## [0.8.3] - 2026-08-23

随 Foundation 0.8.3 锁步升版；Contracts 1.7.0 机器合同保持不变。

### 变更

- 包版本与 Harness、Engineering Kit 一同升至 0.8.3。
- Contracts 1.7.0、31 类顶层对象登记、Schema、错误码和公共导出均保持不变。

### 升级说明

消费者必须把三个 Foundation 包精确锁定到 0.8.3，再重建受管 Bundle；从 0.8.2 升级不需要迁移 Contracts API 或规格。
<!-- release-skill:changelog:end version=0.8.3 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.2 locale=zh-CN baseline=sha256:29a5b9a3e8227837c90b1ce74b84ca5036b3f2ba25e2909f17f951f709e208b3 -->
## [0.8.2] - 2026-08-23

随 Foundation 0.8.2 锁步升版；Contracts 1.7.0 机器合同保持不变。

### 变更

- 包版本与 Harness、Engineering Kit 一同升至 0.8.2。
- Contracts 1.7.0、31 类顶层对象登记、Schema、错误码和公共导出均保持不变。

### 升级说明

消费者必须把三个 Foundation 包精确锁定到 0.8.2，再重建受管 Bundle；从 0.8.1 升级不需要迁移 Contracts API 或规格。
<!-- release-skill:changelog:end version=0.8.2 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.1 locale=zh-CN baseline=sha256:083c386c488815200bf1974601a773d646dd6b436177c370311b804e99cafd16 -->
## [0.8.1] - 2026-08-22

随 Foundation 0.8 补丁线锁步升版；Contracts 1.7.0 机器合同保持不变。

### 变更

- 包版本与 Harness、Engineering Kit 一同升至 0.8.1。
- Contracts 1.7.0、31 类顶层对象登记、Schema、错误码和公共导出均保持不变。

### 升级说明

消费者可精确锁定 0.8.1，继续使用 Foundation 锁步补丁线；从 0.8.0 升级不需要迁移 Contracts API 或规格。
<!-- release-skill:changelog:end version=0.8.1 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.8.0 locale=zh-CN baseline=sha256:d39705795b0bdd9320beba7d6adba38e546fa11649ab8218f4607dd455a904ae -->
## [0.8.0] - 2026-08-21

Contracts 1.7.0 新增 Project Profile 合同，包版本随 Foundation 0.8.0 线锁步。

### 新增

- 新增 project-profile 合同，顶层对象登记表从 30 类增至 31 类。
- 将 Contracts profile-adoption-declaration 的 $defs 确定为 adoption 与 overrides 的唯一字段形状权威；SPI 文件只保留为兼容转发表。

### 升级说明

需要校验 scaffold 项目根的消费者必须采用 Contracts 1.7.0。foundation_pin 中的包版本仍填写 Foundation npm 包的精确版本 0.8.0，不填写 Contracts 规格版本。
<!-- release-skill:changelog:end version=0.8.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.7.0 locale=zh-CN baseline=sha256:eacdf2f80fce86c5e7ed165a676ba3b37d0216a7b94cbed2b2d03422167880a5 -->
## [0.7.0] - 2026-08-21

随 Foundation 0.7.0 线锁步升版；机器合同不变。

### 变更

- 机器合同无变更——CONTRACTS_VERSION 保持 1.6.0，30 类顶层对象登记表、九条 mandatory rule 与已登记的错误码和协议名与 0.6.0 完全一致；包版本随 Foundation 线锁步，因为三个叶子包共用同一公开版本坐标。

### 升级说明

0.7.0 不携带任何 contracts 表面变更。锁定契约规格 1.6.0 的消费者无需调整校验；审计基线 pin 仍为 contracts-1.6.0.pin.json。
<!-- release-skill:changelog:end version=0.7.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.6.0 locale=zh-CN baseline=sha256:e86b06f1c37ba4849288bea4659150c0a08a4a514a0953a057ef22a2f2bbbcb8 -->
## [0.6.0] - 2026-08-21

本版把稳定 Contracts 登记表从 24 类扩到 30 类顶层对象，契约规格版本升到 1.6.0（审计整改 C5），新增 append-only 审计基线 pin 合同及其消费侧校验，并新增 token 估算记录的最小消费合同。

### 新增

- 登记六个新顶层契约类（24 → 30）：public-boundary-declaration、platform-difference-registry、observation-scope、profile-adoption-declaration、audit-baseline-pin 与 token-estimate-record，契约规格 1.6.0。
- 新增 append-only 审计基线 pin 合同与消费面：BASELINE_PIN_KINDS、describeBaselinePin 与 verifyBaselinePin（AUD-BASE-001 / AUD-LOCK-001）；contracts-1.6.0.pin.json 为现行 pin，更早的 pin 保留为只读存档。
- 新增 token 估算记录的最小消费合同（SG-33）：TOKEN_ESTIMATE_CONSUMPTION、TOKEN_ESTIMATE_CONSUMPTION_REASONS、TOKEN_ESTIMATE_CONSUMPTION_ERROR_KIND、consumeTokenEstimate 与 consumeTokenEstimateStrict，携带 consumptionTarget 整数字段与失败关闭拒绝语义，并补齐 negative-03/04 与 positive-02 fixtures。

### 变更

- CONTRACTS_VERSION 升到 1.6.0；审计表面现投影 30 类登记表与基线 pin 机制，集成审计 verify-lock 指向 1.6.0 pin。
- quickstart-profile 稳定基线按 1.6.0 登记表重录（F2）；方法标识、参数 Schema 与领域结果语义继续归消费者所有。

### 升级说明

0.6.0 是审计整改契约线。校验六个新对象类的消费者必须锁定契约规格 1.6.0，并按 30 类登记表校验；审计消费者按 contracts-1.6.0.pin.json 校验。
<!-- release-skill:changelog:end version=0.6.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.5.0 locale=zh-CN baseline=sha256:864f205c202a7261c33ba8ac26fadd22b30d8f10c9659ec3c5c893284f67eb79 -->
## [0.5.0] - 2026-08-16

本版把稳定 Contracts 登记表从 20 类扩到 22 类顶层对象，契约规格版本升到 1.5.0（FND-ADR-010 与 FND-ADR-011），新增 declared-read-surface-result 与 structured-scan-policy 两个契约文档。

### 新增

- 新增 declared-read-surface-result：harness assertDeclaredReadSurface 机制的结果信封（FND-ADR-010），违规词汇表为闭集三值，guarantees 为闭集五值枚举。
- 新增 structured-scan-policy：harness 结构化表面扫描器的声明式策略（FND-ADR-011），携带 allowedNetworks、approvedRegistries、approvedCoordinates、formatAdapters、symlinkPolicy、binaryPolicy 与可选 hostKeyPattern。
- 在稳定 SFC2004 机制错误下新增 structured-scan-violation 与 structured-scan-invalid 错误码种类，与既有 declared-read-surface 种类并列；规则类别经 details.rule 承载，不逐类别造码。
- 契约规格升到 1.5.0，新增 append-only 审计基线 pin（contracts-1.5.0.pin.json）；1.4.0 pin 保留为只读存档。

### 变更

- surface-scan-policy 与 structured-scan-policy 的 schema description 现在显式说明公开策略文档与工作区私有 leak 策略的关系：工作区私有的 leak-policy.json 实例文档既不是这些 schema 的子集、也不同构、更不是迁移目标——两类文档按设计共享规则词汇与失败关闭语义，但字节级形状相互独立，不得比较兼容性。scanSurface 是执行内核通用化投影：同一机制族的公开、消费者参数化形态，自身不解释任何私有身份、路径或批准清单。
- 方法标识、参数 Schema 与领域结果语义继续归消费者所有。

### 升级说明

0.5.0 是 FND-ADR-010/011 契约线。校验 declared-read-surface-result 或 structured-scan-policy 的消费者必须锁定契约规格 1.5.0，并按 22 类登记表校验。
<!-- release-skill:changelog:end version=0.5.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.4.0 locale=zh-CN baseline=sha256:99c7f1d548dff69c87156f903efe5b05fa214299c01c9db4d79b0a322fe8ee5d -->
## [0.4.0] - 2026-08-16

本版在契约规格版本 1.4.0 不变的前提下把稳定 Contracts 登记表扩到 20 类顶层对象，补齐有限封闭语义（FND-ADR-009）的 fixtures 与 schema，并新增 fixed-set-publication 与 schema 清单候选。

### 新增

- 新增两个 stable 顶层对象：token-estimate-result（确定性 UTF-8 字节计数估算结果，封闭 guarantees 枚举）与 surface-scan-policy（路径/内容模式 + 只携带不解释的 allowedUses），对象登记从 18 类增至 20 类，契约规格版本保持 1.4.0（FND-ADR-009）。
- migration-manifest schema 增加遗留引用支持，并补齐对应 fixtures（negative-06、negative-07、negative-08、positive-03）。
- 新增 fixed-set-publication 候选（manifest/receipt schema、fixtures 与覆盖 native-prebuild 运行时的能力适配声明），不进入稳定登记表。
- Quickstart Profile 候选扩展 consumer-schema-inventory 与 harness-surface-inventory schema 及 inventory fixtures。
- 落地 FND-ADR-001 门 1 放宽（一个现有 + 一个结构同型可预见消费者）与门 8「有限封闭语义」（FND-ADR-009）。

### 变更

- CONTRACTS_VERSION 保持 1.4.0：同一契约规格版本线现在覆盖 20 类对象集，而已发布的 0.3.0 字节携带的是该版本的 18 类对象集。
- 方法标识、参数 Schema 与领域结果语义继续归消费者所有。

### 升级说明

0.4.0 已发布到 npm 与 public 镜像仓。candidate 子路径公开但不稳定；candidate 导入必须精确锁定 0.4.0，稳定对象按 20 类登记表契约校验。
<!-- release-skill:changelog:end version=0.4.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.3.0 locale=zh-CN baseline=sha256:5f1c4cf56cc336279cbc6f11bc6cf8ce0a7524f454ff6589e067e828707a7cc7 -->
## [0.3.0] - 2026-08-12

本源码候选版以 Quickstart Profile v2 替换原 candidate，同时保持稳定 Contracts 登记表和内核协议不变。

### 新增

- 新增 v2 协议定义，以业务中立的 execute-method 作为唯一操作，并按真实 $id 登记 Resource、Task、Result Schema 集合。
- 收紧 Task 与 Result 的 JSON-safe 边界、单一 path-backed observation、终态输出形状及 evidence 精确回指。

### 变更

- 替换与 0.2.1 不兼容的 candidate 面；仍依赖 v1 的消费者必须继续精确锁定 0.2.1。
- 方法标识、参数 Schema 与领域结果语义继续归消费者所有。

### 升级说明

0.3.0 当前只是本地、未发布的源码候选。candidate 导入必须精确锁定包版本，v1 接入完成迁移后才能选用本版本。
<!-- release-skill:changelog:end version=0.3.0 locale=zh-CN -->


<!-- release-skill:changelog:start version=0.2.1 locale=zh-CN baseline=sha256:1f9b53564843c024415fda87d41abf96bc22db2ec5b90d12d7a8cd7c897a24fc -->
## [0.2.1] - 2026-08-10

本版新增 Quickstart Profile 候选契约面，并为包发布文档提供完整英文版与简体中文版。

### 新增

- 新增候选 Resource、Task、Result Schema 及其严格校验辅助函数。这组候选 Schema 不进入稳定 Contracts 登记表。
- 新增完整的英文与简体中文包文档，并补充智能体快速参考章节。

### 变更

- 使用同一份双语版本化说明源管理当前 README 与 CHANGELOG 的发布区域。
- 项目 NOTICE 与 Apache-2.0 LICENSE 分开分发。

### 升级说明

稳定登记表的消费者无需修改。Quickstart Profile 只能通过 candidate 子路径导入，不得把它当作已冻结的 Contracts 对象。
<!-- release-skill:changelog:end version=0.2.1 locale=zh-CN -->
