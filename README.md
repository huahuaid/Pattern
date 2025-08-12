
# 任务管理与自动化平台 — 设计模式练习蓝图

> 我的目标：快速搭建一个小而完整的任务看板+自动化规则平台（Trello-like），专注于**练习和演示常见设计模式**。技术栈：TypeScript（Node.js 后端）、PostgreSQL、React（或 HTMLX）前端。数据全部可造（seed 脚本）。

---

# 1 概览

核心模块：用户 / 项目 / 看板（列） / 任务 / 子任务 / 自动化规则 / 操作日志 / 通知。

设计原则：模块化、接口优先（interface），把每个功能点作为练习特定设计模式的"插槽"。后端负责业务与持久化，前端负责展示与交互（支持撤销/重做、实时通知）。

---

# 2 总体架构（文字版）

* 前端（React）

  * Pages: ProjectBoard, TaskDetail, RulesEditor, Analytics
  * Components: Board, Column, TaskCard, TaskEditor, RuleList
  * State: React Query / Context / useReducer（Command 历史）
  * 通信：REST + WebSocket

* 后端（Node + NestJS/Express）

  * 控制器（REST API）
  * 服务层（业务逻辑）
  * 仓储层（Repository / proxy / cache）
  * 规则引擎（观察者 + 责任链 + 命令）

* 数据库：PostgreSQL（UUID + JSONB 用于规则/metadata）

* 开发便利：seed 脚本（faker）、单元测试、集成测试

---

# 3 数据库设计（推荐表与关键字段）

下面给出精简版表结构（Postgres）。我将使用 UUID 作为所有主键。`automation_rules` 中 `config` 用 JSONB 存储触发/动作定义。

```mysql
-- 必须先启用 uuid-ossp 或 pgcrypto（任选）
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE users (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
name TEXT NOT NULL,
email TEXT UNIQUE NOT NULL,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE projects (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
name TEXT NOT NULL,
owner_id UUID REFERENCES users(id),
meta JSONB DEFAULT '{}'::jsonb,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE boards (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
project_id UUID REFERENCES projects(id),
name TEXT NOT NULL,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE columns (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
board_id UUID REFERENCES boards(id),
name TEXT NOT NULL,
position INT NOT NULL,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE tasks (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
project_id UUID REFERENCES projects(id),
column_id UUID REFERENCES columns(id),
title TEXT NOT NULL,
description TEXT,
type TEXT, -- eg. bug, feature, research
priority INT DEFAULT 3,
status TEXT DEFAULT 'todo',
assignee_id UUID REFERENCES users(id),
meta JSONB DEFAULT '{}'::jsonb,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE task_relations (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
parent_id UUID REFERENCES tasks(id),
child_id UUID REFERENCES tasks(id)
);

CREATE TABLE tags (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
project_id UUID REFERENCES projects(id),
name TEXT NOT NULL
);

CREATE TABLE task_tags (
task_id UUID REFERENCES tasks(id),
tag_id UUID REFERENCES tags(id),
PRIMARY KEY (task_id, tag_id)
);

CREATE TABLE automation_rules (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
project_id UUID REFERENCES projects(id),
name TEXT NOT NULL,
enabled BOOLEAN DEFAULT true,
trigger_type TEXT NOT NULL, -- eg. "task.updated", "task.created", "cron"
config JSONB, -- 触发条件与动作定义
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE TABLE task_logs (
id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
task_id UUID REFERENCES tasks(id),
user_id UUID REFERENCES users(id),
action TEXT NOT NULL,
payload JSONB,
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

CREATE INDEX idx_tasks_project ON tasks(project_id);
CREATE INDEX idx_tasks_column ON tasks(column_id);
```

> 说明：
>
> * `automation_rules.config` 推荐存储 `{ when: { field: 'status', from: 'doing', to: 'done' }, actions: [ ... ] }` 的结构；动作数组每项可以是 `{ type: 'move', targetColumnId: '...', params: {...} }`。

---

# 4 后端模块 & 逐个模式落地（包含示例）

