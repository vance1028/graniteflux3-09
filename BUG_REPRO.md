# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

请修复以下问题：事务进入重试退避后，即使上游 context 已取消，请求仍会等待完整退避时间才返回，超时预算失效。

期望行为：context 取消必须立即中断重试等待，不再开始下一次事务。

修复后请确保相关既有功能不受影响。

## 含 Bug 版本

- 仓库：vance1028/graniteflux3-09
- 仓库地址：https://github.com/vance1028/graniteflux3-09.git
- parent SHA：3befa95fc1fb41feb88a81b8e24c8957762ed04c

## 复现步骤

```bash
git clone -- https://github.com/vance1028/graniteflux3-09.git bug-repro
cd bug-repro
git checkout --detach 3befa95fc1fb41feb88a81b8e24c8957762ed04c
go test ./internal/integration -run "^TestTransactionRetryStopsDuringBackoff$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestTransactionRetryStopsDuringBackoff$" -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.000673988s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.42s)
FAIL
FAIL	environment-sample-platform/internal/integration	1.420s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run "^TestTransactionRetryStopsDuringBackoff$" -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.006494172s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.36s)
FAIL
FAIL	environment-sample-platform/internal/integration	1.516s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

修复后，context 取消必须立即中断重试等待，不再开始下一次事务。
定向验证 go test ./internal/integration -run '^TestTransactionRetryStopsDuringBackoff$' -count=1 -v 必须通过，相关包测试和 go test ./... -count=1 必须通过，go vet ./... 与 go build ./... 必须通过。
不得删除或跳过公开测试、降低断言强度或绕过目标业务逻辑。
