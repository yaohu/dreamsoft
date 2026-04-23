# hardware-service K8s 发布说明

## 1. 目标

把当前基于 `docker-compose` 的 Jenkins 流水线改成以下模式：

1. Jenkins 拉取代码并执行 Maven 打包
2. 构建 Docker 镜像
3. 推送镜像到 Harbor：`https://harbor.inovance.com/`
4. 使用 Jenkins 自动执行 `kubectl` 发布，或者只推镜像后由运维/开发在 K8s 管理界面手动发版

仓库中已提供：

- `Jenkinsfile.k8s`
- `Dockerfile.k8s`
- `k8s/deployment.yaml`

## 2. 镜像命名与标签策略

镜像仓库建议使用：

```text
harbor.inovance.com/devops/hardware-service
```

其中：

- `harbor.inovance.com`：Harbor 地址
- `devops`：Harbor 项目名，请按实际项目调整
- `hardware-service`：应用名

### 推荐标签规则

流水线默认生成不可变标签：

```text
<git-branch>-<yyyyMMddHHmmss>-<gitCommitShort>
```

例如：

```text
dev-20260423153045-a1b2c3d4
```

这样做的好处：

- 每次构建唯一，可追溯到代码提交
- 便于回滚
- 不会因为覆盖同名标签导致线上版本不清晰

流水线还会额外推送一个分支别名标签：

```text
<git-branch>-latest
```

例如：

```text
dev-latest
```

这个标签只适合测试环境快速验证，不建议作为正式发版依据。正式环境请优先使用不可变标签。

### 为什么不建议只用 `latest`

- 无法判断当前环境实际部署的是哪次构建
- 回滚困难
- K8s 拉取缓存时容易造成“看起来发了版，实际镜像没变”

## 3. Jenkins 参数说明

`Jenkinsfile.k8s` 中定义了这些参数：

- `GIT_BRANCH`：构建分支，默认 `dev`
- `DEPLOY_ENV`：发布环境，可选 `test / uat / prod`
- `DEPLOY_MODE`：
  - `auto`：Jenkins 自动调用 `kubectl` 更新 Deployment
  - `manual`：只构建并推送镜像，不执行 K8s 发布
- `IMAGE_TAG`：可手动指定镜像标签；不填时自动生成
- `PROMOTE_EXISTING_IMAGE`：
  - `false`：正常打包、构建镜像、推送镜像
  - `true`：跳过 Maven 和 Docker 构建，直接发布已有镜像标签

> 注意：当 `PROMOTE_EXISTING_IMAGE=true` 时，必须显式传入 `IMAGE_TAG`，避免误把一个自动生成的标签当成待发布版本。

## 4. Jenkins 中需要准备的凭据

请在 Jenkins 中准备以下凭据：

### 4.1 Git 拉代码凭据

```text
52e5d7ae-a1e2-433c-a7d5-29aec8ca4640
```

### 4.2 Harbor 凭据

在 Jenkins 中创建用户名密码类型凭据，例如：

```text
harbor-credentials-id
```

需要具备 Harbor 项目推送镜像权限。

### 4.3 K8s kubeconfig 凭据

在 Jenkins 中创建文件类型凭据，例如：

```text
kubeconfig-hardware-service
```

该 kubeconfig 需要至少具备以下权限：

- 查看 Deployment
- 更新 Deployment
- 查看 rollout 状态

## 5. K8s 资源准备

### 5.1 Deployment

参考仓库中的 `k8s/deployment.yaml`。

重点包括：

- Deployment 名称：`hardware-service`
- 容器名称：`hardware-service`
- 镜像地址：`harbor.inovance.com/devops/hardware-service:<tag>`
- `imagePullSecrets`：用于从 Harbor 拉镜像

### 5.2 Harbor 拉镜像密钥

需要在目标 namespace 创建 `imagePullSecret`，示例：

```bash
kubectl create secret docker-registry harbor-registry-secret \
  --docker-server=harbor.inovance.com \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email> \
  -n hardware-service-test
```

如果有多个 namespace，例如：

