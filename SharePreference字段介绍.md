文件名：login_msg

* account: 加密后的账户

* password: 加密后的密码

* cookies : 从服务器拿到的Cookies（用于登录）

* aes_key: 加密后的AES密钥

文件名：setting

* crack_engine_type: 破解验证码的pytorch模型编号（目前有两个已训练好的模型）

* schedule_term_name: 用户选择的课程表显示的学期

* \[学期名字\]: 对应的这个学期的开学日（第一周的周一）

* score_term_name: 最近有成绩的学期名字

* auto_assess: 是否自动教评

* exam_term_name: 最近有考试安排的学期名字

* class_room_campus_name: 用户选择的校区

* get_school_day_every_time: 是否每次刷新课程表都爬取开学日

* check_beta: 是否检查最新beta版

* auto_check_update: 是否每次打开app都检查更新

* schedule_remind: 是否打开课程通知

* notice_remind: 是否打开通告通知

* exam_remind: 是否打开考试安排通知