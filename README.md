# 基于SpringBoot+Vue的助农电商系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向农产品产销对接与乡村振兴助农场景的三端协同电商平台，针对农产品销售渠道受限、产销信息不对称以及商品产地品质难以溯源等痛点，将农产品在线展示交易、购物车与订单物流管理、产地溯源查询、助农资讯互动以及店铺运营统计整合于统一工程中，构建“产地建档—直供上架—在线交易—溯源物流”的完整助农电商闭环。

系统采用 Spring Boot + MyBatis + Vue3 + TypeScript 前后端分离架构，基于 JWT 实现买家、卖家与管理员三端角色的统一登录认证与权限隔离；内置购物车结算、订单发货与物流状态流转、农产品溯源核验及卖家/平台 ECharts 经营分析看板等核心机制，适合作为毕业设计、课程设计与农村电商信息化实践参考。

## 主要功能模块

- **三端认证与角色分流**：支持买家、卖家与平台管理员通过统一入口登录并基于 JWT 校验身份，系统按角色自动跳转至对应客户端或管理后台并支持密码修改
- **农产品展示与购物车管理**：买家端支持按分类浏览与检索农产品详情，提供购物车商品加购、数量调整、勾选结算及一键下单购买等完整购物流程
- **订单流转与物流追踪**：涵盖买家订单查询、卖家订单受理与发货处理以及物流订单记录管理，实现农产品从下单支付到物流配送的全链路状态追踪
- **农产品产地溯源查询**：建立农产品产地溯源信息档案，买家可通过溯源查询页面输入编号核验农产品的产地、生产与流转详情，保障消费透明安全
- **助农资讯与社区互动**：提供助农新闻资讯与公告列表浏览及详情阅读，支持买家对资讯内容进行点赞、评论与收藏，助力农业政策与产销信息传播
- **卖家店铺与商品运营**：卖家端支持店铺基础信息维护、农产品图片上传与上下架管理，并配备销售趋势与商品类别分布 ECharts 数据统计看板
- **买家个人中心管理**：买家可在个人中心维护个人资料、收货信息与登录密码，同时集中查看历史购买订单与个人资讯收藏记录
- **平台多角色与内容监管**：管理员后台支持全平台用户数、卖家数、商品数及订单量概览展示，并提供买家、卖家、管理员账号维护与资讯、溯源审核管理

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis + PageHelper + JWT + Lombok
- **前端**：Vue 3.5 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/02-%E7%B3%BB%E7%BB%9F%E9%A6%96%E9%A1%B5.png" alt="02-系统首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/03-%E8%B5%84%E8%AE%AF%E5%88%97%E8%A1%A8.png" alt="03-资讯列表" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/04-%E4%BA%A7%E5%9C%B0%E6%BA%AF%E6%BA%90%E6%9F%A5%E8%AF%A2.png" alt="04-产地溯源查询" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/05-%E5%8D%96%E5%AE%B6%E9%A6%96%E9%A1%B5.png" alt="05-卖家首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/06-%E5%8D%96%E5%AE%B6%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="06-卖家商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E9%A6%96%E9%A1%B5.png" alt="07-管理后台首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/08-%E4%B9%B0%E5%AE%B6%E7%AE%A1%E7%90%86.png" alt="08-买家管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/agriculture/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
