# AGENTS.md

## Writing requirements

- 凡是给命令新增 `--days N` 选项的工单，都必须在「验收条件」里写明非法或矛盾取值时的报错要求：
  1. `--days N` 的 N 只接受正整数：非整数、0 与负数都必须以退出码 2 失败，并写明指定的错误行（如 0 与负数报 `error: --days must be positive, got 0 (--days 必须是正整数)`，非整数 `abc` 报 `error: --days 必须是正整数，收到 'abc'`）。
  2. 当 `--days N` 的滚动起点晚于 `--until`（窗口为空）时，必须以退出码 2 报错结束（如 `error: the window start is after --until (开始时间晚于 --until)`），而不是读到空列表后打印零值合计。
  3. 该校验放在解析窗口边界的公共函数（本仓库为 `_created_cutoff()`）里，让所有调用方共享，而不是每个子命令各写一遍。