> 我将把常见设计模式分别映射到后端（或全栈）里，并给出简短的 TypeScript 代码示例，方便直接实现。

## 4.1 单例（Singleton）

* 用处：数据库连接池、全局配置、日志器、事件总线（可选）

示例（pg 连接池封装）：

```ts
// db/DB.ts
import { Pool } from 'pg';

export class DB {
    private static instance: Pool | null = null;
    static getPool() {
        if (!DB.instance) {
            DB.instance = new Pool({ connectionString: process.env.DATABASE_URL });
        }
        return DB.instance;
    }
}
```

## 4.2 工厂（Factory）/ 抽象工厂

* 用处：按 `task.type` 创建不同 Task 对象，或创建与任务相关的一组对象（任务 + 通知 + 日志）

```ts
// factories/TaskFactory.ts
interface TaskProps { title:string; type:string; }

abstract class BaseTask { constructor(public props: TaskProps){} }
class BugTask extends BaseTask {}
class FeatureTask extends BaseTask {}

export function createTask(props: TaskProps): BaseTask {
    switch(props.type) {
        case 'bug': return new BugTask(props);
        case 'feature': return new FeatureTask(props);
        default: return new BaseTask(props);
    }
}
```

## 4.3 建造者（Builder）

* 用处：构造带大量可选字段的复杂任务（subtasks, tags, attachments）

```ts
class TaskBuilder {
    private payload: any = {};
    setTitle(t:string){ this.payload.title = t; return this; }
    setDesc(d:string){ this.payload.description = d; return this; }
    setAssignee(id:string){ this.payload.assignee = id; return this; }
    addTag(tag:string){ (this.payload.tags ||= []).push(tag); return this; }
    build(){ return this.payload; }
}
```

## 4.4 原型（Prototype）

* 用处：克隆任务模板

```ts
function cloneTask(task: any) {
    return JSON.parse(JSON.stringify(task)); // 简单深拷贝
}
```

## 4.5 代理（Proxy）

* 用处：在仓储层加缓存或权限检查

```ts
class TaskRepository {
    async getById(id:string){ /* db query */ }
}

class TaskRepositoryProxy {
    private cache = new Map();
    constructor(private repo: TaskRepository){}
    async getById(id:string){
        if (this.cache.has(id)) return this.cache.get(id);
        const v = await this.repo.getById(id);
        this.cache.set(id, v);
        return v;
    }
}
```

## 4.6 装饰器（Decorator）

* 用处：动态给任务打上额外能力（例如：加上审阅流程、加上"重要" UX 标记）

```ts
class TaskDecorator {
    constructor(protected task:any){}
    getTitle(){ return this.task.title; }
}
class UrgentDecorator extends TaskDecorator {
    getTitle(){ return `[紧急] ${super.getTitle()}`; }
}
```

## 4.7 组合（Composite）

* 用处：任务 & 子任务树

```ts
class TaskNode {
    children: TaskNode[] = [];
    constructor(public id:string, public title:string){}
    add(child: TaskNode){ this.children.push(child); }
}
```

## 4.8 观察者（Observer）

* 用处：实时通知、规则引擎订阅事件

```ts
// 简单事件总线
class EventBus {
    private listeners = new Map<string, Function[]>();
    on(event:string, fn:Function){ (this.listeners.get(event) || this.listeners.set(event,[])); this.listeners.get(event)!.push(fn); }
    emit(event:string, payload:any){ (this.listeners.get(event) || []).forEach(f=>f(payload)); }
}
```

> 应用：当 `task.updated` 时 emit(`task.updated`, { before, after })，规则引擎监听并处理。

## 4.9 策略（Strategy）

* 用处：统计计算、排序/筛选策略、导出格式

```ts
interface StatsStrategy { calc(tasks:any[]): any }
class SimpleCountStrategy implements StatsStrategy { calc(t){ return t.length; } }
class ThroughputStrategy implements StatsStrategy { calc(t){ /* 更复杂 */ } }
```

