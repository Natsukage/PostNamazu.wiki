鲶鱼精邮差本身不需要进行任何特别设置，只需在ACT中加载并启用即可。  
需要注意，其加载顺序必须位于**解析插件**与**Triggernometry**之后。否则在初始化时将会提示错误。  

在Triggernometry中添加触发器，并将动作类型选择为“Named callback operation”(调用具名回调)，  
第一项Callback name设置为`DoTextCommand`或`command`  
第二项Callback parameter 设置为你要执行的文本指令，例如`/e 123`。测试触发后如果在游戏内看到默语频道的提示文字即为配置成功。  

<details>
<summary>图例</summary>
<img width="600" src="https://github.com/Natsukage/Assets/blob/main/PostNamazu/images/%E8%81%94%E5%8A%A81.png"/>
</details>

> 注意：使用此方法调用邮差时，主界面中的“端口”“启动”“停止”“自动启动”选项皆不会生效。即使你没有点击启动，只要邮差已经加载，就会执行所有收到的Triggernometry的具名回调操作。想要彻底禁用邮差时，需要在ACT的插件列表中直接停用邮差本身。  
> 注意：随着Triggernometry的更新，选项的顺序、文字内容、翻译可能会发生变化，请以实际情况为准。