---
order: -10
route: /for-contributors/provider-integrations/
---

# 集成外部服务提供商

SillyTavern 通过多种不同的集成途径支持外部服务。在实现某个具名的服务提供商之前，请先选择合适的途径，这样集成才有恰当的维护者，并且在现有通用接口已经足够的情况下，不会给核心增加永久性的功能负担。

!!!warning
不要把一个已经完成的拉取请求（PR）当作新增具名服务提供商或服务的第一次产品讨论。一个能正常工作的实现本身并不能说明 SillyTavern 就应该维护这个集成。
!!!

## 选择集成途径 {#choose-the-integration-route}

| 提案 | 推荐途径 |
| --- | --- |
| 修复或更新 SillyTavern 已支持的服务提供商 | 提交普通的 issue 或拉取请求，并附上复现步骤和验证细节。 |
| 改进一类 OpenAI 兼容服务的兼容性 | 针对通用的 **Custom (OpenAI-compatible)** 路径，提出与服务提供商无关的 issue 或拉取请求。 |
| 添加模型路由、转售商、重路由器、网关或聚合器 | 使用 **Custom (OpenAI-compatible)**：[构建服务提供商扩展](#option-1-build-a-provider-extension)，或[发布设置指南](#option-2-publish-a-setup-guide)。仅在需要服务器端行为时才添加服务器插件。 |
| 添加官方（第一方）模型服务提供商 | 先提交一个公开 issue，说明该提供商自有的模型、在 SillyTavern 中的使用场景，以及通用途径为何不够用。 |
| 添加 TTS、语音、网络搜索、图像、向量化、嵌入、重排序或其他非聊天服务 | 先提交一个公开 issue，展示独立的 SillyTavern 用户需求、明确的产品优势、实时验证结果，以及切实可行的维护者。 |

现有的集成不能作为再添加一个集成的先例。新增官方服务提供商集成属于特例，因为每一个具名来源都会成为永久的 UI、认证、兼容性、测试、文档和支持负担。

## 兼容的聊天服务提供商 {#compatible-chat-providers}

实现了 OpenAI Chat Completions API 的外部聊天服务提供商，使用 SillyTavern 现有的通用来源 **Custom (OpenAI-compatible)**。向用户提供该服务有两种方式：

- [选项 1：构建服务提供商扩展](#option-1-build-a-provider-extension)。你的服务会以其名称出现在来源列表中，并为用户完成配置。
- [选项 2：发布设置指南](#option-2-publish-a-setup-guide)。用户按照你自己文档中的说明手动配置 Custom。

两种方式都让服务提供商特有的部分由拥有该服务的一方自行维护。

## 选项 1：构建服务提供商扩展 {#option-1-build-a-provider-extension}

UI 扩展可以向 **Chat Completion Source** 列表中添加一个具名的服务提供商。该提供商是一个 **Custom (OpenAI-compatible)** 连接，其端点、模型列表、密钥处理和请求调整均已预先配置好，用户只需按名称选择、输入密钥并连接即可。

对于拥有一定规模用户的服务，推荐使用这种途径：无需任何人复制端点，也无需弄清服务拒绝了哪个请求参数。

!!!info 要求
Custom 提供商 API 为版本 1，需要 SillyTavern 1.20.0 或更高版本。在该版本发布之前，请使用 `staging` 分支。
!!!

### 从示例开始 {#start-from-the-example}

最快的方式是 fork 示例扩展：

<https://github.com/SillyTavern/Extension-ProviderExample>

它注册了一个服务提供商，并展示了本页描述的所有部分。其设置按带注释的区块分组，README 末尾还提供了可用于你自己扩展 README 的模板。

有关扩展结构、清单文件和生命周期钩子的一般说明，请阅读[编写 UI 扩展](Writing-Extensions)。

### 用户看到的内容 {#what-users-see}

- 由扩展添加的提供商会列在 **Chat Completion Source** 下拉列表的 **Custom Providers** 分组中。
- 选择其中一个后，会显示提供商卡片，包含其名称、添加它的扩展、可选的文档和支持链接，以及一条简短提示。
- 卡片下方是 API 密钥部分和模型下拉列表。
- 端点、模型 ID 文本框、提示词后处理，以及重置、分离和忘记操作，都位于 **Advanced** 开关之后。
- 选择提供商不会自动连接。用户需要选择已保存的密钥或输入新密钥，然后点击 **Connect**。
- 连接配置文件（Connection Profiles）会保存并恢复整个连接。

### 注册提供商 {#register-a-provider}

在扩展的 `activate` 和 `enable` 生命周期钩子中注册，在 `disable`、`delete` 和 `clean` 中注销。

```js
let registration = null;

export function onActivate() {
    if (registration) return; // 两个钩子都可能触发

    const { customProviders } = SillyTavern.getContext();
    if (!customProviders || customProviders.apiVersion !== 1) return;

    registration = customProviders.register('my-provider', {
        label: 'My Provider',
        defaults: { custom_url: 'https://api.example.com/v1' },
        models: { mode: 'discover' },
        auth: { mode: 'bearer', required: true },
    });
}

export function onDisable() {
    registration?.unregister();
    registration = null;
}
```

```json
{
    "hooks": {
        "activate": "onActivate",
        "enable": "onActivate",
        "disable": "onDisable",
        "delete": "onDisable",
        "clean": "onDisable"
    }
}
```

`register(providerId, definition)` 会检测调用来自哪个扩展。该扩展会显示为提供商的来源，禁用该扩展会把提供商从列表中移除。

`providerId` 是一个简短而稳定的 ID：小写字母、数字和短横线，最多 64 个字符。已保存的连接会引用它，因此发布后请勿更改。

返回的句柄包含 `id`（完整的提供商 ID）、`update(definition)` 和 `unregister()`。

注册只是描述一个连接。它不会选中该提供商、建立连接、存储密钥或发送请求。

### 定义 {#the-definition}

未知字段会被拒绝，错误信息会指出对象和字段名。

| 字段 | 含义 |
| --- | --- |
| `label` | 在来源列表中显示的名称。纯文本。必填。 |
| `defaults` | 提供商的初始连接值。必填，见下文。 |
| `models` | 如何获取模型列表。必填，见下文。 |
| `auth` | 服务是否以及如何接受密钥。必填，见下文。 |
| `controls` | 选中该提供商时要显示或隐藏的 Chat Completion 设置。可选。 |
| `documentationUrl`、`supportUrl` | 显示在提供商卡片中的 HTTP(S) 链接。可选。 |
| `note` | 提供商卡片中的一条简短提示，例如在哪里获取密钥。可选。 |

所有类型都记录在 `public/scripts/custom-providers.js` 中（`CustomProviderDefinition` 及其用到的类型）。扩展可以通过 JSDoc 导入它们以获得编辑器补全：

```js
/** @type {import('../../../custom-providers.js').CustomProviderDefaults} */
const CONNECTION = { custom_url: 'https://api.example.com/v1' };
```

#### defaults

| 字段 | 含义 |
| --- | --- |
| `custom_url` | API 根地址。HTTP 或 HTTPS，不含 `/chat/completions`、凭据、查询字符串或片段。必填。 |
| `custom_model` | 预先选中的模型 ID。 |
| `custom_include_headers` | 额外的请求头，YAML 格式。不用于密钥。 |
| `custom_include_body` | 服务器添加到每个请求中（或覆盖）的请求体字段，YAML 格式。 |
| `custom_exclude_body` | 服务器从每个请求中移除的请求体字段，YAML 列表格式。 |
| `custom_prompt_post_processing` | 发送前如何重新组织提示词。除非服务拒绝默认布局，否则请勿设置。 |

用户可以在 **Advanced** 下更改这些值。他们的更改会被保留，**Reset provider defaults** 会恢复为你设置的值。

#### models

- `{ mode: 'discover' }`：连接后，从 `<custom_url>/models` 读取列表。
- `{ mode: 'manual' }`：服务没有模型列表。用户选择一个建议项或手动输入 ID。

添加 `suggestions: [{ id, label }]` 可以在首次连接前提供模型选项。

#### auth

- `{ mode: 'bearer', required: true }`：需要密钥，并以 `Authorization: Bearer <key>` 发送。
- `{ mode: 'bearer', required: false }`：密钥可选。
- `{ mode: 'header', name: 'x-api-key', required: true }`：密钥作为指定请求头的裸值发送。
- `{ mode: 'none' }`：服务不需要密钥。密钥部分会被隐藏。

### 密钥 {#keys}

扩展永远不会看到或存储密钥。

- 用户选择自己已保存的某个 Chat Completion 密钥，或输入新密钥。新密钥会被保存，但不会替换其类别中当前启用的密钥。
- 所选密钥与确切的 API 根地址绑定。如果根地址改变，用户需要重新选择密钥。
- 携带密钥的请求不会跟随重定向。
- 凭据请求头不能通过 `custom_include_headers` 设置。这包括 `Authorization`、`x-api-key`，以及 `auth` 中指定的请求头。

### 修复服务拒绝的请求 {#fix-requests-the-service-rejects}

许多服务会拒绝 SillyTavern 发送的某个参数，或者希望该参数使用其他名称。有两种工具可用。

**声明式。** `custom_exclude_body` 和 `custom_include_body` 在服务器端应用于每个请求，包括 **Test Message** 以及其他扩展通过连接配置文件发送的请求：

```js
defaults: {
    custom_url: 'https://api.example.com/v1',
    custom_exclude_body: '- max_tokens',
    custom_include_body: 'max_completion_tokens: 4096',
},
```

**逐请求调整。** 监听 `CHAT_COMPLETION_SETTINGS_READY`。第二个参数会说明该请求是为哪个提供商构建的：

```js
eventSource.on(eventTypes.CHAT_COMPLETION_SETTINGS_READY, (request, context) => {
    if (context?.customProviderId !== registration?.id) return;

    // 以服务期望的名称发送用户设置的回复长度
    request.max_completion_tokens = request.max_tokens;
    delete request.max_tokens;
});
```

请将 `context.customProviderId` 与你注册句柄的 `id` 进行比较。不要检查此刻选中的是哪个提供商：在请求准备期间，用户可能会切换提供商。

SillyTavern 自身不发送的字段，通过 Additional Parameters 请求体（YAML 文本）传递。若要为单个请求添加字段，请在 `request.custom_include_body` 后追加一行。

### 显示和隐藏设置 {#show-and-hide-settings}

`controls` 列出选中该提供商时要显示或隐藏的 Chat Completion 设置：

```js
controls: {
    hide: ['frequency_penalty', 'presence_penalty'],
    show: [],
},
```

可接受的名称位于 `SillyTavern.getContext().customProviders.controls`：`temperature`、`top_p`、`top_k`、`top_a`、`min_p`、`repetition_penalty`、`frequency_penalty`、`presence_penalty`、`seed`、`n`、`logit_bias`、`reasoning_effort`、`verbosity`、`show_thoughts`、`function_calling`、`web_search`、`inline_media`、`inline_image_quality`、`request_images`、`system_prompt`。

- 隐藏某个设置并不会阻止其值被发送。请同时把该字段列入 `custom_exclude_body`。
- 显示一个 Custom 来源本身不会发送的设置，也不会使其被发送。请在你的 `CHAT_COMPLETION_SETTINGS_READY` 监听器中把它的值添加到请求里。

未列出的设置保持 Custom 来源的可见性。

### 添加你自己的输入项 {#add-your-own-inputs}

提供商卡片中有一块区域用于放置提供商自己的输入项：ID 为 `custom_provider_extension_settings` 的元素。在你的提供商被选中时填充它：

```js
function renderInputs() {
    const slot = document.getElementById('custom_provider_extension_settings');
    const isSelected = SillyTavern.getContext().customProviders.active() === registration?.id;
    if (!slot || !isSelected || slot.childElementCount) return;
    // 创建你的输入项并添加到 slot 中
}

eventSource.on(eventTypes.CUSTOM_CONNECTION_CHANGED, renderInputs);
eventSource.on(eventTypes.CHATCOMPLETION_SOURCE_CHANGED, renderInputs);
renderInputs();
```

当其他连接接管时，以及你的扩展被禁用时，SillyTavern 会清空该区域。请用你扩展自己的设置保存这些值，并在请求监听器中应用它们。

`customProviders.active()` 返回当前选中提供商的 ID；对于手动连接（Manual）和所有其他来源则返回 `null`。请将它用于界面，而不要用它判断某个请求是否属于你。

### API 的其余部分 {#the-rest-of-the-api}

| 调用 | 含义 |
| --- | --- |
| `customProviders.apiVersion` | 此 API 的版本。注册前请先检查。 |
| `customProviders.get(id)` | 按完整 ID 获取某个已注册定义的副本。 |
| `customProviders.list()` | 所有已注册提供商的副本，按 label 排序。 |
| `customProviders.select(id)` | 选中某个提供商，或用 `null` 选中手动连接（Manual）。仅当选中了使用 Custom 来源的 Chat Completion 时可用。不会建立连接。 |

事件：

- `CUSTOM_PROVIDER_REGISTRY_CHANGED`：`{ id, ownerExtension, operation }`，其中 `operation` 为 `register`、`update` 或 `unregister`。
- `CUSTOM_CONNECTION_CHANGED`：`{ oldProviderId, newProviderId, reason }`。

### 扩展被移除时 {#when-the-extension-is-removed}

没有扩展时，连接设置仍然可用：端点、模型、所选密钥以及声明的请求字段。提供商会显示为"extension unavailable"（扩展不可用）。

扩展自己的输入项和逐请求调整会停止工作。如果你的服务只有借助逐请求调整才能正常工作，请在 README 中说明。

### 版本 1 的限制 {#limits-of-version-1}

- 认证方式为 Bearer 密钥、指定请求头中的密钥，或无认证。不支持签名请求和 URL 中的密钥。
- 其他扩展通过连接配置文件发送的请求不会触发 `CHAT_COMPLETION_SETTINGS_READY`，只会应用声明的请求字段。
- 提供商使用 Chat Completion 请求格式。使用其他 API 的服务需要[服务器插件](Server-Plugins)。

## 选项 2：发布设置指南 {#option-2-publish-a-setup-guide}

不使用扩展时，用户直接通过通用来源进行连接：

1. 打开 **API Connections**。
2. 选择 **Chat Completion**。
3. 选择 **Custom (OpenAI-compatible)** 作为来源。
4. 输入服务提供商的 API 根地址和 API 密钥。
5. 选择 `/v1/models` 返回的模型，或手动输入模型 ID。
6. 使用 **Test Message** 验证连接。

完整的用户说明、提示词后处理选项和故障排除说明，请参阅[自定义 OpenAI 兼容端点](/usage/api-connections/openai/#custom-openai-compatible-endpoint)。

服务提供商应自行发布并维护其 SillyTavern 设置页面。服务提供商特有的端点 URL、账户步骤、模型目录、区域和兼容性说明的变化独立于 SillyTavern，应由拥有该服务的一方负责。SillyTavern 官方文档不是所有兼容商业端点的目录。

### 可直接复制的服务提供商设置指南 {#copyable-provider-setup-guide}

可将此作为服务提供商自己文档的起点。请替换所有占位符，并删除不支持的功能，而不要把猜测当作兼容性声明。

~~~md
# 在 SillyTavern 中使用 <Provider>

## 前提条件

- 一个 <Provider> 账户
- 一个 API 密钥
- 一个模型 ID

## 连接

1. 在 SillyTavern 中，打开 **API Connections**。
2. 选择 **Chat Completion**。
3. 选择 **Custom (OpenAI-compatible)** 作为来源。
4. 输入 `<base URL>` 作为端点。使用 API 根地址，通常以 `/v1` 结尾，而不是 `/chat/completions`。
5. 输入你的 API 密钥。
6. 从获取到的列表中选择模型，或手动输入 `<model ID format>`。
7. 如果服务提供商要求，请选择 `<prompt post-processing setting>`。
8. 点击 **Test Message**。

## 功能支持

- 通过 `/v1/models` 发现模型：<是/否/限制>
- 流式传输：<是/否/限制>
- 工具调用：<是/否/限制>
- 视觉：<是/否/限制>
- 推理：<是/否/限制>
- 结构化输出：<是/否/限制>

## 已知限制

<列出服务提供商特有的兼容性说明，以及未经测试的功能。>

## 支持

关于服务提供商的 API、计费、账户或模型可用性问题，请联系 <provider support route>。

最后一次验证所用的 SillyTavern 版本：<版本或提交>，日期：<日期>。
~~~

设置指南记录的是一条兼容途径；它不是背书，不保证完全兼容，也不会把服务提供商的支持责任转移给 SillyTavern 维护者。

## 在 UI 扩展中实现其他服务提供商特有的行为 {#other-provider-specific-behavior-in-a-ui-extension}

对于已注册的提供商所能覆盖范围之外、由服务提供商自己负责的行为，UI 扩展同样是合适的载体，例如：

- 引导式配置和连接测试；
- 服务提供商特有的可选设置；
- 模型展示或发现辅助功能；
- 账户、额度或用量链接；
- 请求头、请求字段或提示词后处理的默认值；
- 功能和限制说明；或
- 服务提供商的品牌标识和支持链接。

扩展可以按需与 SillyTavern 现有的 UI、事件、上下文和请求路径集成。它仍属于第三方、由服务提供商自有的部分，扩展作者负责兼容性更新和用户支持。

有关扩展结构、生命周期、设置、模板和当前 API 指南，请阅读[编写 UI 扩展](Writing-Extensions)。

## 仅在需要服务器端行为时才添加服务器插件 {#add-a-server-plugin-only-for-server-side-behavior}

普通的 OpenAI 兼容服务不需要仅仅为了免去手动配置而使用服务器插件。只有当集成确实需要 Node 端行为时才使用服务器插件，例如：

- 服务提供商特有的服务器端点；
- 无法在浏览器中安全完成的请求签名或凭据交换；
- 为非 OpenAI 兼容的 API 进行协议转换；
- 服务器端代理或回调流程；或
- UI 扩展无法使用的 Node.js 依赖。

服务器插件没有沙箱隔离，且必须由用户明确启用。如果两者都需要，请把 UI 放在扩展中，把特权的服务器端行为放在插件中。在选择这条途径之前，请阅读[编写服务器插件](Server-Plugins)。

## 提出与服务提供商无关的兼容性改进 {#propose-provider-neutral-compatibility-improvements}

某个具名集成可能会暴露出通用来源的真实局限。当改进对一类兼容端点整体有益时，请将该局限单独提出。

与服务提供商无关的提案应当：

- 通过 **Custom (OpenAI-compatible)** 复现该行为；
- 描述受影响的 API 形态，而不仅仅是某一个品牌；
- 避免添加具名来源、固定的服务提供商 URL、图标或服务提供商特有的分支；
- 保持现有兼容端点不受影响；并且
- 包含针对通用行为的有针对性的验证。

即使 SillyTavern 不接受暴露该问题的具名集成，与服务提供商无关的改进仍然受到欢迎。

## 在实现之前先讨论官方集成 {#discuss-an-official-integration-before-implementation}

当具名来源能够带来通用途径和第三方途径无法按比例提供的重要功能、正确性或用户体验时，第一方服务提供商才可能被考虑作为官方集成。

对于第一方模型服务提供商，issue 应当说明：

- 该提供商开发并运营哪些有意义的模型；
- 具体的 SillyTavern 使用场景；
- 为什么 **Custom (OpenAI-compatible)** 不够用；
- 所需的最小服务提供商特有范围；
- 维护者如何验证实时 API；以及
- API 变化时由谁来维护该集成。

对于 TTS、语音、网络搜索、图像、向量化、嵌入、重排序、翻译及类似服务，issue 还必须在开始实现之前展示独立的 SillyTavern 用户需求，以及相对现有来源的明确优势。

提交 issue、收集反馈、提供测试权限或承诺长期维护，只能使提案值得讨论，并不保证被接受。

## 明确归属与支持 {#keep-ownership-and-support-explicit}

第三方服务提供商的文档、扩展和插件应当清楚地说明：

- 谁维护该集成；
- 用户在哪里报告服务提供商特有的问题；
- 测试过哪些 SillyTavern 版本；
- 支持或不支持哪些服务提供商功能；
- 哪些数据和凭据会离开用户的安装环境；以及
- 说明所验证的最后日期或版本。

SillyTavern 维护者可以协助处理与服务提供商无关的核心缺陷，但服务提供商的账户、计费、API 可用性、模型目录以及第三方集成的支持，仍由服务提供商或扩展作者负责。
