# 基于SpringBoot+Vue的高校实验室安全准入与危化品管理系统

**项目编号** `NEW-016`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-016，基于SpringBoot+Vue的高校实验室安全准入与危化品管理系统」。具体材料以回复为准。

## 项目简介

建立实验室—房间—设备—危化品的层级台账，学生需通过安全考试获得准入资格，危化品从入库、领用、使用到废弃全程留痕，库存与存放位置实时可查，超期与超量自动预警。

实验室安全事故多源于「没培训就进」和「危化品台账不清」。准入考试靠纸质卷、危化品领用靠手写本，谁领了多少、剩多少、放在哪个柜子，查起来极费劲。

#### 适用角色

- **学生**　参加安全考试、申请准入、领用危化品、登记使用。
- **实验室管理员**　房间与设备维护、审批准入、危化品出入库。
- **安全员**　巡检、隐患整改、事故上报。
- **院系管理员**　准入名单、危化品总量、安全报表。

#### 核心功能

**准入管理**

- **在线考试**　题库随机组卷，80 分通过，有效期一年。
- **准入申请**　按房间申请，导师审批。
- **到期提醒**　考试或准入到期前 30 天提醒。

**危化品台账**

- **入库登记**　按批号录入，扫码定位到柜。
- **领用出库**　记录用途与数量，超量需审批。
- **废弃回收**　空瓶与废液分开登记。
- **库存预警**　低于阈值或临近有效期提醒。

**巡检与整改**

- **隐患整改**　生成整改单，到期未完成升级。
- **事故上报**　记录经过、处置与改进措施。

#### 业务流程与规则

**核心业务流程**

管理员维护实验室、房间、设备与危化品目录。学生在线学习并参加安全考试，80 分以上获得准入资格。学生申请进入特定实验室，导师或管理员审批。领用危化品时扫码出库，记录用途与用量。使用完毕登记剩余量，空瓶或废液登记回收。安全员定期巡检，发现隐患生成整改单并跟踪闭环。

**关键业务规则**

安全考试未通过或已过期，不可申请准入。危化品领用超过单次上限需管理员二次审批。库存低于安全库存自动推送补货提醒。整改逾期未完成，房间锁定不可预约。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **实验室房间**　相关记录包括房间号、楼栋、实验室类型、管理员、一般、较高。
- **安全考试**　相关记录包括考生、得分、是否通过、考试时间、有效期。
- **准入申请**　相关记录包括申请人、房间、用途、开始、结束、待审、通过、驳回、已过期。
- **危化品**　相关记录包括名称、CAS 号、危险类别、单位、库存、存放房间、柜号。
- **危化品流水**　相关记录包括危化品、入库、领用、归还、废弃、数量、操作人、用途、时间、操作后余额。
- **安全巡检**　相关记录包括房间、巡检人、日期、发现问题、无需整改、整改中、已完成、整改期限。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用实验室房间、安全考试、准入申请定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-016/10.jpg)

### 功能要点

- 准入管理

- 危化品台账

- 巡检与整改

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-016」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
