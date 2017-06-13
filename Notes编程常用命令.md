@MailSend(sendTo;copyTo;bccTo;subject;remark;bodyFields;[flags])
@MailSend(Author;"";"";"你的采购订单" & ORDNO & "已经得到批准.请发给供应商.";"";"";[IncludeDoclink])

@Name([action];name)
@Name([CN];@UserName)
@V3UserName

@Command([FilePrint])
@Command([EditDocument])
@Command([FileOpenDBRepID];replicaID;serverHint;viewName;key;newInstance;...)

@PostedCommand([Compose];"Reply")新建一个名为Reply的文档
@Created 在域值一栏中，加上创立日期
@DbColumn("":"Nocache";"";"按出差人";1) 域中选择已经有的值
@DbLookup( class : "NoCache" ; server : database ; view ; key ; fieldName )

@If(Confirm = "同意" ;82 ;@If(Confirm="不同意";81;162))

@Now

@SetField("ApprovedBy";@Name([CN];@UserName));

日期调整
@adjust()

保存关闭
@PostedCommand([FileSave]);
@PostedCommand([FileCloseWindow])

运行一个外部程序
@command([Execute];application;fileNames)

在代码中嵌入公司
evaluate(|....|)

