# TDengine 3.4.4.2 社区版自研增强功能操作手册

> 适用版本：基于 TDengine 3.4.4.2 社区版自编译的增强版本（分支 `feature/dev`，仓库 `git@github.com:yuanpfok/TDengine.git`）
> 文档日期：2026-12-26

---

## 0. 交付物与版本对应

| 项目 | 说明 |
| --- | --- |
| 镜像 tag | `tdengine-multipath:3.4.4.2-leader-p2` |
| 离线镜像包 | `tdengine-multipath-3.4.4.2-leader-p2.tar.gz`（406,125,072 字节） |
| SHA256 | `bbf65791515ee6f7b2ebf123a4b578ba320b2297fb5ce53405cc25cb53646e70` |
| 镜像构成 | 官方 `tdengine/tsdb:3.4.4.2` 原样；仅替换 `/usr/bin/taosd`、`/usr/local/lib/libtaos.so`、`/usr/local/lib/libtaosnative.so`；官方 entrypoint 未改动（taosd / taosadapter / taoskeeper / taos-explorer 照旧全部启动） |
| 镜像内已含功能 | 多 dataDir 挂载点、P0 手动 `balance vgroup leader`、P2 建库初始 leader 打散 |
| **镜像内未含功能** | **P1 自动 leader 均衡调度**（代码已在 `feature/dev` 的 `7744680` + `2e7bcf5`，尚未重新打包镜像，见 7.2 节） |

源码提交（`feature/dev` 分支）：

| 提交 | 内容 |
| --- | --- |
| `13d21a1` | feat(storage): 支持多个本地 dataDir 挂载点 |
| `655cb46` | fix(storage): 修正多 dataDir real path 数组初始化 |
| `2146963` | chore(storage): 多挂载配置日志措辞（兼容官方 entrypoint 解析） |
| `e196813` | feat(mnode): 社区版支持 `balance vgroup leader`（P0） |
| `149d437` | feat(mnode): 建库时打散初始 vgroup leader（P2） |
| `7744680` | feat(mnode): 定时自动均衡 vgroup leader（P1） |
| `2e7bcf5` | fix(mnode): 存在离线 dnode 时跳过自动均衡（P1 策略） |

> 说明：本文中「内网」指实际 5 节点（每节点 4×4TB HDD）生产环境，「测试环境」指 192.168.101.189 上的 docker 3 节点集群。

---

## 1. 功能总览

| 功能 | 代号 | 解决的问题 | 触发方式 | 配置项 |
| --- | --- | --- | --- | --- |
| 多路径 dataDir | — | 单盘写入瓶颈：数据落到多块盘 | 配置 `taos.cfg`，重启生效 | `dataDir`（多行） |
| 手动 leader 均衡 | P0 | vgroup leader 全部集中在低 id dnode | SQL 命令 | 无 |
| 建库初始 leader 打散 | P2 | 新建 vgroup 的 leader 恒为最小 dnodeId | 建库自动生效 | 无 |
| 自动 leader 均衡调度 | P1 | 节点重启 / 恢复后 leader 再次倾斜 | mnode 定时器自动触发 | `autoBalanceLeaderInterval` |

---

## 2. 多路径 dataDir 挂载点

### 2.1 配置语法

在 `taos.cfg` 中每行配置一个挂载点，格式：

```
dataDir <path> <level> <primary>
```

- `level`：目前只支持 `0`
- `primary`：`1` 表示主挂载点，`0` 表示其余同级挂载点；**有且仅有一个** `primary=1`
- 最大 128 个挂载点；目录不存在时会自动创建
- 重复路径（按 realpath 判定）会报 `duplicate dataDir` 并导致启动失败
- **不支持动态修改**，修改后需重启

4 块盘示例：

```
dataDir /mnt/data01 0 1
dataDir /mnt/data02 0 0
dataDir /mnt/data03 0 0
dataDir /mnt/data04 0 0
```

单目录兼容写法（不写 level/primary 时等价于唯一主挂载点）：

```
dataDir /var/lib/taos
```

### 2.2 行为说明

- 新创建的 vnode 的主目录和数据文件会均衡分布到各挂载点上；**已存在的 vnode 不会自动迁移**到其它盘。
- `primary=1` 的目录作为 `tsDataDir` 主体（例如 mnode 元数据位于 `<primary>/mnode/data/sdb.data`），在内部磁盘配置列表中始终排第一位。
- 各挂载点应是相互独立的文件系统目录，**不要互相嵌套**，也不要与系统盘/日志盘重叠。
- 如果启动时 `diskIDCheckEnabled`（默认 0，即执行检查）检测到 dataDir 所在磁盘 id 变化，dnode 会拒绝启动；换盘/重新挂载后需要留意。

