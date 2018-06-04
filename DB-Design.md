### 数据库设计
* hr_build  -- 楼房表

字段名|类型|主外键|注释|备注
-|-|-|-|-
b_id|int|主键|楼房Id|AUTO_INCREMENT
b_name|varchar(50)||楼房名|
b_master|int|外键|用户Id|
b_describe|varchar(100)||楼房描述|
b_imgs|varchar(250)||图片集|图片url使用，隔开
b_province|varchar(20)||所在省|
b_city|varchar(24)||所在市|
b_district|varchar(20)||所在区|
b_area|varchar(50)||具体地址|
b_status|tinyint||状态|1：正常，2：关闭
* hr_house  -- 房间表

字段名|类型|主外键|注释|备注
-|-|-|-|-
h_id|int|主键|房间Id|
h_code|mediumint||房间号|
h_in|int|外键|楼房id|
h_price|float||房间价格|
h_describe|varchar(100)||房间描述|
h_imgs|varchar(250)||图片集|图片url使用，隔开
h_status|tinyint||状态|1：空房，2：出租，3：预定
* hr_tenant  -- 房客表

字段名|类型|主外键|注释|备注
-|-|-|-|-
t_id|int|主键|房客Id|
t_name|varchar(20)||房客用户名|
t_pwd|varchar(32)||房客密码|
t_headImg|varchar(40)||房客头像|
t_tel|bigint(11)||房客电话|
t_email|varchar(40)||房客邮箱|
t_ip|varchar(15)||房客登陆ip|
t_lastLoginTime|bigint(10)||房客最后登陆时间|
t_creatTime|bigint(10)||房客创建时间|
t_updateTime|bigint(10)||房客更新时间|
t_status|tinyint||状态|1：正常，2：删除

* hr_tenantOther  -- 房客附表

字段名|类型|主外键|注释|备注
-|-|-|-|-
to_id|int|主键|附表id|
to_tenantId|int|外键|房客Id
to_realName|varchar(10)||房客真实姓名|
to_idCard|char(18)||房客身份证号|
to_idCardImg|varchar(100)||房客身份证照片|

