# 07 · 代码生成模块(ruoyi-gen,端口 9202,网关前缀 /code)

> 依赖 `00-总览与开发规范.md`。Controller:`GenController`。权限前缀:`tool:gen:*`。
> 这是若依最有特色的模块:根据数据库表结构自动生成 Controller/Service/Mapper/Domain/前端 Vue 页面 的整套 CRUD 代码,**这也是 AI 辅助开发新模块时应该优先复用的机制**。

## 7.1 查询数据库表(待生成的表)

- **URL**:`GET /code/list`
- **权限**:`tool:gen:list`
- **说明**:分页查询当前数据库中**尚未被生成/已存在**的表(`gen_table` 中未登记的物理表),用于选择要生成代码的表。

## 7.2 查询已导入的表

- **URL**:`GET /code/column/{tableId}`(权限 `tool:gen:list`)——查询某张已导入表的字段配置(`gen_table_column`),包括字段类型映射、是否插入/编辑/列表显示、查询方式等,生成代码前可在此调整字段属性。

## 7.3 导入表

- **URL**:`POST /code/importTable`
- **权限**:`tool:gen:import`
- **参数**:`tables`(逗号分隔的表名列表)
- **说明**:将选中的物理表结构导入到 `gen_table`/`gen_table_column`,后续可编辑生成配置。

## 7.4 修改生成配置

- **URL**:`PUT /code`
- **权限**:`tool:gen:edit`
- **说明**:保存表的生成信息(如所属模块名 `moduleName`、业务名 `businessName`、功能名 `functionName`、生成包路径 `packageName`、上级菜单等)以及各字段的详细配置。

## 7.5 预览生成代码

- **URL**:`GET /code/preview/{tableId}`
- **权限**:`tool:gen:preview`
- **返回**:`Map<String, String>`,key 为模板路径,value 为渲染后的代码文本,供前端弹窗预览 Controller/Service/Mapper/Domain/XML/Vue 页面等各文件内容。

## 7.6 生成代码(下载 zip)

- **URL**:`GET /code/genCode/{tableName}`(自定义路径生成,写入指定磁盘目录,需配置 `gen.genPath`)
- **URL**:`GET /code/download/{tableName}`(打包下载 zip,更常用)
- **权限**:`tool:gen:code`

## 7.7 同步表结构

- **URL**:`GET /code/synchDb/{tableName}`
- **权限**:`tool:gen:edit`
- **说明**:数据库表字段变更后(加字段/改类型),同步更新 `gen_table_column` 配置,不需要重新导入整张表。

## 7.8 批量生成

- **URL**:`GET /code/batchGenCode?tables=table1,table2`
- **权限**:`tool:gen:code`
- **说明**:多表一次性打包生成 zip。

## 7.9 删除表配置

- **URL**:`DELETE /code/{tableIds}`
- **权限**:`tool:gen:remove`

---

## AI 开发新模块的推荐工作流

1. 先按业务需求设计好数据库表结构(含 `create_by`/`create_time`/`update_by`/`update_time`/`remark` 等 `BaseEntity` 公共字段)。
2. 调用 `POST /code/importTable` 导入表。
3. 调用 `PUT /code` 配置模块名/业务名/包路径,并逐字段设置是否必填、查询方式(EQ/LIKE/BETWEEN)、显示类型(输入框/下拉框/日期选择器等,下拉框需关联字典 `dictType`)。
4. 调用 `GET /code/preview/{tableId}` 预览,确认符合 `00-总览与开发规范.md` 里的分页/响应体/权限规范。
5. 调用 `GET /code/download/{tableName}` 下载代码,解压后合入对应微服务模块,再手动补充复杂业务逻辑(生成的代码只是标准 CRUD 骨架)。
6. 别忘了在 `sys_menu` 里补菜单和按钮权限(可以直接把生成的菜单 SQL 脚本一起执行,代码生成器通常会附带一份 `menu.sql`)。

**这是"基于规范生成新接口"最贴近若依原生方式的路径——比手写 Controller 更不容易偏离规范。**