## 4.10 模板方法（Template Method）

* 用处：标准化任务创建或任务批处理流程

```ts
abstract class TaskProcessor {
    process(){ this.validate(); this.persist(); this.after(); }
    abstract validate():void;
    abstract persist():void;
    after(){ /* 可选 hook */ }
}
```

## 4.11 责任链（Chain of Responsibility）

* 用处：多条自动化规则依次判断/处理

```ts
abstract class RuleHandler {
    next?: RuleHandler;
    setNext(h:RuleHandler){ this.next = h; return h; }
    handle(ctx:any){ if(this.canHandle(ctx)){ this.exec(ctx); } if(this.next) this.next.handle(ctx); }
    abstract canHandle(ctx:any):boolean;
    abstract exec(ctx:any):void;
}
```

## 4.12 命令（Command） + 撤销（Undo）

* 用处：任务移动、批量操作需要可撤销

```ts
interface ICommand { execute():Promise<void>; undo():Promise<void>; }
class MoveTaskCommand implements ICommand{
    constructor(private taskId:string, private from:string, private to:string){}
    async execute(){ /* update column */ }
    async undo(){ /* move back */ }
}

// Invoker 保存 command 历史以支持 undo
```

## 4.13 备忘录（Memento）

* 用处：保存任务快照用于撤销或历史回滚

```ts
class TaskMemento { constructor(public snapshot:any){} }
```

## 4.14 解释器（Interpreter）

* 用处：规则编辑器允许用户输入简短 DSL（比如 "status == done AND priority > 3"）并生成判断函数或 SQL 条件

```ts
// 简易示例：把字符串条件解析成 JS 函数（注意安全）
function compileCondition(cond:string){
    // WARNING: 生产环境请用真正的解析器而不是 eval
    return new Function('task', `return ${cond.replace(/\bstatus\b/g, "task.status")}`);
}
```

---

# 5 自动化规则引擎设计（核心）

我的目标：用户能在 UI 定义规则（触发条件 + 动作），并能看到规则命中后系统自动执行动作。

设计要点：

* 规则以 JSON 存储（config 字段），并有 `enabled` 标志
* 后端注册 EventBus 监听重要事件（task.created, task.updated, cron）
* 当事件来时，将事件包交给 `RuleProcessor`（责任链）按序评估每条规则；符合则把动作封成 Command 并执行，同时写入 `task_logs`
* 动作种类：move, addTag, assign, comment, createTask, notify

事件流：
`DB change` -> 后端 service `updateTask()` -> emit `task.updated` -> RuleProcessor.handle(event) -> 若命中 -> build ICommand -> invoker.execute(command) -> 结果写 log + 通过 WebSocket 通知前端

规则 config 示例：

```json
{
    "when": { "field": "status", "from": "doing", "to": "done" },
    "actions": [ { "type": "move", "targetColumnId": "..." }, { "type": "notify", "message": "任务已完成" } ]
}
```

---

# 6 API 设计（示例端点）

* `GET /api/projects/:id/board` -> 返回 board + columns + tasks
* `POST /api/tasks` -> 创建任务（使用 Builder / Factory）
* `PATCH /api/tasks/:id` -> 更新任务（触发 Rule 引擎）
* `POST /api/tasks/:id/move` -> Move（用 Command）
* `POST /api/projects/:id/rules` -> 创建规则
* `GET /api/projects/:id/rules` -> 列表
* `POST /api/commands/undo` -> 撤销最近 Command

示例：创建任务请求体

```json
{ "projectId":"...", "columnId":"...", "title":"修复登录 bug", "type":"bug", "assigneeId":"...", "tags": ["前端","紧急"] }
```

API 返回要包含 `task`、`events`（可选）和 `commandId`（当触发自动化）等信息。

---

# 7 前端设计（React）

组件树（简化）:

```
App
└─ ProjectPage
├─ Board (uses BoardService)
│   ├─ Column[]
│   │   └─ TaskCard[]
├─ TaskModal (edit/create)
├─ RuleEditor
└─ ActivityPanel (logs/notifications)
```

