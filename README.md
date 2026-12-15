# 基于SpringBoot+Vue的企业级通用权限管理系统的设计与开发

**项目编号** `A-065`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-065，基于SpringBoot+Vue的企业级通用权限管理系统的设计与开发」。具体材料以回复为准。

## 项目简介

本系统基于RBAC（基于角色的访问控制）模型，构建企业级通用权限管理平台。系统采用前后端分离架构，后端使用Spring Boot + MyBatis，前端使用Vue3 + Element Plus，数据库使用MySQL。

**功能范围覆盖**　用户角色菜单、部门与岗位、三级菜单权限、按钮级接口鉴权、Token 登录、操作审计日志。

#### 适用角色

- **角色列表**　分页展示角色信息。
- **角色增删改查**　支持角色的增删改查。
- **分配菜单权限**　通过树形选择器为角色分配菜单权限。
- **数据权限配置**　支持配置数据范围（全部数据/本部门数据/本部门及下级/仅本人）。
- **搜索功能**　支持按角色名称、状态搜索。

#### 核心功能

**登录与注册模块**

- **用户登录**　支持用户名+密码登录，JWT令牌认证。
- **用户注册**　支持新用户注册，默认分配普通角色。
- **页面设计**　专业商业化风格，符合"企业级权限管理系统"主题的背景图。

**系统首页（仪表盘）**

- **用户统计卡片**　显示总用户数、今日新增、活跃用户数等。
- **角色分布图**　饼图展示各角色用户占比。
- **部门人员统计**　柱状图展示各部门人员数量。
- **操作日志趋势**　折线图展示近7天操作日志量。
- **用户增长趋势**　面积图展示近6个月用户注册趋势。
- **系统访问统计**　展示今日登录次数、在线用户等。
- **最近操作日志**　表格展示最近的操作记录。

**部门管理模块**

- **树形结构展示**　以树形表格展示组织架构。
- **部门增删改查**　支持新增、编辑、删除部门。
- **层级调整**　支持选择上级部门。
- **级联查询**　查询时支持级联展示下级部门。
- **搜索功能**　支持按部门名称搜索。

**用户管理模块**

- **状态管控**　支持启用/冻结用户状态切换。
- **密码重置**　管理员可重置用户密码。
- **部门归属**　配置用户所属部门。
- **头像上传**　使用图片上传组件上传用户头像。

**菜单管理模块**

- **树形菜单展示**　以树形结构展示菜单层级。
- **菜单增删改查**　支持无限层级菜单的增删改查。
- **菜单配置**　配置菜单名称、路由路径、图标、排序、类型（目录/菜单/按钮）。
- **按钮级权限标识**　支持配置权限标识字符串。
- **动态路由**　菜单数据支持前端动态路由加载。
- **隐藏处理**　在菜单管理和分配菜单中隐藏"菜单管理"选项。

**操作日志模块**

- **日志列表**　分页展示操作日志。
- **自动记录**　基于AOP自动记录用户关键操作（新增、修改、删除）。
- **记录内容**　操作人、操作类型、请求IP、操作时间、操作描述。
- **搜索功能**　支持按操作人、操作类型、时间范围搜索。

**个人信息模块**

- **查看个人信息**　显示当前登录用户的详细信息。
- **修改个人信息**　支持修改昵称、邮箱、手机号等。
- **上传头像**　使用图片上传组件上传头像，上传后右上角同步显示。

- **通用数据过滤**　通过数据过滤引擎实现业务数据的差异化访问控制。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

- **认证方案**　JWT无状态认证。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/01.jpg)
[![演示视频 00:58](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-065/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-065」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
