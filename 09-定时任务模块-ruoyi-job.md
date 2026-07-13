# 08 · 定时任务模块(ruoyi-job,端口 9203,网关前缀 /job)

> 依赖 `00-总览与开发规范.md`。基于 Quartz 实现。Controller:`SysJobController`(任务)、`SysJobLogController`(日志)。权限前缀:`monitor:job:*`。

## 8.1 任务管理(SysJobController)

| 接口 | 方法 | 权限 | 说明 |
|---|---|---|---|
| `/job/list` | GET | `monitor:job:list` | 分页查询定时任务 |
| `/job/{jobId}` | GET | `monitor:job:query` | 任务详情 |
| `/job` | POST | `monitor:job:add` | 新增任务 |
| `/job` | PUT | `monitor:job:edit` | 修改任务(会同步更新 Quartz 中的 Trigger) |
| `/job/{jobIds}` | DELETE | `monitor:job:remove` | 批量删除任务 |
| `/job/changeStatus` | PUT | `monitor:job:changeStatus` | 暂停/恢复任务,参数 `{ "jobId": 1, "status": "1" }` |
| `/job/run` | PUT | `monitor:job:changeStatus` | 立即执行一次任务(不影响原有调度计划) |
| `/job/export` | POST | `monitor:job:export` | 导出任务列表 |

任务核心字段(`SysJob`):

```json
{
  "jobId": 1,
  "jobName": "系统默认(无参)",
  "jobGroup": "DEFAULT",
  "invokeTarget": "ryTask.ryNoParams",
  "cronExpression": "0/10 * * * * ?",
  "misfirePolicy": "1",
  "concurrent": "1",
  "status": "0"
}
```

- `invokeTarget`:调用目标字符串,格式为 `beanName.methodName(参数)`,由后端反射解析并调用对应 Spring Bean 的方法,**这是若依定时任务最关键的约定** —— 新增一个定时任务不需要写 Controller,只需要:
  1. 在 `ruoyi-job` 模块里写一个普通的 Spring `@Component` Bean,里面定义要执行的方法;
  2. 通过 `/job` 新增接口把 `invokeTarget` 指向这个 `bean.method`,并配置好 `cronExpression`。
- `misfirePolicy`:错过执行时间后的策略(1立即执行 2执行一次 3放弃执行)。
- `concurrent`:是否允许并发执行(0允许 1禁止)。

## 8.2 任务日志(SysJobLogController)

| 接口 | 方法 | 权限 | 说明 |
|---|---|---|---|
| `/job/log/list` | GET | `monitor:job:list` | 分页查询任务执行日志 |
| `/job/log/{jobLogIds}` | DELETE | `monitor:job:remove` | 批量删除日志 |
| `/job/log/clean` | DELETE | `monitor:job:remove` | 清空任务日志 |
| `/job/log/export` | POST | `monitor:job:export` | 导出任务日志 |

日志核心字段(`SysJobLog`):`jobName`、`jobGroup`、`invokeTarget`、`jobMessage`、`status`(0正常1失败)、`exceptionInfo`、`startTime`、`stopTime`。

**AI 提示:`cronExpression` 是 Quartz 标准 6/7 位 cron 表达式(秒 分 时 日 月 周 [年]),生成前建议先校验表达式合法性(`/job` 新增接口后端也会校验,非法会返回 `R.fail`)。`invokeTarget` 里引用的 Bean 方法参数只支持基本类型/String,不支持复杂对象。**
