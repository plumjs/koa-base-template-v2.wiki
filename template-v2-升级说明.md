### 升级内容
1. 将基础的CURD做成REST模板，若是业务简单，可直接继承使用，若是业务复杂，以v1的方式处理
2. 考虑使用gitbook作为设计文档管理方式，实测不是很好用，先用wiki代替
3. 新增joi schema to swagger json的处理，在初始化时根据validator下joi schema文件自动生成json文档，类似于eggjs的用法
4. 新增pm2、docker 部署方式

