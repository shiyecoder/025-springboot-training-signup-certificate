# 职业技能培训报名与证书管理系统

**项目编号** `025`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 025，职业技能培训报名与证书管理系统」。具体材料以回复为准。

## 项目简介

系统面向职业培训机构，管理职种、课程、培训班、报名资格审核、线下缴费登记、排课、考勤、理论/实操成绩、补考、证书发放和到期提醒。不接入真实考试平台或在线支付。

#### 适用角色

- **学员**　浏览班级、报名、上传材料、查看课表成绩和证书。
- **教师**　查看授课、考勤、录入成绩、上传教学材料和填写评语。
- **招生教务人员**　发布班级、审核报名、登记收费、排课、组织考核和发证。
- **系统管理员**　维护职种、课程、证书规则、用户权限和统计。

#### 核心功能

- **培训班管理**　开班日期、人数上限、报名期、班主任、培训费、课程和考核安排。
- **资格审核**　教务核对年龄、学历、前置证书和报名重复，支持退回补材料。
- **缴费登记**　记录线下应收、减免、实收、收费方式、凭证和退费状态。
- **排课管理**　对班级课程配置教师、教室、日期和节次，支持调课和停课。
- **考勤管理**　教师按课次记录出勤、迟到、请假和缺勤，系统计算出勤率。
- **考核成绩**　管理理论考试、实操考试、平时成绩、总分和及格结论。
- **证书管理**　出勤、学时和成绩均达标后生成待发证记录，录入证书编号、发证日和有效期。

报名与证书记录列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

关联区域展示职业培训课程与报名与证书记录的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

管理员维护岗位需要的技能项和等级，系统将学员已获证书、考核成绩与目标岗位要求对比，展示能力缺口并推荐对应课程，不使用黑盒推荐模型。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **学习签到页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **证书档案**　单独呈现“岗位能力图谱与课程缺口提示”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与规则**

- **报名**　待审核→待缴费→已录取→培训中→待考核→已结业/未通过。
- 班级已满或报名截止后不得新录取，退费完成时释放名额。
- 成绩发布后修改需教务审批并保留修改前后值。

- **主流程**　课程发布→学员报名→资格审核→签到学习→考核→证书发放。

#### 系统设计

**技术要求**

学员证件、前置资格、线下收费凭证、成绩单和证书扫描件使用上传。排课需对教师、教室和班级进行时间冲突校验。

#### 可演示的业务场景

**统计与验收**

统计职种报名量、录取率、缴费、出勤率、成绩分布、补考率、结业率和证书到期。验收覆盖资格退回、名额锁定、线下收退费、排课冲突、出勤率、成绩修改、补考次数和证书补发。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/025/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 025」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