### 2.3 Docker 部署要点

1. 每个 dataDir 路径都要挂载进容器，且容器内外路径保持一致：

```bash
docker run -d --name taosd \
  -v /mnt/data01:/mnt/data01 \
  -v /mnt/data02:/mnt/data02 \
  -v /mnt/data03:/mnt/data03 \
  -v /mnt/data04:/mnt/data04 \
  -v /etc/taos:/etc/taos \
  tdengine-multipath:3.4.4.2-leader-p2
```

2. 官方 entrypoint 会执行 `taosd -C` 解析 dataDir；本镜像已把多挂载日志改为 `mount[i]=...` / `tsDataDir=...`（提交 `2146963`），不会被误解析。
3. 如果不使用官方 entrypoint，可参考测试环境直接运行 taosd：

```bash
docker run -d --name taosd --hostname taosd --network <net> \
  -v /path/to/taosd:/usr/bin/taosd:ro \
  -v /etc/taos:/etc/taos:ro \
  --entrypoint /usr/bin/taosd \
  tdengine-multipath:3.4.4.2-leader-p2 -c /etc/taos
```

### 2.4 验证配置生效

启动日志（taosd 标准输出或 `taosdlog.0`）应能看到：

```
taosSetTfsCfg: 4 mount point(s) configured, last=/mnt/data04
mount[0]=/mnt/data01 level=0 primary=1 disable=0
mount[1]=/mnt/data02 level=0 primary=0 disable=0
...
tsDataDir=/mnt/data01
```

建库后确认新 vnode 数据目录分布在多个挂载点下（每个挂载点下出现 `vnode` 等数据目录，而不是只有一个盘增长）。

常见错误日志：

- `too many dataDir entries:... max:128`：挂载点超过上限
- `dataDir:... level:... is not supported, only level 0 is supported`：`level` 不为 0
- `exactly one primary dataDir is required, found 0`：没有配置 `primary=1`
- `duplicate dataDir:...`：两个路径指向同一 realpath

---

## 3. 手动 vgroup leader 均衡（P0）

### 3.1 前置检查

执行前先确认节点状态，建议业务低峰操作：

```sql
SHOW DNODES;
```

### 3.2 命令语法

```sql
BALANCE VGROUP LEADER [ON <vgId> | DATABASE <db_name>] [FORCE];
```

> `ON <vgId>` 与 `DATABASE <db_name>` 二选一，不能同时出现；都省略时处理全部 vgroup。

示例：

```sql
-- 整个集群按均衡规则迁移 leader（推荐，必须带 FORCE）
BALANCE VGROUP LEADER FORCE;

-- 指定库
BALANCE VGROUP LEADER DATABASE ods_gnss FORCE;

-- 指定某个 vgroup
BALANCE VGROUP LEADER ON 5 FORCE;
```

参数说明：

| 参数 | 说明 |
| --- | --- |
| `ON <vgId>` | 只处理指定 vgroup |
| `DATABASE <db_name>` | 只处理指定数据库下的 vgroup |
| `FORCE` | 强制模式。通过选举基线偏置（目标副本 1500ms、其他副本 5000ms）让目标副本确定性当选。**不带 FORCE 只会让当前 leader 退位、各副本随机竞选，结果不确定，通常达不到均衡目的** |

### 3.3 行为与限制

- 目标分布：每个在线 dnode 最多 `ceil(参与均衡 vgroup 数 / 在线 dnode 数)` 个 leader；从超出上限的节点向同 vgroup 中 leader 最少的在线副本迁移。
- **单次事务最多迁 64 个 vgroup**；超过时需等待下一次触发或再执行一次命令。
- 执行期间每个被迁移的 vgroup 会有一次 leader 切换（数秒选主窗口，写入请求可能短暂失败，客户端重试即可）。
- 命令是同步等待的：返回 `Query OK, x row(s) affected (耗时)` 时事务已结束（内网 128 vgroups 全量实测 142.9s）。
- 自动跳过 `replica <= 1` 的 vgroup 和 TSMA vgroup。
- 不会把 leader 迁到 offline 节点；当前 leader 在 offline 节点、尚未选出新 leader 的 vgroup 也跳过。
- 若与全局冲突事务（建库、其它均衡等）冲突，会报 `Conflict transaction not completed`，稍后重试即可。
- `force` 模式下若目标副本数据落后、无法拿到多数票，vgroup 会等下次选举，必要时重试一次。
- 存在离线节点时也可以执行手动均衡，此时只在剩余在线节点之间均衡。

