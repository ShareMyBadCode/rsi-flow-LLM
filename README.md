# rsi-flow-LLM

流程编排引擎（`cc.eamon.open.flow`），基于官方 `v0.4.14`（commit `93cc223`）增加了**运行时动态注册流程**的能力，用于支撑「LLM 自动编排」——大模型生成一段流程 JSON，运行时注册进引擎并立即执行。

## 1. 为什么需要这个改动

引擎原本只支持**启动时**从 classpath 扫描 `flow/**` 静态加载流程配置。LLM 自动编排要求：

1. 能读取当前已注册的全部流程（`getFlows()`）→ 才能把它们格式化成 skills 列表喂给大模型；
2. 能把大模型现场生成的流程 JSON 注册进引擎（`addFlow(json)`）→ 才能立刻执行、无需重新编译重启。

这两个接口在官方 0.4.14 / 0.5.0 / 0.6.1 以及 dev_rsi 分支源码中都不存在，因此本仓库补齐。

## 2. 改动内容（commit `6f6c286`，2 文件 +35 行）

### 2.1 `flow-core/src/main/java/cc/eamon/open/flow/core/context/Initializer.java`

新增 `getFlowConfigs()`，暴露内部的 `Map<String, FlowConfig> flowConfigs`：

```java
public Map<String, FlowConfig> getFlowConfigs() {
    return flowConfigs;
}
```

### 2.2 `flow-core/src/main/java/cc/eamon/open/flow/core/FlowEngine.java`

```java
/** 获取所有已注册的流程配置（供 LLM 编排时检索可用的原子 skill） */
public Map<String, FlowConfig> getFlows() {
    return InitializerEnums.DEFAULT.getInitializer().getFlowConfigs();
}

/** 动态注册一个流程（LLM 编排生成新的流程 JSON 后注册并装配） */
public FlowEngine addFlow(String flowConfigJson) throws Exception {
    FlowConfig config = JSON.parseObject(flowConfigJson, FlowConfig.class);
    Initializer initializer = InitializerEnums.DEFAULT.getInitializer();
    Map<String, FlowConfig> configs = new HashMap<>();
    configs.put(config.getId(), config);
    initializer.addExtraFlowConfig(configs);
    Map<String, FlowHolder> holders = new HashMap<>();
    holders.put(config.getId(), new FlowHolder(config));
    initializer.addExtraFlowHolder(holders);
    return this;
}
```

要点：`addExtraFlowConfig` 只登记配置，**必须同时 `addExtraFlowHolder(new FlowHolder(config))` 完成装配**，否则 `run(flowId)` 时 `getFlowHolder` 取不到、抛 `FlowNotFoundException`。

## 3. 配套的引擎行为（使用方需要知道）

- `run(flowId)` 会 `FlowContext.shareScope(flowId)`：把该 flowId 的 scope 指向 `defaultScope` 的同一个 `FlowScopeContext`，因此**节点内部 `register(name, value)` 与外部 `retrieve(SCOPE_DEFAULT, name)` 共享同一份变量**，嵌套 `run()` 是安全的。
- `FlowHolder` 必须包含从 `start` 到 `end` 的完整路由链；`"routes": []` 的流程会以 `StatusAdvice: null` 失败。
- `type: "flow"` 节点按**位置**把节点 `params[i]` 映射到被引用流程的 `params[i]`（`name` 字段是外层 scope 的取值键），且**不检查 notnull**；`type: "event"` 节点（`@Flow` 方法）按 `name` 从 scope 取值并检查 notnull。

## 4. 构建

```bash
# JDK8 + Maven
mvn -pl flow-config,flow-model,flow-core,flow-route,flow-remote,flow-spring-boot-starter -am install -DskipTests -q
```

产物 `flow-core` 等 jar 安装到本地仓库后，后端仓库 `rsi-spring-boot-LLM` 才能用上 `getFlows()` / `addFlow()`。

## 5. 模块

| 模块 | 作用 |
|---|---|
| `flow-config` | 流程配置模型（`FlowConfig` / `FlowNodeConfig` / `FlowParamConfig` / `FlowRoute`）与加载管线 |
| `flow-model` | 模型定义 |
| `flow-core` | 执行引擎（`FlowEngine`、`FlowContext`、`Initializer`、各类 `Executable`） |
| `flow-route` | 路由条件求值 |
| `flow-remote` | 远程调用 |
| `flow-spring-boot-starter` | Spring Boot 自动装配与 `@FlowScan` |
| `flow-test` | 测试 |

## 6. 相关仓库

- `rsi-spring-boot-LLM`：后端项目（9 个记忆节点 + LLM 编排入口 `FlowCodeMemoryOrchestrate`）
- `rsi-platform-LLM`：前端项目（画布编排界面）
