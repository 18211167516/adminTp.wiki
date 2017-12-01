基础数据库
```
DROP TABLE IF EXISTS `tp_rule`;
CREATE TABLE `tp_rule` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `rule_name` varchar(100) NOT NULL COMMENT '角色名称',
  `rule_desc` varchar(255) NOT NULL COMMENT '角色描述',
  `rule_rights` text COMMENT '角色拥有的权限',
  `status` tinyint(2) NOT NULL DEFAULT '1' COMMENT '状态 1 正常 2 停用 3 删除',
  `create_time` int(10) NOT NULL COMMENT '创建时间',
  `update_time` int(10) NOT NULL COMMENT '更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8 COMMENT='后台角色表';

-- ----------------------------
-- Records of tp_rule
-- ----------------------------
INSERT INTO `tp_rule` VALUES ('1', '普通管理员', '普通管理员', 'admin/Rule/rule_list,admin/User/index', '1', '1509544064', '1512120965');
INSERT INTO `tp_rule` VALUES ('7', '管理员经理', '管理员经理', 'admin/Rule/rule_assign,admin/Rule/rule_list,admin/Rule/rule_add,admin/Rule/rule_edit,admin/Rule/del,admin/User/index,admin/User/add,admin/User/del,admin/User/stop,admin/User/edit_password,admin/User/role_assign', '1', '1509549010', '1512120990');

-- ----------------------------
-- Table structure for `tp_user`
-- ----------------------------
DROP TABLE IF EXISTS `tp_user`;
CREATE TABLE `tp_user` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL COMMENT '名字',
  `password` varchar(255) NOT NULL COMMENT '密码',
  `status` tinyint(4) unsigned NOT NULL DEFAULT '1' COMMENT '状态 1 正常 2 停用',
  `create_time` int(10) unsigned NOT NULL COMMENT '添加时间',
  `update_time` int(10) unsigned NOT NULL COMMENT '更新时间',
  `delete_time` datetime DEFAULT NULL COMMENT '删除时间',
  `ip` varchar(15) NOT NULL COMMENT 'ip地址',
  `rule` varchar(50) DEFAULT '' COMMENT '角色  多个用，分割',
  PRIMARY KEY (`id`),
  KEY `idx_rule` (`rule`) USING BTREE
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8 COMMENT='后台管理员表';

-- ----------------------------
-- Records of tp_user
-- ----------------------------
INSERT INTO `tp_user` VALUES ('11', 'admin', '$2y$10$f7kUJhuArycDFzLVLZvYIuu8th.F2yib2D2g34V8zvyTZZRG3/D1.', '1', '1512120921', '1512120934', null, '', '1,7');
```