### 3.4 客户端库要求

`BALANCE VGROUP LEADER` 的社区版拦截在**客户端**翻译层（`parTranslater.c` 的 `PAR_ENTERPRISE_ONLY`）。必须使用配套打过补丁的 `libtaos.so` / `libtaosnative.so`：

- 交付镜像内 `/usr/local/lib/` 下的库已经是补丁版本，容器内 `taos` 可直接执行；
- 镜像外的 `taos` CLI、各语言连接器、外部 taosadapter、taosX 等仍使用官方库时会报 `Operation not supported in community edition: BALANCE VGROUP LEADER`，需要把配套库拷过去并设置 `LD_LIBRARY_PATH`（或替换系统库）。

---

## 4. 建库初始 leader 打散（P2）

### 4.1 使用方式

**无需任何命令或配置**。使用 `CREATE DATABASE ...`（`replica >= 2`）建库时自动生效：

```sql
CREATE DATABASE ods_gnss REPLICA 3 VGROUPS 128;
```

### 4.2 原理与效果

- 建库事务中，每个 vgroup 按 `first = vgId % replica` 计算目标副本：从 `vnodeGid[first]` 开始轮转下发 create-vnode，并追加选举基线偏置（目标副本 1500ms、其余 5000ms），使目标副本赢得第一次选举。
- 实测效果（测试环境）：

| 场景 | 建库后 leader 分布 | 说明 |
| --- | --- | --- |
| 3 节点 / replica 3 / 12 vgroups | 4 / 4 / 4 | 命中目标 |
| 5 节点 / replica 3 / 128 vgroups | 27 / 25 / 25 / 26 / 25 | 128/128 命中目标，建库 67s |
| 5 节点 / replica 3 / 20 vgroups | 3 / 5 / 4 / 3 / 5 | 18/20 命中 |

- 小规模建库或建库耗时较长时，可能有个别 vgroup 出现 ±1~2 的随机偏差（例如 3/4/5），属于正常现象，会被 P1 自动均衡或手动 `BALANCE VGROUP LEADER ... FORCE` 抹平。
- `replica = 1` 时跳过（唯一副本即 leader）。
- 选举基线偏置由 sync 层自带的 restore-elect 机制约 2 分钟后自动复位，不影响后续选举。

---

## 5. 自动 leader 均衡调度（P1）

### 5.1 配置项 `autoBalanceLeaderInterval`

| 项目 | 说明 |
| --- | --- |
| 含义 | 自动 leader 均衡的检查周期 |
| 单位 | 秒 |
| 默认值 | `60`（默认开启） |
| 取值范围 | 0 ~ 100000；**`0` 表示关闭自动均衡** |
| 作用范围 | 服务器级全局配置（实际在 mnode leader 上执行，所有节点建议配置一致） |
| 修改方式 | 改 `taos.cfg` 重启，或动态 SQL（见下） |

`taos.cfg` 示例：

```
autoBalanceLeaderInterval 60
```

动态修改（`CFG_DYN_SERVER`，自 v3.3.4.0 起修改自动持久化，重启后仍生效）：

```sql
-- 调整为 300 秒
ALTER ALL DNODES 'autoBalanceLeaderInterval' '300';

-- 关闭自动均衡
ALTER ALL DNODES 'autoBalanceLeaderInterval' '0';
```

> 若动态修改后行为未变化，请以 `taos.cfg` 修改并重启，或检查各 dnode 当前生效值。

### 5.2 行为规则

- mnode 每秒的定时线程在 **mnode leader** 上判断 `sec % autoBalanceLeaderInterval == 0`，到点后向 mnode 写队列投递一个内部均衡请求；与手动 `BALANCE VGROUP LEADER FORCE` 复用同一套规划器（强制模式）。
- 目标与手动一致：每个在线 dnode 最多 `ceil(vgroup 数 / 在线 dnode 数)` 个 leader；单次事务最多迁 64 个 vgroup。
- **只有全部 dnode 都在线时才执行**；只要存在任意离线 dnode 就跳过本轮（不产生任何 leader 迁移）。
- 有全局冲突事务在执行时（例如建库、手动均衡）跳过本轮，等下一个周期重试。
- 分布已均衡时为空操作，不产生事务。
- **只均衡 leader，不迁移数据副本**（数据副本均衡仍用手动 `BALANCE VGROUP` / `REDISTRIBUTE VGROUP`）。
- 不影响手动命令：人工随时可以执行 `BALANCE VGROUP LEADER ... FORCE`。

### 5.3 节点故障 / 恢复时的行为