前端模式使用示例：

* **Command**：对"移动任务"使用 `useReducer` 保存操作历史，支持 undo/redo（本地界面层），真正持久化到后端需再用 Command API。
* **Strategy**：不同 TaskCard 渲染策略（compact / detail）
* **Observer**：WebSocket 接收 `task.updated` 推送，更新缓存
* **Adapter**：后端 `task.meta` 到前端组件 props 的适配器

WebSocket 事件示例：

```json
{ "type": "task.updated", "task": { "id":"...", "status":"done" }, "meta": { "byRuleId":"..." } }
```

---

# 8 种子数据 & 生成脚本

我的思路：用 `faker` / `@faker-js/faker` 生成用户、项目、board、columns、tasks、rules。

示例（Node + TypeScript）：

```ts
import { faker } from '@faker-js/faker';
import { Pool } from 'pg';
const pool = new Pool({ connectionString: process.env.DATABASE_URL });

async function seed(){
    const client = await pool.connect();
    try{
        await client.query('BEGIN');
        const u = await client.query(`INSERT INTO users (name,email) VALUES ($1,$2) RETURNING id`, [faker.name.fullName(), faker.internet.email()]);
        const userId = u.rows[0].id;
        const p = await client.query(`INSERT INTO projects (name, owner_id) VALUES ($1,$2) RETURNING id`, [faker.company.name(), userId]);
        const projectId = p.rows[0].id;
        // create board, columns, tasks
        // create several automation_rules with simple configs
        await client.query('COMMIT');
    }catch(e){ await client.query('ROLLBACK'); throw e; }
}
```

---

---

# 9 测试 & 验证

* 单元测试：每个模式一个或多个单元测试（Factory, Builder, Command 的 execute/undo, RuleHandler 的 canHandle/exec）
* 集成测试：通过 API 验证事件流（更新任务 -> rule 被触发 -> 执行动作 -> 数据库变化）
* E2E（可选）：用 Playwright / Cypress 在 UI 层测试"完成任务后自动移动"流程

---

# 10 我的实践计划（如何把练习做到极致）

1. **先做最小可运行版本（MVP）**：项目/board/columns/tasks CRUD + WebSocket 推送 + 一个简单 rule（当 status 变为 done 时移动列）。
2. **每加一个新 feature，就写一个对应的模式实现并有测试**。
3. **不要过度设计**：只把模式用在能展示其好处的地方。写注释说明为什么用这个模式。
4. **把模式当成学习目标，不是强迫**：先实现基本逻辑，再重构成模式形式（refactor 为 pattern）。这比一开始就用大量抽象更容易。
5. **保留 trace/log**：所有自动化、命令操作都写入 `task_logs`，方便调试。

---

# 11 我的开发优先级（实施顺序）

1. 项目骨架：repo 初始化、db 连接（Singleton）、基础表建表 SQL
2. 基本 CRUD：用户/项目/board/columns/tasks（Factory/Builder 可先简化）
3. WebSocket 事件总线 + 前端监听（Observer）
4. 简单规则引擎：实现 RuleProcessor + 责任链 + 一个 sample rule
5. Command 与 Undo：实现 MoveTaskCommand + 前端 undo UI
6. 进阶模式：Decorator（任务标签）、Prototype（克隆任务）、Interpreter（规则 DSL）
7. 测试覆盖与 seed 脚本
8. 额外功能：导出（Facade）、统计（Strategy）等

---

# 12 我后续将要实现的内容（选一项或多项）

1. PostgreSQL 建表 SQL + Prisma / TypeORM schema
2. Seed 数据脚本（TypeScript）
3. 后端骨架（NestJS 控制器 + service + repository）示例代码
4. RuleEngine 具体实现样板（含 Command）
5. React 前端骨架（Board + Column + TaskCard + WebSocket）

---

我计划先实现第1项（建表 SQL + Prisma schema）或第2项（seed 脚本），选一个就开始生成相应文件。

