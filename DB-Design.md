### 数据库设计
* hr_roles  -- 权限表

字段名|类型|主外键|注释|备注
-|-|-|-|-
r_id|int|主键|权限Id|AUTO_INCREMENT
r_name|varchar(20)||权限名|
r_describe|varchar(100)||权限描述|
r_parentId|int||父类Id|指向自身
r_mod|varchar(20)||model层|
r_ctrl|varchar(20)||控制器层|
r_act|varchar(20)||操作层|
r_type|tinyint||前台后台等区分|1：前台、2：后台
r_show|tinyint||是否显示|1：显示、2：隐藏
r_creatTime|bigint(10)||权限创建时间|
r_updateTime|bigint(10)||权限更新时间|
r_status|tinyint||状态|1：正常，2：关闭
* hr_group  -- 用户组表

字段名|类型|主外键|注释|备注
-|-|-|-|-
g_id|int|主键|分组Id|AUTO_INCREMENT
g_name|varchar(20)||分组名|
g_describe|varchar(100)||分组描述|
g_creatTime|bigint(10)||分组创建时间|
g_updateTime|bigint(10)||分组更新时间|
g_start|tinyint||状态|1：正常，2：关闭
* hr_roles_group  -- 权限分组中间表

字段名|类型|主外键|注释|备注
-|-|-|-|-
rg_roleId|int|主键|权限Id|
rg_groupId|int|主键|分组Id|
* hr_admin  -- 管理表

字段名|类型|主外键|注释|备注
-|-|-|-|-
a_id|int|主键|管理Id|AUTO_INCREMENT
a_name|varchar(20)||管理名|
a_pwd|varchar(32)||管理密码|
a_headImg|varchar(40)||管理头像|
a_groupId|int|外键|分组Id|
a_tel|bigint(11)||管理电话|
a_email|varchar(40)||管理邮箱|
a_ip|varchar(15)||管理登陆ip|
a_lastLoginTime|bigint(10)||管理最后登陆时间|
a_creatTime|bigint(10)||管理创建时间|
a_updateTime|bigint(10)||管理更新时间|
a_status|tinyint||状态|1：正常，2：关闭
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
t_groupId|int|外键|分组Id|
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