| 阶段 | 集群表现 | P1 行为 |
| --- | --- | --- |
| 节点刚挂掉（离线） | 该节点上的 vgroup 副本 offline，其 vgroup 由剩余副本（3 副本剩 2 副本，满足多数派）在数秒内自动重选 leader；业务读写继续（`replica=1` 的库在该节点上的 vgroup 不可用） | **跳过不动作**（存在离线 dnode）。不会在缩小的集群上额外迁移，避免无谓的选主抖动 |
| 节点离线期间继续运行 | 剩余节点承担全部 leader，Raft 自动分布 | 持续跳过，直到该节点恢复 |
| 节点恢复上线 | 恢复节点作为 follower 追数据（落后较多时走 snapshot，磁盘/网络 IO 会升高，属正常现象）；恢复后它上面通常 leader 为 0 | 全部 dnode 在线后的下一个周期自动把 leader 迁回均匀（一次事务最多 64 个 vgroup，超过时分多个周期完成） |
| 节点长期不修 / 更换节点 | 可在剩余节点上人工处理 | 如需立刻在剩余节点间均衡，手动执行 `BALANCE VGROUP LEADER FORCE`；等新节点加入/旧节点移除后自动均衡恢复工作 |

> 结论：节点临时挂掉（例如重启、一小时内修好）期间，P1 不会额外动 leader；恢复后自动收敛，无需人工执行均衡命令。

### 5.4 日志关键字

日志位置：容器内 `logDir` 下的 `taosdlog.0`（默认 `/var/lib/taos/log/`），docker 默认也会输出到标准输出。

| 日志 | 含义 |
| --- | --- |
| `vgId:%d, leader will be moved from dnode:%d to dnode:%d, force:1` | 计划迁移某 vgroup 的 leader |
| `trans:%d, prepared to balance leader of %d vgroups` | 自动或手动均衡事务已准备并开始执行 |
| `skip auto balance vgroup leader since not all dnodes are online (%d/%d)` | 有节点离线，P1 跳过本轮（trace 级别） |
| `skip auto balance vgroup leader since another transaction is in progress, code:...` | 有冲突事务在跑，下周期重试 |
| `failed to auto balance vgroup leader since ...` | 自动均衡出现异常 |
| `no vgroup need to balance leader, current distribution is balanced` | 分布已均衡（自动模式下为 trace 级别） |
| `start to balance vgroup leader, vgId:..., db:..., force:...` | 手动命令开始执行 |

---

## 6. 常用运维 SQL 与命令

### 6.1 查看 leader 分布

指定库：

```sql
SELECT dnode_id, COUNT(*) AS leader_cnt
FROM information_schema.ins_vnodes
WHERE db_name = 'ods_gnss' AND status = 'leader'
GROUP BY dnode_id
ORDER BY dnode_id;
```

全库汇总：

```sql
SELECT db_name, dnode_id, COUNT(*) AS leader_cnt
FROM information_schema.ins_vnodes
WHERE status = 'leader'
GROUP BY db_name, dnode_id
ORDER BY db_name, dnode_id;
```

查看某库各 vgroup 的 leader 详情：

```sql
SELECT *
FROM information_schema.ins_vnodes
WHERE db_name = 'ods_gnss' AND status = 'leader';
```

或使用 `SHOW VGROUPS;`、`SHOW DNODES;`。

### 6.2 执行均衡

```bash
# 容器内执行（示例）
docker exec <容器名> taos -s "balance vgroup leader database ods_gnss force;"
```

```sql
-- taos 交互式
BALANCE VGROUP LEADER FORCE;
BALANCE VGROUP LEADER DATABASE ods_gnss FORCE;
BALANCE VGROUP LEADER ON 5 FORCE;
```

### 6.3 查看自动均衡日志

```bash
# 容器标准输出
docker logs <容器名> 2>&1 | grep -E "leader will be moved|prepared to balance leader|skip auto balance|failed to auto balance"

# 日志文件
grep -E "leader will be moved|prepared to balance leader|skip auto balance" /var/lib/taos/log/taosdlog.0
```

### 6.4 快速自检清单

1. `SHOW DNODES;`：确认所有 dnode 状态为 `ready`（排查离线节点）。
2. 查 leader 分布 SQL：最大值是否超过 `ceil(vgroup数 / 在线dnode数)`。
3. 确认 `autoBalanceLeaderInterval` 生效值非 0。
4. 有需要时手动执行 `BALANCE VGROUP LEADER ... FORCE` 并观察日志 `prepared to balance leader of ...`。

---

## 7. 部署与升级

### 7.1 加载当前交付镜像（含多路径 + P0 + P2）

