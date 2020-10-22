hook介绍：

在 Helm 中定义了如下一些可供我们使用的 Hooks：

预安装pre-install：在模板渲染后，kubernetes 创建任何资源之前执行
安装后post-install：在所有 kubernetes 资源安装到集群后执行
预删除pre-delete：在从 kubernetes 删除任何资源之前执行删除请求
删除后post-delete：删除所有 release 的资源后执行
升级前pre-upgrade：在模板渲染后，但在任何资源升级之前执行
升级后post-upgrade：在所有资源升级后执行
预回滚pre-rollback：在模板渲染后，在任何资源回滚之前执行
回滚后post-rollback：在修改所有资源后执行回滚请求
crd-install：在运行其他检查之前添加 CRD 资源，只能用于 chart 中其他的资源清单定义的 CRD 资源。
删除策略：

hook-succeeded：表示 Tiller 在 hook 成功执行后删除 hook 资源
hook-failed：表示如果 hook 在执行期间失败了，Tiller 应该删除 hook 资源
before-hook-creation：表示在删除新的 hook 之前应该删除以前的 hook
当 helm 的 release 更新时，有可能 hook 资源已经存在于群集中。默认情况下，helm 会尝试创建资源，并抛出错误”… already exists”。

我们可以选择 “helm.sh/hook-delete-policy”: “before-hook-creation”，取代 “helm.sh/hook-delete-policy”: “hook-succeeded,hook-failed”






给node打标签：

kubectl label nodes <node-name> <label-key>=<label-value>
示例：

kubectl label nodes k8s-node1 envir=live





查看容器日志：
kubectl logs -fn spacesdthzsng chengdu-9cf9dd969-tvcss -c chengdu