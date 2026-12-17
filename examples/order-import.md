# One order, two valid decisions · 同一笔订单，两种正确答案

[English guide](../README.md) · [中文指南](../README.zh-CN.md)

**Brief.** A single store imports orders tomorrow. The team already deploys Python and wants to learn Go. Importing the same order twice must not double the total. A changed amount has no agreed meaning yet.

**需求。** 单店明天上线订单导入。团队已有 Python 发布流程，也想学 Go。重复导入同一笔订单不能重复入账，但同号异额的处理方式还没有定。

### 1. Choose a first step · 先选路线

Keep Python for this release. First replay a tiny input offline. This protects the deadline but defers Go practice. If a new deployment constraint rules out the current setup, test packaging on the target machine before committing to a rewrite. Later, reuse the same cases for a Go exercise.

这次沿用 Python，先离线重放三条记录。代价是推迟 Go 实战；如果目标环境不再支持当前部署方式，先在目标机实测打包方案。之后可以把同一组用例用于 Go 练习。

### 2. Ask about the rule · 让负责人决定

> An automatic update could overwrite a valid amount. Review is safer but takes staff time. When A changes from 100 to 120, should we flag the difference or update the original order?

> 自动覆盖可能改掉一笔正确的账。我建议拦下核对，代价是需要人工处理。A 从 100 变为 120 时，是拦下核对，还是更新原单？

**Stop here in a real conversation.** The table shows two separate replies, not two actions to run on the same order. Each column starts empty.

**真实对话在这里等人回答。** 下表是两个互斥的决定，每列都从空账本开始。

| Input / 输入 | Review / 拦下核对 | Update / 更新原单 |
| --- | --- | --- |
| A(100) | 1 × 100 · created / 新增 | 1 × 100 · created / 新增 |
| A(100) | 1 × 100 · repeat / 不新增 | 1 × 100 · repeat / 不新增 |
| A(120) | 1 × 100 + conflict / 保留并提示 | 1 × 120 · updated / 更新 |

### 3. Check that the decision matters · 改变决定，测试也要变

Optional: save this block as `demo.py` and run `python demo.py` with Python 3. No external packages. The first function is a test contract; the second is a toy implementation, **not** a production ledger.

可选：把代码保存为 `demo.py`，用 Python 3 运行 `python demo.py`，不需要第三方包。第一段定义如何验收，第二段是内存示范，**不能直接拿来记账**。

```python
def verify(apply):
    for policy, last_status, final_amount in (
        ("review", "conflict", 100),
        ("update", "updated", 120),
    ):
        rows = {}
        assert apply(rows, "A", 100, policy) == "created"
        assert rows == {"A": 100}
        assert apply(rows, "A", 100, policy) == "repeat"
        assert rows == {"A": 100}
        assert apply(rows, "A", 120, policy) == last_status
        assert rows == {"A": final_amount}


def import_order(rows, key, amount, policy):
    if policy not in ("review", "update"):
        raise ValueError("Decide the policy first")
    if key not in rows:
        rows[key] = amount
        return "created"
    if rows[key] == amount:
        return "repeat"
    if policy == "review":
        return "conflict"
    rows[key] = amount
    return "updated"


if not __debug__:
    raise RuntimeError("Run without -O: the checks use assert")
verify(import_order)
print("Both policies passed")
```

**Try breaking it.** Replace `if policy == "review":` with `if True:`. The update case should fail. A test that only counts orders misses this bug: both policies keep one order. In a real system also verify that review is visible, updates preserve the original record ID, and concurrent retries cannot double-post. The demo proves none of those.

**故意改错一次。** 把 `if policy == "review":` 改成 `if True:`，更新分支应报错。只数订单发现不了这个错误，因为两条路径都只有一笔。真实系统还需验证人工提示可见、原记录 ID 不变、并发重试不重复入账。这段示范没有验证这些性质。

### 4. Review the promise · 交付复盘

If review was chosen, a passing demo shows that A(120) returns `conflict` and leaves 100 in memory. It does not prove anyone saw an alert. If update was chosen, the same input must return `updated` and leave 120. Never report both options as shipped.

如果选了人工核对，示例通过只证明 A(120) 返回 `conflict` 且内存中保留 100，不能证明有人收到了提醒。如果选了更新，同一输入必须返回 `updated` 且金额变成 120。两种模拟都通过，不代表上线了两种策略。

**Revisit signal / 重评信号：** When another store reuses order numbers, revisit the identity key before changing the amount policy. / 新门店出现重号时，先重评订单标识，不要擅自改动异额处理规则。

### 5. Your turn · 换个条件

Two stores can both issue order A. What single input sequence would tell you whether the importer mistakes two legitimate orders for one?

如果两家店都可能产生订单 A，你会用哪一组输入，判断系统有没有把两笔合法订单误当成一笔？