```bash
docker load -i tdengine-multipath-3.4.4.2-leader-p2.tar.gz
docker images | grep multipath
# tdengine-multipath   3.4.4.2-leader-p2   ...
```

启动命令与原有保持一致，仅把镜像名换成 `tdengine-multipath:3.4.4.2-leader-p2`。配置好 `taos.cfg` 的多路径 dataDir 并确保各盘已挂载进容器。

### 7.2 启用 P1 自动均衡（当前镜像未包含）

P1 只改了 `taosd`（mnode），不涉及客户端库。三种方式任选：

1. **重新打包镜像**：以当前镜像为基础，替换 `/usr/bin/taosd` 为包含提交 `7744680`、`2e7bcf5` 的编译产物，打新 tag（建议 `tdengine-multipath:3.4.4.2-leader-p2-p1`）。
2. **临时验证**：docker 启动时 bind mount 新 taosd（测试环境采用的方式）：

```bash
-v /path/to/taosd:/usr/bin/taosd:ro
```

3. 等待后续统一出镜像。

P1 默认 `autoBalanceLeaderInterval=60` 即开启，无需额外配置；如需关闭按 5.1 节操作。

### 7.3 回滚

- 镜像换回旧 tag 或恢复原官方镜像即可。
- 以上增强未修改元数据存储格式；P1 仅新增一个动态配置项，回滚后无残留影响。

---

## 8. 已知限制与注意事项

1. **手动/自动均衡单次事务最多迁移 64 个 vgroup**；大规模倾斜可能需要多个周期或多次手动执行。
2. **手动命令必须带 `FORCE`** 才保证 leader 迁移生效；不带 `FORCE` 结果是随机竞选。
3. **自动均衡只在全部 dnode 在线时执行**；节点故障期间不会动作（避免临时故障引起多余选主）。需要故障期间均衡请手动执行。
4. **均衡会产生短暂的选主抖动**：每个被迁移的 vgroup 有一次 leader 切换（通常数秒），业务端需具备重试能力（TDengine 客户端一般自带重试）。
5. **P1 只均衡 leader**，不做 vgroup 数据副本迁移；`BALANCE VGROUP` / `REDISTRIBUTE VGROUP` 仍是手动命令。
6. **多路径 dataDir 只对新创建的 vnode 生效**，已有数据不会跨盘重分布；且不能动态修改，需重启。
7. **客户端库配套**：`BALANCE VGROUP LEADER` 需要配套打过补丁的 `libtaos.so` / `libtaosnative.so`，外部 CLI/连接器/外部 adapter 需单独替换或设置 `LD_LIBRARY_PATH`。
8. **社区版权限限制**：支持多账号 + 密码（`CREATE USER` / `ALTER USER` / `DROP USER`），但不支持 `GRANT`/`REVOKE`、`ROLE`、`TOKEN`、TOTP 双因子；社区版权限检查为桩实现，除少数超管专属操作外，任意启用的账号可操作所有库表，无只读账号/按库授权能力。
9. 小于 16 个 vgroup 的少量建库，P2 后仍可能有 ±1 的 leader 偏差，属预期现象。

---

## 9. 关键实现文件（维护参考）

| 文件 | 说明 |
| --- | --- |
| `source/common/src/tglobal.c` | 多路径 dataDir 解析校验（`taosSetTfsCfg`）；`tsAutoBalanceLeaderInterval` 定义与配置注册 |
| `include/common/tglobal.h` | `tsAutoBalanceLeaderInterval` 声明 |
| `source/dnode/mnode/impl/src/mndVgroup.c` | P0 手动均衡、P1 自动均衡核心 `mndBalanceVgroupLeader`、P2 `mndAddInitialVgroupLeaderBiasToTrans` |
| `source/dnode/mnode/impl/src/mndDb.c` | 建库事务中调用 P2 初始 leader 偏置 |
| `source/dnode/mnode/impl/src/mndMain.c` | P1 定时拉取 `mndPullupAutoBalanceLeader`（含 `reserved==2` 内部标记约定） |
| `source/libs/parser/src/parTranslater.c` | 去掉 `BALANCE VGROUP LEADER` 的社区版拦截；新增 `autoBalanceLeaderInterval` 无需改客户端 |
| `source/libs/parser/test/parAlterToBalanceTest.cpp` | 社区分支 `BALANCE VGROUP LEADER` 语法测试期望改为成功 |
| `packaging/cfg/taos.cfg` | 多 dataDir 配置注释说明 |
| `docs/zh/12-operations-and-tooling/03-components/01-taosd.md` | `dataDir` 配置文档说明 |