- `hardware-service-test`
- `hardware-service-uat`
- `hardware-service-prod`

则每个 namespace 都要准备对应 secret，或统一通过平台侧下发。

## 6. Jenkins 自动发版方式

如果选择：

```text
DEPLOY_MODE = auto
```

流水线会执行类似命令：

```bash
kubectl -n <namespace> set image deployment/hardware-service \
  hardware-service=harbor.inovance.com/devops/hardware-service:<tag> --record

kubectl -n <namespace> rollout status deployment/hardware-service --timeout=180s
```

这种方式适合：

- 测试环境自动部署
- 联调环境半自动部署
- 生产环境由受控 Jenkins Job 发版

## 7. K8s 管理界面如何发版

你问的核心点是：

> “K8s 操作界面如何发版，是手动选择镜像标签版本吗？”

答案是：**通常是的，推荐手动选择或输入一个明确的镜像标签版本，而不是直接点‘重新部署 latest’。**

### 常见操作方式

在 Rancher、KubeSphere、云厂商容器平台或自研 K8s 管理界面中，一般都是：

1. 进入目标集群
2. 进入对应 namespace
3. 找到 `Deployment/hardware-service`
4. 点击“编辑”或“升级”
5. 把容器镜像改成目标版本，例如：

```text
harbor.inovance.com/devops/hardware-service:dev-20260423153045-a1b2c3d4
```

6. 提交后等待滚动发布完成

### 是否应该手动选择镜像标签？

建议如下：

- **测试环境**：可以允许使用 `dev-latest` 这类分支别名标签做快速验证
- **UAT / 生产环境**：应该手动选择一个明确的不可变标签

原因：

- 便于审计
- 便于回滚
- 能确认发布版本和 Jenkins 构建记录一一对应

### 推荐发版流程

更稳妥的流程是：

1. Jenkins 构建并推送镜像
2. Harbor 中产生唯一 tag
3. 发布人员在 K8s 界面选择该 tag 发版

或者：

1. Jenkins 构建并推送镜像
2. Jenkins 参数中指定 `IMAGE_TAG`
3. Jenkins 自动执行 `kubectl set image`

两种方式都可以，区别在于是否把“最后一步上线动作”放在 Jenkins 中自动完成。

## 8. 推荐的环境策略

### 测试环境

- Jenkins 自动发版
- 允许分支频繁构建
- 可使用 `dev-时间戳-commit` 或 `dev-latest`

### UAT 环境

- 建议使用固定 tag
- 可通过 Jenkins 手动触发，或者平台界面选择镜像 tag

### 生产环境

- 强烈建议只使用不可变 tag
- 建议通过审批后的 Jenkins 参数化发版，或在 K8s 平台界面手动选择明确 tag
- 不建议直接使用 `latest`

## 9. 需要你按实际环境调整的地方

上线前请修改这些变量：

### Jenkinsfile.k8s

- `HARBOR_PROJECT`
- `HARBOR_CREDENTIALS`
- `KUBECONFIG_CREDENTIALS`
- `DEPLOYMENT_NAME`
- `CONTAINER_NAME`
- `IMAGE_PULL_SECRET`
- `namespaceMapping`

### Dockerfile.k8s

- JAR 实际路径是否为 `hardware-core/target/hardware-service.jar`
- JDK 基础镜像是否符合公司规范

### k8s/deployment.yaml

- namespace 名称
- Service / Ingress / ConfigMap / Secret 挂载
- 资源限制
- 健康检查路径

## 10. 总结建议

如果你们希望“发版可控、版本清晰、方便回滚”，建议采用以下规则：

1. **镜像统一推送到 Harbor**
2. **每次构建生成唯一 tag**
3. **测试环境可自动部署**
4. **UAT / 生产环境优先选择明确 tag 发版**
5. **K8s 管理界面发版时，手动选择或填写镜像 tag 是最佳实践**

如果后续你们还要继续完善，可以再增加：

- Helm Chart
- 多环境 values 文件
- Jenkins 发布审批
- 回滚 Job
- 发布通知
